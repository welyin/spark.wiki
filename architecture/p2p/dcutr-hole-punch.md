# dcutr 打洞接入设计（电路升直连，阶段四B/原阶段 B 推迟项）

> 状态：**已实施**（2026-09 阶段四D 落地：§2.1 装配与事件、§2.4 注释口径、
> §2.5 spec 清单行（待协议守护会签）、§3 本机可测项——loopback 三节点
> 冒烟实测升级成功（`dcutr hole-punch SUCCEEDED` 事件日志 + 直连地址
> 成功记账 + relay 预约保留断言），旧端保底用例绿；core 全量测试绿 +
> android target 编译绿。真实 NAT 成功率矩阵与端口复用增益留真机联调
> （§3 末行，未做不假装）。
>
> 既定设计意图：[peer-rediscovery-implementation](peer-rediscovery-implementation)
> §阶段 B 第 1 条（电路连接建立后自动尝试打洞升级为直连）；
> [peer-rediscovery](peer-rediscovery) §4.6.3 / §7.1（含 2026-08 既定裁决：
> **dcutr 是尽力升级，打洞失败电路中继保底，成功率只影响体验不影响
> 正确性**）。本文是该意图的落地设计。

## 1. 现状盘点（文件:行号）

- relay 单层模型已落地：`p2p/node/relay_manager.rs`（1 主 1 备预约，
  libp2p 自动续期，失败移除重选）；AutoNAT Private 摘牌 relay server
  （`behaviour.rs:339–346` Toggle 换 None）；leaf 模式移动端只作
  relay client（`behaviour.rs:267–269`）；
- 组合行为 `SparkBehaviour`（`p2p/behaviour.rs:243–260`）：gossipsub /
  mdns / identify / ping / relay_server(Toggle) / relay_client / autonat /
  upnp / kad(Toggle) / 六个直连 request-response——**无 dcutr**；
- `Cargo.toml` libp2p 0.56.0 features 无 `dcutr`（需新增；dcutr 自
  libp2p 0.5x 起为官方 crate/feature）；
- 四处「dcutr 未接入」止血注释（`event_loop.rs:478/:552/:979`、
  `org_direct.rs:176`、`rediscovery.rs:67/:167`）：`allocate_new_port`
  止血（拨号源端口用 OS 临时端口，避免复用监听端口与多 listener 冲突
  EADDRINUSE）——止血理由是「relay 不依赖源端口」，dcutr 接入后需
  重新评估（见 §3.4）。

## 2. dcutr 接入设计

### 2.1 装配与事件处理

- `Cargo.toml`：libp2p features + `dcutr`（纯 Rust，无平台依赖；
  移动端同编译）；
- `behaviour.rs`：`SparkBehaviour` 加 `pub dcutr: dcutr::Behaviour`，
  构造挂载（构造参数按 libp2p 0.56 API 校准）；dcutr 依赖 identify +
  relay client（均已挂载），**leaf/桌面同挂**（客户端行为，与是否提供
  relay server 无关）；
- `event_loop.rs`：加 `SparkBehaviourEvent::Dcutr` 分支——
  - 打洞成功（直连建立）：对端观察地址经 `OverlayPeerStore`/
    `PeerActivityStore` 记为**已验证成功**（`mark_addrs_valid` 同族），
    该地址族后续拨号排序提升（对齐 §4.6.3「上次成功协议族排最前」的
    阶段 B 细化）；电路连接由 libp2p 自行关闭/保留均可（连接管理层
    既有去重，不多管）；
  - 打洞失败：仅记日志（debug 级），电路中继保底不变——不重试风暴
    （dcutr 每次电路建立自动重试一次，无需应用层补逻辑）。

### 2.2 与 relay 单层模型的关系

**预约保留、不降级**：升直连后 relay 预约照常维护（自动续期）——
直连可能随网络切换死亡，relay 是回退保底（既定裁决「打洞失败电路
中继保底」的另一半：打洞成功也要有回家的路）。relay_manager 零改动。
直连死亡后的回退走既有 rediscovery/连接管理通道（候选含电路地址，
peer_targets 排序电路垫底不变）。

### 2.3 与 leaf mode 的关系

leaf **参与打洞**：leaf 是 relay client，自己的出入站连接经电路建立
后同样触发 dcutr 升级——这正是手机↔手机主场景的受益点
（peer-rediscovery.md:422–423：双蜂窝 IPv4 数学上不可达，IPv6 无 NAT
打洞无需猜端口，dcutr 成功率结构性更高）。leaf 不承担 relay server /
overlay 服务的限制不变（打洞是客户端行为，不构成「为他人服务」）。

### 2.4 端口复用止血的处置（实测注释所涉问题）

**维持 `allocate_new_port` 止血，dcutr 接入不翻盘**：libp2p dcutr 的
直连拨号以对端经 identify 观察到的地址为目标，不强制要求本机源端口
复用监听端口；源端口复用（port 预测）对部分 NAT 有增益，但与本仓
多 listener 形态冲突（EADDRINUSE 是已实测的瘫痪级故障）。止血注释更新
为「dcutr 已接入（尽力升级层），源端口复用维持 OS 临时端口；端口复用
增益待真机成功率实测后再评估」——四处注释同一口径，列为真机联调
观察项。

### 2.5 协议/线形影响

dcutr 是 libp2p 标准协议（`/libp2p/dcutr`），**零自定义线形**——
spec/p2p-messages.md §1 协议清单加一行（协议守护落笔）；TS 侧不实现
dcutr：协议协商缺失即不尝试，电路中继照常——互通无破坏（TS 桌面
旧端与新端之间维持电路/直连现状）。

## 3. 验证方案（dcutr 需要真实 NAT，本机/CI 能测什么）

| 验证项 | 本机/CI 可做 | 方式 |
| --- | --- | --- |
| 装配与编译 | ✅ | `cargo check`（含 android target）；behaviour 挂载断言 |
| **功能性冒烟：loopback 打洞** | ✅ | 三节点（relay R + A + B）同机：A/B 各向 R 预约，A 经电路地址连 B → dcutr 协商（identify 协议清单含 `/libp2p/dcutr`）→ 升级出直连——dcutr 不区分真假 NAT，loopback 观察地址同样触发升级路径。e2e_node/集成测试形态：断言电路连接建立后出现同 peer 的第二条（直连）连接事件 |
| 事件处理正确性 | ✅ | 冒烟中断言地址簿更新（成功地址标记）；失败路径以「对端不挂 dcutr」（旧端模拟）断言静默保底、电路仍可用 |
| 双节点同网段 | 不触发 | 同网段直连本来就通，dcutr 不启动——该场景验证的是「不碍事」 |
| **真实 NAT 成功率**（对称 NAT/蜂窝 IPv4 CGNAT/蜂窝 IPv6） | ❌ | 真机联调：各运营商蜂窝 + 家用 NAT 组合的升级成功率矩阵；端口复用增益评估（§2.4 观察项）随此一并 |

## 4. 改动文件清单（预估）

| 文件 | 改动 |
| --- | --- |
| `code/core/Cargo.toml` | libp2p features + `dcutr`（注释写明用途） |
| `code/core/src/p2p/behaviour.rs` | `SparkBehaviour` 加 dcutr 字段 + 构造挂载 |
| `code/core/src/p2p/node/event_loop.rs` | Dcutr 事件分支（成功→地址簿记账/排序提升；失败→debug 日志保底）+ 两处止血注释更新口径 |
| `code/core/src/p2p/node/org_direct.rs` / `rediscovery.rs` | 止血注释同口径更新（无行为变化） |
| `code/core/src/p2p/node/relay_manager.rs` | 零改动（预约保留口径不变） |
| `code/core/spec/p2p-messages.md` | §1 协议清单 +`/libp2p/dcutr`（协议守护落笔） |
| e2e/集成测试 | loopback 三节点打洞冒烟（§3） |

## 5. 风险

- **打洞成功的地址记账污染**：identify 观察地址可能被伪造（对端恶意
  报告任意观察地址）——沿用既有三层身份确认与 `mark_addrs_valid`
  的「实际拨通才记 valid」口径，dcutr 升级的地址同样以「真实握手成功」
  为记账前提，不放宽；
- leaf 移动端打洞增加出站包量（每电路一次升级尝试）——有界，与
  libp2p 默认一致；
- 止血维持意味着对称型 IPv4 NAT 的成功率上限不变（可接受：该场景
  本就结构性低成功率，relay 保底）；
- libp2p 0.56 的 dcutr API/行为差异：实施时以对版本源码为准（本文
  的装配描述按 0.5x 通式写，ctor/事件枚举名以实际编译校准）。

## 6. 分级

**本次必须做**：§2.1 装配与事件、§2.4 注释口径、§3 本机可测项、
§5 spec 清单行。

**真机联调项**：真实 NAT 成功率矩阵 + 端口复用增益评估（§2.4/§3 末行）。

**可后续做**：若真机实测显示 IPv4 CGNAT 成功率过低，评估端口复用
（`allocate_new_port` 翻盘）或猜端口增强；IPv6 优先排序的实测微调
（§4.6.3 阶段 B 细化同批观察）。
