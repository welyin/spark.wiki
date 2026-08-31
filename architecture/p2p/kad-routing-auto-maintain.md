# Kad 路由表自动维护：去掉手动 add_address，让 libp2p 底层接管

> 状态：**设计裁决**（待实施）
> 关联：核心连接哲学见 [connection-policy](connection-policy)；既有修复见 [kad-addr-filtering](kad-addr-filtering) 与 [wrong-peer-id-address-pollution](wrong-peer-id-address-pollution)；地址发布见 [peer-rediscovery](peer-rediscovery)；DHT 协议规格见 `wiki/protocol/p2p-dht`。
> 角色归属：本方案属网络层（p2p）系统设计，归系统架构师；不涉及 UI。协作方：调试排障（已确凿根因）、执行开发（落地）、代码评审（把关）。

## 1. 问题定义

**症状**：Spark 手动 `kad.add_address` 灌入对端/邻居池/identify 广播的地址（含本机/共享/ws/不可达），导致 libp2p-kad 行为层对**未连接 peer 路由表内地址**用默认 `PortUse::Reuse` 自动拨号 → `AddrInUse(10048)` / `WrongPeerId` / 大量拨号刷屏。

**已确凿根因（复核 libp2p-kad 0.48.0 源码 + Spark 源码）**：
- Spark 当前 3 处 `kad.add_address`：`swarm_events.rs` ConnectionEstablished(:129-134)、identify Received(:513-521)、`dht.rs` seed_kad_routing(:49-56)，全被 `filter_kad_addr` 过滤（peer_targets.rs:139-168）。
- 两个既有修复（kad-addr-filtering 3945e55、wrong-peer-id cfceac8）都在「手动干预 + 过滤」路线上打补丁——**filter 挡住了污染，但没去掉「为什么需要手动灌」这个根**。

**本次要解决的**：把 kad 路由表维护**收敛回 libp2p 底层**——去掉 ConnectionEstablished 与 identify 的手动 `add_address`，只保留 seed 种子 + `OnConnected` 自动插入 + periodic_bootstrap，让 kad 自己管路由表。

**本次不解决的**：
- 邻居池（OverlayPeerStore）的地址污染与 remember 回灌——那是 wrong-peer-id 方案的收敛域，保留。
- DHT 手动周期重发 vs libp2p 自动 republish——单列于 [dht-republish-libp2p](dht-republish-libp2p) 裁决（节点存在记录保留手动重发），不并入。
- 广播侧（`listen_addr_strings` 并入私有 external）——wrong-peer-id 根治，不并入。

---

## 2. 根因与源码复核（只读）

### 2.1 libp2p-kad 0.48.0 默认 OnConnected，连接即自动插入

`behaviour.rs`：
- `Config::new` 默认 `kbucket_inserts: BucketInserts::OnConnected`（:234）。Spark 未调 `set_kbucket_inserts`，故用此默认。
- kad 子流 `ProtocolConfirmed` 时调用 `connection_updated(peer, address, Connected)`（:2297）。
- `connection_updated` 中，对 **dialer 方向** 才传 `Some(remote_addr)`，listener 方向传 `None`（:2288-2295）。
- `connection_updated` 走 `BucketInserts::OnConnected` 分支：`(Some(a), OnConnected)` → `entry.insert(...)` 自动插入 kbucket（:1379-1396）；`(None, _)` → `UnroutablePeer`，**不插入**（:1368-1371）。

**推论**：凡是我们**主动拨号**（dialer 方向）连上且 kad 子流确认的 peer，kad 已自动用**拨号用的真实 remote_addr** 插入路由表。这与 Spark ConnectionEstablished 手动 add 的 `endpoint.get_remote_address()` **完全相同** → **手动 add 纯冗余**。

### 2.2 identify 自动维护 swarm 地址簿，但不进 kad

`libp2p-identify-0.47.0/behaviour.rs`：
- 收到对端 identify 后，默认（`cache_size=100`，:185）经 `discovered_peers` 把对端 `listen_addrs` 通过 `ToSwarm::NewExternalAddrOfPeer` 注入 **swarm 的 peer 地址簿**（:464-472），供**业务拨号**用——**无需应用层手动处理**。
- identify 是独立 behaviour，**不会跨 behaviour 调用 `kad.add_address`**。identify 学到的地址要进 kad 只能靠应用层手动灌。

**推论**：identify 自动管的是「swarm 拨号地址簿」，不是「kad 路由表」。Spark 手动 identify→kad 是**额外的、污染源的**注入，非底层必需。

### 2.3 kad bootstrap 需要路由表非空

`behaviour.rs`：`bootstrap()` 用 `kbuckets.closest_keys(&local_key)` 选目标，空则 `Err(NoKnownPeers)`（:992-999）。periodic_bootstrap_interval 默认 5min（:236）。

**推论**：**首次启动路由表必须被播种**才能 bootstrap 进入 DHT 网络。`seed_kad_routing` 是唯一冷启动通道。

### 2.4 业务拨号不依赖 kad 路由表

Spark 业务拨号（connect 命令、org/dm 直连、rediscovery）全走 **OverlayPeerStore 邻居池地址**（`build_dial_targets`），非遍历 kad 路由表。kad 路由表仅用于 **DHT 查询/记录** 基础设施（向路由表节点发 GetRecord/GetClosestPeers 等）。

---

## 3. 逐条评估

### Q1. 去掉 ConnectionEstablished + identify 的 add_address 是否安全？

**裁决：ConnectionEstablished 冗余可去；identify 是污染主源，可去，接受覆盖取舍。**

| 路径 | 去掉后 kad 路由表是否受影响 | 裁决 |
|---|---|---|
| ConnectionEstablished（:129-134） | **无影响**——kad OnConnected 已自动用同一 remote_addr 插入（§2.1） | **去**（冗余） |
| identify（:513-521） | **覆盖下降**——listener 方向连接的 peer 不再进 kad（OnConnected 不插 listener）；对端广播的额外监听地址不再进 kad | **去**（污染主源，接受取舍） |

**为什么去掉 identify 是安全取舍**：
1. **已连接 peer 的 dialer 方向**：OnConnected 已插入（干净地址），kad 不会对已连接 peer 用路由表地址重拨（知道已连接）。
2. **DHT 查询**：Spark DHT 用于 rediscovery（按 peerId 查记录），向**路由表节点**发查询。路由表节点长期在线、多被主动拨过，OnConnected 覆盖足够。
3. **对端发现（mdns/DHT 命中→邻居池）**：独立于 kad 路由表，不受影响。
4. **污染消除是净收益**：identify 灌入的 listen_addrs 是 AddrInUse/WrongPeerId 的污染主源。去掉后，kad 路由表地址来源 = OnConnected（干净 remote_addr）+ seed（filter 后邻居池），**天然干净**。

**诚实标注的覆盖缺口**：**listener 方向连接的对端**（对端拨我们）不进 kad 路由表。业务上：对端主动拨我们通常意味着对端已知道我们地址、且能回拨我们；我们要回拨对端时，其地址来自邻居池/DHT 记录（swarm 地址簿由 identify 自动维护），不依赖 kad 路由表。DHT 路由节点的可达性由 OnConnected（主动拨）与 seed 保证。**此缺口对 Spark DHT 主场景无实质影响**。

### Q2. identify 的地址是否真的需要进 kad 路由表？

**裁决：不需要。identify 自动维护 swarm 地址簿（供拨号），足够；identify 地址进 kad 是多余且污染源的注入。**

- identify 的 `NewExternalAddrOfPeer` 已把对端 listen_addrs 注入 swarm peer 地址簿（§2.2），业务拨号覆盖完整。
- kad 路由表不需要对端全部监听地址——它只需要「peer 可达」。已连接 peer 由 OnConnected 覆盖；未连接 peer 由 DHT 查询经路由表节点发现（这些节点由 OnConnected/seed 保证可达）。
- 权衡结论：identify 灌 kad 的「多地址候选」价值，远低于「污染 → AddrInUse/WrongPeerId」代价。**去掉。**

### Q3. seed_kad_routing 的角色

**裁决：保留（严格过滤），是首次自举的必需。**

- 去掉 ConnectionEstablished/identify 手动灌后，**首次启动路由表为空**。kad `bootstrap` 需路由表非空（§2.3），periodic_bootstrap（5min）+ OnConnected 只能在**已有至少一个已知节点**后自动扩展，不能冷启动。
- `seed_kad_routing`（dht.rs:49-56）从**持久化邻居池**回灌并 `bootstrap()`，是全新节点进入 DHT 网络的唯一通道。多设备/首次配对场景依赖它拿到第一个 DHT 节点。
- **seed 不是污染源**：邻居池地址经 `store.remember` 已 self 过滤，seed 又套 `filter_kad_addr` 二次过滤（防历史脏数据/ws）。**保留**是正确收敛边界。

**候选对比**：
| 方案 | 能力 | 代价 | 结论 |
|---|---|---|---|
| **保留 seed（严格过滤）** | 冷启动 + 防脏数据 | 极小 | **推荐** |
| 依赖 periodic_bootstrap + OnConnected | 冷启动无目标（路由表空无法 bootstrap） | DHT 网进不去 | 不采纳 |

### Q4. 已做的 filter_kad_addr / M9 remove_address / 黑名单的去留

| 项 | 去掉手动灌后是否仍需要 | 裁决 |
|---|---|---|
| **filter_kad_addr**（peer_targets.rs:139-168） | 去掉 identify/ConnectionEstablished 后**仅 seed_kad_routing 使用** | **保留**（seed 防御纵深仍需） |
| **M9 remove_address + 黑名单**（swarm_events.rs:362-414, addr_blacklist） | **仍需要**——邻居池污染地址（来自对端广播 remember，非本端手动 add）仍会被业务拨号 → WrongPeerId | **保留**（wrong-peer-id 收敛闭环） |
| M9 中的 `kad.remove_address`（:406-413） | kad 路由表仍含 OnConnected 自动插入的 peer；对端广播污染致 WrongPeerId 时，从 kad 删地址仍防 kad 对断开 peer 用污染地址重拨 | **保留** |
| `is_port_reuse_failure` 日志降级（:338-348） | 兜底防刷屏 | **保留** |

**关键澄清**：去掉手动 add_address **只消除「本端主动灌污染地址」**，**不消除**「对端 remember 回灌邻居池污染地址」→ 业务拨号 → WrongPeerId 的链路。M9/黑名单是**收敛**必要闭环（wrong-peer-id-address-pollution Q4：根治止新 + 收敛清旧 + 防未升级对端回灌，缺一不闭环）。**两个 commit 都不推翻，仅 identify 路径的 filter_kad_addr 调用随 add_address 退役。**

### Q5. 实施边界

**改（去掉）**：
- `swarm_events.rs:129-134`（ConnectionEstablished `kad.add_address` 块）——整块删除。
- `swarm_events.rs:508-531`（identify Received 中 `filter_kad_addr` + `kad.add_address` 遍历块）——整块删除，保留 peer_protocols 记录与 S5 诊断可留（降为观察 identify 收到的污染计数，可选）。

**留（不动）**：
- `dht.rs:49-56` `seed_kad_routing`（含 `filter_kad_addr` + bootstrap）。
- M9 `hard_delete_on_deterministic_failure` + 黑名单（含 `kad.remove_address`）。
- `is_port_reuse_failure` 降级。
- `filter_kad_addr` 本身（peer_targets.rs）——seed 用。

**libp2p kad 配置**：
- **不动 `set_kbucket_inserts`**——保持默认 `OnConnected`，正是「让底层自己管」。（可显式 `set_kbucket_inserts(BucketInserts::OnConnected)` 使意图清晰，属可选文档化，不改变行为。）
- **不动 periodic_bootstrap**（默认 5min）。
- 不做 `set_kbucket_timeout` 等新配置——避免引入回归面。

**单测调整**：
- 删 ConnectionEstablished/identify 灌 kad 的测试（若存在），或改为断言「不再手动 add_address」。
- 保留 filter_kad_addr 的 seed 过滤单测。
- 保留 M9/黑名单单测。

### Q6. 风险与回滚

**风险**：
1. **DHT 路由覆盖略降（低）**：listener 方向连接的对端不进 kad。缓解：Spark 主动拨号为主（connection-policy 懒拨号），dialer 方向为主，OnConnected 覆盖绝大多数；DHT 查询向路由表节点发起，这些节点长期在线且被主动拨过。
2. **对端发现变慢（低）**：identify 仍自动维护 swarm 地址簿供业务拨号；DHT 竞速 rediscovery 走 GetRecord 到路由表节点，不受影响。对端发现机制（mdns/DHT 命中→邻居池）独立于 kad 路由表。**无实质变慢**。
3. **冷启动退化（低）**：若邻居池为空（全新无历史），seed 无目标，路由表空 → 首次 bootstrap 失败。缓解：与现有 wrong-peer-id 的「公共基础节点」供给一致（peer-rediscovery §6 三合一 bootstrap 节点），这是既有设计边界，非本方案引入。

**验证**：
- 实机观察 AddrInUse / WrongPeerId 归零（连接风暴消失）。
- seed 后 bootstrap 成功（路由表非空，DHT 查询/rediscovery 正常）。
- 加诊断日志：seed 回灌计数、OnConnected 自动插入观察（确认 kad 底层在管）。

**回滚**：改动集中于删除 2 处 add_address 块，回滚即恢复，无存储/协议残留。seed/M9/黑名单保留，无破坏。

### Q7. 架构裁决总纲

**可行、安全、符合「让底层自己管」原则。** 收敛方向正确。

- **核心洞察**：libp2p-kad `OnConnected` 已自动插入「已连接 peer 的干净地址」（§2.1），ConnectionEstablished 手动 add 是冗余；identify 手动 add 是污染主源且其「多地址候选」对 kad 路由边际价值低、污染代价高（§3-Q1/Q2）。**收敛到「seed 种子 + OnConnected 自动维护 + periodic_bootstrap」是正确方向。**
- **符合连接哲学**：项目哲学「事件驱动懒拨号 + 不做无目的拨号浪费」——手动灌污染地址让 kad 自动拨死地址是**无目的浪费**，收敛正是哲学落实。
- **分层正确**：改动全在 p2p 层事件处理（swarm_events/dht），不动 kernel 门面、不动协议线形、不动存储键。**无对外契约变更**，不需要 golden vectors 升级。
- **不推翻两个 commit**：`filter_kad_addr` 仍被 seed 用；wrong-peer-id 的 M9/黑名单仍必要。**仅简化**：identify 路径的 filter_kad_addr 调用随 add_address 退役。
- **诚实标注的硬边界**：kad 路由表不再包含 listener 方向连接对端的地址（OnConnected 不插 listener）——换取消除污染，对 Spark DHT 主场景无实质影响（§3-Q1 覆盖缺口）。

---

## 4. 候选方案对比

| 方案 | 能力边界 | 代价 | 风险 | 结论 |
|---|---|---|---|---|
| **A. 去 ConnectionEstablished + identify 手动 add；留 seed；kad 默认 OnConnected** | 让 kad 底层自动维护；消除污染源 | 极小（删 2 块 + 调单测） | 低；listener 方向连接对端不进 kad | **推荐** |
| B. A + 显式 `set_kbucket_inserts(OnConnected)` | 同 A，意图文档化 | 极小 | 低 | 采纳（可选） |
| C. 只去 ConnectionEstablished，保留 identify | 污染主源仍在 | 小 | AddrInUse/WrongPeerId 持续 | 不采纳（不彻底） |
| D. 保留全部手动 add + 继续打 filter 补丁 | 治标 | 持续维护 | 污染持续 | 不采纳（不收敛） |
| E. A + 调 `set_kbucket_timeout` / 其它 kad 配置 | 额外调参 | 中；牵动 kad 行为 | 中 | 不做（避免回归面） |

---

## 5. 实施拆分

> 前置：无（纯 p2p 层，无跨层依赖；落地即可独立提交）。

| 步 | 内容 | 涉及文件/层 | 依赖 |
|---|---|---|---|
| S1 | 删 `swarm_events.rs:129-134` ConnectionEstablished `kad.add_address` 块（保留 filter_kad_addr 的 self_addrs 获取若被别处用则清理） | p2p / swarm_events | 无 |
| S2 | 删 `swarm_events.rs:508-531` identify Received 中 `filter_kad_addr` + `kad.add_address` 遍历块（保留 peer_protocols 记录） | p2p / swarm_events | 无 |
| S3 | （可选）`behaviour.rs` kad 装配显式 `set_kbucket_inserts(BucketInserts::OnConnected)` 文档化意图 | p2p / behaviour | 无 |
| S4 | 加诊断日志：seed 回灌计数 + kad OnConnected 自动插入观察（验证底层接管） | p2p / dht + swarm_events | 无 |
| S5 | 单测调整：删/改灌 kad 相关测试；保留 filter_kad_addr seed 单测与 M9/黑名单单测 | p2p / tests | S1–S2 |
| S6 | 实机验证：AddrInUse/WrongPeerId 归零 + DHT 自举/rediscovery 正常 | 实机 | S1–S5 |

---

## 6. 做不到的部分（诚实标注）

1. **kad 路由表不再包含 listener 方向连接对端的地址**——`OnConnected` 不插 listener（behaviour.rs:2289-2295, 1368-1371）。换取消除污染。Spark DHT 主场景（rediscovery 查询路由节点）不受影响。
2. **未连接 peer 的 identify 广播地址不进 kad**——DHT 对「未拨号但对端广播地址」的 peer 不直接路由；经 DHT 查询按 peerId 找记录再拨，路由表节点由 OnConnected/seed 保证可达。
3. **邻居池污染（对端 remember 回灌）仍需 M9/黑名单收敛**——本方案只管 kad 路由表，不管邻居池（wrong-peer-id 收敛域）。
4. **首次冷启动需邻居池非空**——全新无历史设备依赖公共 bootstrap 节点供给（peer-rediscovery §6），非本方案引入的边界。

---

## 7. 决策点（需人拍板）

1. **listener 方向连接对端不进 kad 路由表**是否接受？本设计推荐接受（§3-Q1 覆盖缺口），换取消除污染。若未来发现 DHT 对「被动接入的 Server 节点」路由依赖强，需单列评估 listener 方向地址处理。
2. **S3 显式 `set_kbucket_inserts(OnConnected)`** 是否采纳（纯文档化意图，不改变行为）？本设计推荐采纳。
3. **S4 诊断日志**是否纳入实施（seed 回灌计数 + OnConnected 观察，验证底层接管）？本设计推荐纳入。
