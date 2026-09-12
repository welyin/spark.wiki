# 阶段四D dcutr 打洞接入 — 协议守护会签记录

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：`p2p-netstack`（已迁 code 仓库 docs/protocol/foundation/p2p/） §1.1 services 清单新增的 Rust 侧
> dcutr 接入行（阶段四D）
> 依据文档：dcutr-hole-punch 设计（wiki/architecture，§2.1）
> 结论：**通过**（清单行与实现逐点一致；无需修订，无连带章节）

## 1. 逐点核对（规格 vs 实现）

| 清单行声明 | 实现核对 | 结论 |
| --- | --- | --- |
| Rust 侧 `SparkBehaviour` 挂载 libp2p `/libp2p/dcutr` | `p2p/behaviour.rs:254` `pub dcutr: Toggle<libp2p::dcutr::Behaviour>`；:439-443 `dcutr::Behaviour::new(local_peer_id)` | ✅ |
| 官方标准协议、零自定义线形 | libp2p 标准 behaviour，无自定义帧/信封——协议面无需新增线形章节 | ✅ |
| 电路连接建立后自动尝试打洞升级直连，失败电路中继保底 | `node/swarm_events.rs:868-891` Dcutr 事件分支：成功仅记日志（直连记账走 ConnectionEstablished 既有路径），失败 debug 日志、relay 预约照常维护（中继保底不变）；dcutr 每次电路建立自动重试，应用层零补逻辑 | ✅ |
| 依赖 identify + relay client（前置已挂） | behaviour.rs:247 identify、:250 relay_client 均已挂载 | ✅ |
| 默认开 | `behaviour.rs:276/:289`（`enable_dcutr` 默认 true）+ `node/mod.rs:110/:136/:431`（节点配置默认 true 并透传） | ✅ |
| 关 = 旧端形态（对端不发起升级） | Toggle 关停后 identify 协议清单不含 `/libp2p/dcutr`（behaviour.rs:274-275、node/mod.rs:107-109 注释） | ✅ |
| 与 TS 侧既有 `dcutr()` 同协议协商，TS↔Rust 直通 | §1.1 services 清单本已有 TS 侧 `dcutr()`（:15）；同一名义协议 `/libp2p/dcutr`，协商面一致 | ✅ |
| 旧端不挂 dcutr → 协商缺失即不尝试，现状不变 | libp2p 协议协商语义 + Toggle 关停口径（同上） | ✅ |
| leaf/桌面同挂 | behaviour.rs:251-253 注释（客户端行为，与 relay server 无关）；`leaf_mode` 不影响 dcutr 挂载（node/mod.rs:427-431 透传不受 leaf 分支干预） | ✅ |

## 2. 连带章节检查

- §1.1 services 清单是 protocol 目录中唯一枚举 libp2p services 的章节
  （全目录检索 `autoNAT`/`uPnPNAT` 仅此一处命中）——无其他清单需同步；
- 帧约定（§4）、直连协议（§19）、DHT/邻居池/版本探测各篇不涉 dcutr
  （dcutr 是连接升级机制，不新增应用层线形）——无需连带更新；
- golden vectors 无涉（无自定义线形，无向量可钉）。

## 3. 处置

- 清单行「待协议守护会签」标注已清除，替换为会签指向（p2p-netstack.md:18）；
- 规格原文未改动（措辞准确）。

## 4. 会签结论

**通过**：§1.1 dcutr 接入行与实现（behaviour.rs Toggle 挂载、默认开、
node/mod.rs 开关透传、swarm_events.rs 尽力升级 + 中继保底）逐点一致；
TS↔Rust 同协议互通、旧端无破坏的声明成立；无连带章节、无向量影响。
