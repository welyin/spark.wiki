# Relay 实施设计（连通性承重墙落地）

> 状态：**设计定稿待评审（2026-09-01，系统架构师）**
> 上游产品文档：[relay-strategy](../../product/relay-strategy.md)（单层模型已定稿）
> 关联：[mobile-leaf-mode](mobile-leaf-mode.md)、[connection-policy](connection-policy.md)。

## 1. 目标与范围

按产品方案落地 relay 单层模型：公网节点自动当选 + `spark:relay` 全网共享池
+ 直连优先的选择纪律 + 壳层两项 UX。本文只覆盖内核与壳层实现设计；
托管节点向导（壳层设置页）见 §5。

**不做**：org:relay 专用记录、服务商默认列表、插件化、DCUtR（roadmap）。

## 2. 内核改动（3 项）

### R1. AutoNAT 公网判定驱动 relay server 自动启停

- 现状：`enable_relay_server` 静态配置（PC 默认 true）。
- 设计：AutoNAT 状态机（libp2p `autonat::NatStatus`）变化时——
  `Public` → 自动启用 relay server 角色（swarm 行为已支持，仅需接线）；
  `Private` → 不主动提供 relay 服务（已运行的继续服务到期，不接受新预约）。
- 落点：`p2p/behaviour.rs`（AutoNAT 事件）→ `P2pNode` 角色开关；
  与既有静态配置的关系：显式 `enable_relay_server: false`（用户手动关）优先于自动判定。
- 动态 IP 降权：AutoNAT Public 但地址轮换快的节点（同前缀地址集合
  变化频率超阈值）标记 `relay_stability=low`，参与排序时降权（见 R2）。

### R2. relay 共享池：`spark:relay` provide / get_providers

- 就绪节点（R1 判定 Public 且角色开启）对约定键 `spark:relay` 做
  `kad.put_record`/`provide`（复用 `begin_dht_provide` 既有路径，
  与 org 网关 provide 同型）；地址 = 本机电路地址的宿主部分（`/p2p/{peerId}`）。
- 客户端（含 leaf，kad client 一次性查询）：无 relay 候选时对
  `spark:relay` 做 `get_providers`，结果按 §3 排序接入预约候选。
- 提供记录周期重发：并入既有 DHT republish 节拍（tick 已有提供记录重发段）。
- leaf 只查不发（leaf 判定默认非公网，R1 不会让它当选）。

### R3. relay 预约候选排序（选择纪律）

`relay_manager::select_relay_candidates` 当前语义：已连接 + hop 能力，
全集回退。改为按纪律排序：

```
直连失败后的 relay 候选序：
  ① 自设备/本组织成员的公网 relay（设备记录/成员表 ∩ relay 能力）
  ② spark:relay 共享池 get_providers 结果
      （按 AutoNAT Public 证据 + 在线时长(peer_activity) + 配额余量 降序）
```

- 每层内按 peer_activity last_seen 降序；跨层不混排；
- 预约目标数沿用 `RELAY_RESERVATION_TARGET`（1 主 1 备）；失败即沉默，
  等下个事件重算（懒连接纪律，无周期重试）；
- leaf 同样按此序（蜂窝手机：① 基本等于「自己人公网 PC」）。

## 3. 壳层 UX（2 项，设置页，非插件）

### U1. relay 状态页

设置 → 网络：展示本机 relay 角色（AutoNAT 判定 + 是否服务中）、当前预约
（relay peer、到期时间、配额用量）、共享池可见 relay 数。数据全部来自
内核事件/状态查询（新增只读查询命令，无写路径）。

### U2. 托管节点向导

设置 → 网络 → 「把这台设备变成公网节点」：

1. 自检：UPnP 映射是否成功 / IPv6 入站是否被拦（对一个已知公网探测点
   做回拨验证）/ 光猫是否桥接（双层 NAT 探测）；
2. 按结果给针对性引导文案：关光猫 IPv6 SPI / 开 UPnP / 光猫改桥接 /
   向运营商申请公网前缀；
3. 达标（AutoNAT 翻 Public）后提示「本机已可为他人提供中继」，状态入 U1。

## 4. 协议守护视角

- 线形零变更：`spark:relay` 复用 kad provide/get_providers 既有线形；
  AutoNAT/identify 是 libp2p 标准协议；
- 需登记：`protocol/p2p/p2p-netstack.md` 增补 `spark:relay` 约定键语义与
  共享池发现流程（随 R2 落地时补登）。

## 5. 实施拆分与验收

| 步 | 内容 | 验收 |
|---|---|---|
| R1 | AutoNAT 驱动 relay 角色自动启停 | SPI 关→开→关翻转时，relay 角色随之启停（真机/模拟 NAT 断言） |
| R2 | spark:relay provide/get_providers | 双节点：A(公网)提供 → B(leaf)get_providers 拿到 A 并预约成功 |
| R3 | 候选排序纪律 | 单测：三梯队排序正确；leaf 只查不发 |
| U1 | relay 状态页 | 状态与内核一致（人工核对） |
| U2 | 托管向导 | SPI 环境实测：自检判出「入站被拦」并给出正确引导 |

验收总口径：双层 NAT + 蜂窝场景两端零路由器配置，经共享池互通；
relay 掉线后客户端下个事件换备，失败沉默。

**实施记录（2026-09-08 A8 核销）**：R1–R3 已落地（2026-09-01 c8c7dfb 起），
R1 验收有 `autonat_status_drives_relay_server_role` 等单测（SPI 真机翻转留
联调）；R2 有双节点 loopback `relay_pool_provide_and_discover_two_nodes`；
R3 有三梯队/leaf 单测。配额（§1「预约限时限量」）补齐两项：
`p2p/behaviour.rs` 配额常量接线单测 + `tests/p2p_relay_quota.rs` 集成测试
（名额满载 → 后来者 `ResourceLimitExceeded` 被拒、释放后补位）。该测试暴露
并修复一个真 bug：预约被拒时 `ListenerClosed` 的 addresses 为空集，按地址
反查归属 relay 失效导致 in-flight 泄漏永不重试——改为 listen_on 登记
`listener_id → relay_peer` 映射反查（`circuit_listeners`）。

**实施记录（A44：tier4 收敛，Unsupported 黑名单）**：R3 梯队④「已连接全集
兜底」会对无 hop 能力的 peer 每 tick 发起预约（A8 修复 in-flight 泄漏后该
重试才显形）。收敛方式：电路监听关闭原因为 `ReserveError::Unsupported`
（预约子流协商失败 = 对端无 relay hop 能力，确定性信号）时记**本地黑名单**
（`p2p:relay:unsupported:<peerId>`，TTL 24h，容量 256 逐出最早过期者），
候选选择出口统一抑制；配额拒绝（`ResourceLimitExceeded`）、超时等其它失败
不进黑名单，既有重试语义不动；预约成功即时解锁（成功证据）。诚实口径：
黑名单是本地观测优化，不是协议惩罚——独立 prefix、纯本地存储、不进任何
同步/交换路径，各节点只按自己的观测记取；TTL 自动过期防永久误伤。
