# Kad 路由表地址过滤：连接风暴（AddrInUse 刷屏）修复

> 状态：**设计裁决**（待实施）
> 关联：核心连接哲学见 [connection-policy](connection-policy) 与 [connection-policy-implementation](connection-policy-implementation)；地址发布见 [peer-rediscovery](peer-rediscovery)；协议规格见 `wiki/protocol/p2p`。
> 角色归属：本方案属网络层（p2p）系统设计，归系统架构师；不涉及 UI。协作方：调试排障（已确凿根因）、执行开发（落地）、代码评审（把关）。

## 1. 问题定义

**症状**：桌面端日志持续刷 `OutgoingConnectionError ... AddrInUse(10048)`，约 1–2 秒一条，属连接风暴噪音。

**已确凿根因（调试排障结论，本设计复述并复核源码佐证）**：
- `swarm_events.rs:471-481` `Identify(Received)` 把对端 `info.listen_addrs` **零过滤** `kad.add_address(&peer_id, addr)` 灌进 kad 路由表。
- 对端上报的 listen_addrs 里混入**本机自己的地址**（127.0.0.1 / ::1 / 本机 LAN IPv4 / 本机公网 IPv6 / ws 地址）。
- libp2p-kad 行为层对**路由表内未连接 peer** 用默认 `PortUse::Reuse`（复用监听端口）自动拨号 → 拨本机监听地址 → 与自监听端口冲突 → `AddrInUse(10048)`。
- 业务 6 个拨号点全用 `allocate_new_port()`（临时端口）不触发；业务拨号路径 `build_dial_targets`（`peer_targets.rs:86`）**已具备自过滤**（`self_addrs.contains` 剔除本机监听地址，`peer_targets.rs:127`）。**全仓库唯一零过滤入 kad 的点就是 identify 路径**。

**本次要解决的**：阻断「本机地址/ws 死地址」进 kad 路由表，消除 kad 自动拨号对本机监听端口 + ws 的重复碰撞。

**本次不解决的（另一层优化，见 §6）**：DHT 手动周期重发与 libp2p 自动 republish 的职责划分、记录 TTL(8h) vs libp2p republish(22h/12h) 的间隙——单列，不并入本次 root fix。

---

## 2. 根因与证据复核（只读）

### 2.1 污染源：identify 零过滤灌 kad

`swarm_events.rs:471-481`（现值）：
```rust
SparkBehaviourEvent::Identify(identify::Event::Received { peer_id, info, .. }) => {
    ...
    if let Some(kad) = self.swarm.behaviour_mut().kad.as_mut() {
        for addr in info.listen_addrs {
            kad.add_address(&peer_id, addr);   // ← 零过滤
        }
    }
}
```

对比业务拨号路径 `build_dial_targets`（`peer_targets.rs:97` + `:127`）已有 `filter_dial_candidate` + `self_addrs.contains` 双重过滤。identify 是唯一漏网口。

### 2.2 日志实证：污染地址确为本机监听地址

`.debug-logs/p2p-capture.err.log` 中 `AddrInUse(10048)` 全部指向**本机监听地址**，但 `peer_id` 是**其他实例**的 PeerId：
- `/ip6/::1/tcp/15002/p2p/12D3KooWS...`（本机 IPv6 loopback）
- `/ip4/127.0.0.1/tcp/15002/p2p/12D3KooWH...`（本机 IPv4 loopback）
- `/ip6/2408:8352:443:cb81:.../tcp/15002/p2p/12D3KooWDC...`（本机公网 IPv6 网段）
- line 18 含 `/ip6/::1/tcp/15002/ws/...`（ws 形态同样中招）

结论：这是**同机多实例 + identify 回环**场景——另一实例（或本实例 observe 到的 external addr）通过 identify 把**我们本机**的监听地址上报回来，kad 收到后 `PortUse::Reuse` 拨号撞上自己的 listener。**跨机地址污染闭环已在日志坐实，非理论推断。**

### 2.3 桌面端 ws 监听确实存在

`mod.rs:498-510 build_listen_addrs`：桌面（非 Android）会 listen `/ip4/0.0.0.0/tcp/{port}/ws` 与 `/ip6/::/tcp/{port}/ws`。ws 地址在 `listen_addr_strings()` 中也会被 identify 观察到、被对端上报、被灌 kad。

---

## 3. 逐条评估

### Q1. identify 灌 kad 加过滤是否安全？桌面 ws 该不该进 kad？

**裁决：identify 灌 kad 必须加过滤，且安全。** 剔除本机地址不会误伤正常 peer 地址匹配：

- **为什么安全**：kad 路由表里加 `self_listen_addr_set()` 的地址，唯一作用就是让 libp2p-kad 在需要时 `PortUse::Reuse` 自动拨这些地址。本机监听地址**永远不可能作为对端可达地址**（那是本机自己的 listener），剔除它们不影响任何真实 peer 的路由能力。peer 匹配按 PeerId 进行，地址只是拨号候选；删掉本机地址只是少了一个必然失败的候选，不会让合法 peer 从路由表消失。
- **对端用相同端口**：若对端确实与本机同端口（如都监听 15002），那对端的地址是 `/ip4/<对端IP>/tcp/15002`，与本机监听地址 `/ip4/<本机IP>/tcp/15002` **IP 不同**，不冲突。`self_listen_addr_set()` 剔的是「IP+端口 精确等于本机监听地址」的条目，按 Multiaddr 字符串比对，不会误伤同端口不同 IP 的合法对端。
- **`filter_dial_candidate(addr, is_android)` 在桌面保留 ws 的后果**：会继续让对端上报的 ws 地址进 kad → kad 用 `PortUse::Reuse` 拨 ws → 撞本机 ws listener → **仍 AddrInUse**（日志 line 18 已现 `/ip6/::1/tcp/15002/ws`）。所以**仅套用 `filter_dial_candidate` 不足以根治**，它只剔除通配地址与 Android ws，桌面 ws 会漏进。

**桌面 ws 到底该不该进 kad？——裁决：不该进（拨号侧），但可保留在路由表（不拨）。**

关键区分：**「进 kad 路由表」与「被 kad 自动拨号」是两件事。**

| 场景 | 是否该在路由表 | 是否该被自动拨 |
|---|---|---|
| 本机监听地址 | 否（必然自撞） | 否 |
| 对端 **TCP** 地址 | 是（真实可达） | 是 |
| 对端 **ws** 地址 | 可保留（真实可达，浏览器/ws 中继需要） | **桌面端否** |

权衡：
- **DHT 路由能力**：ws 节点/浏览器/ws 中继是真实可拨对象，剔除它们的 ws 地址会让 kad 无法路由到这些节点，削弱 DHT 覆盖（尤其浏览器端与 ws 中继）。
- **AddrInUse 噪音**：桌面端自己监听 ws，`PortUse::Reuse` 拨任何 ws 地址都会与自 ws listener 冲突（Windows 上 ws 与 tcp 同端口 15002，复用它即撞 `0.0.0.0:15002` 上同时绑定的 ws+tcp listener）。

**推荐方案**：identify 灌 kad 时对每条地址做三层过滤：
1. 剔除 `self_listen_addr_set()` 中的**本机监听地址**（含 ws 形态——ws 复用同端口，本机 ws 监听同样自撞）；
2. 剔除通配地址（`filter_dial_candidate` 已有逻辑，通配不可路由）；
3. **桌面端剔 ws 形态**（`/ws`、`/wss` 段），与 Android 对齐。

即：**桌面端 ws 地址不进 kad**。理由：桌面自监听 ws 使「拨 ws 必自撞」成立，其 AddrInUse 代价 > 保住桌面侧对浏览器/ws 节点的 DHT 拨号收益。浏览器/ws 节点仍可通过**它们的 TCP 地址**被路由（若其上报 TCP 地址）；纯 ws-only 节点（纯浏览器）本就不该由桌面 kad 直拨——浏览器无法与桌面 TCP 互通也难成 Spark DHT 主力路由对象，且 Spark 桌面到桌面的主链路是 TCP。

> 边界诚实：若未来桌面去掉 ws listener 或改用独立 ws 端口，此取舍需重评（见 §7「做不到的部分」）。

### Q2. `seed_kad_routing` 加过滤是否必要？

**裁决：必要，且与 identify 修复互补（非冗余）。**

- `dht.rs:25-56 seed_kad_routing` 在启动时把 `OverlayPeerStore` 邻居池现有条目回灌 kad。邻居池地址来源多样（Mdns/Connect/Exchange/identify 入池），**其中 Exchange 路径（DHT 命中三层确认后入池，`dht.rs:384`）与 mdns 路径可能携带被对端侧污染的地址**——这些地址在邻居池里若未过自过滤，会在 seed 时二次入 kad。
- 与 identify 修复的关系：identify 修的是「**本次会话运行时**新灌入 kad」的入口；seed 修的是「**启动时**从持久化邻居池回灌」的入口。两个入口独立，修复 identify 不覆盖 seed，反之亦然。**两者都要加同款过滤**，否则启动瞬间仍可能闪一次 AddrInUse。
- 但要注意：`seed_kad_routing` 的地址来自**已持久化的邻居池**，池内地址经 `store.remember` 时**已经传了 `self_addrs` 做自过滤**（`swarm_events.rs:106` 等）。所以池内理论上已无本机监听地址。**seed 加过滤是防御纵深（防历史脏数据/防 ws 混入），非当前必然触发路径。** 优先级低于 identify 修复，但应一并做（改动极小，复用同一过滤 helper）。

### Q3. 修复后 kad 路由表还会有哪些地址？对 DHT 自举/查询/peer 发现的影响？

**修复后 kad 路由表仍含**：对端上报的**非本机 TCP 地址**（IPv4/IPv6 公网、LAN、relay `/p2p/<relay>/p2p-circuit` 电路地址等）。这些是真实可达对象，kad 正常维护、自动拨号（`PortUse::Reuse` 对非本机地址不撞，安全）。

**风险影响**：
1. **DHT 自举**：`seed_kad_routing` 末尾 `kad.bootstrap()` 依赖路由表非空。过滤掉本机地址后，若邻居池恰好只剩本机/ws 污染地址（极少数异常场景），路由表可能过空导致 bootstrap 无目标。**风险低**：正常邻居池含大量真实对端 TCP 地址。需保证过滤不把合法 TCP 地址也误删（Q1 已论证不会）。
2. **DHT 查询（GetRecord/GetProviders/GetClosestPeers）**：这些查询向路由表节点发起。剔除本机/ws 死地址后，查询目标更精准，**消除无效拨号**，查询更快、更少噪音，**净收益**。
3. **peer 发现（mdns/DHT 命中）**：peer 发现独立于 kad 路由表（mdns 走 `OverlayPeerStore`，DHT 命中走三层确认入池）。kad 路由表过滤不影响发现机制本身，只影响「发现到的地址是否值得 kad 拨号」。**无负面影响**。

综合：**风险低，且消除噪音是净收益。** 唯一需留意的极端情形是路由表过空导致自举退化，可加一条诊断日志观察（见 §6）。

### Q4. 最小改动范围？是否要动 libp2p kad 配置？

**最小改动范围**：
| 文件/函数 | 改动 | 是否必须 |
|---|---|---|
| `swarm_events.rs:471-481` `Identify(Received)` | 遍历 `info.listen_addrs` 时按 §3-Q1 三层过滤后再 `kad.add_address` | **必须（root fix）** |
| 新增/复用地址过滤 helper | 建议把三层过滤抽成 `EventLoop` 方法（如 `filter_kad_addrs`），供 identify 与 seed 复用 | 必须（DRY，避免两处漂移） |
| `dht.rs:25-56` `seed_kad_routing` | 对每条回灌地址套同款过滤 | **建议（防御纵深）** |
| `swarm_events.rs:122` `ConnectionEstablished` 灌 kad | 兜底断言：剔除 self 地址后再 add_address | **建议（兜底）** |

**不动**：业务 6 个拨号点（已 `allocate_new_port` + `build_dial_targets` 自过滤）；`is_port_reuse_failure` 日志降级（见 Q5）；`PortUse` 相关——业务不背锅，kad 默认 Reuse 行为不必改。

**是否要动 libp2p kad 配置（record_publication_interval / provider_publication_interval）？——裁决：本次不动，单列另一层优化（§6）。**

理由：本次是**拨号风暴**修复，与「记录重发节奏」正交。改 `record_publication_interval`/`provider_publication_interval` 属于 DHT 记录生命周期优化，独立评估，不应混入本次 root fix 以缩小回归面。

### Q5. 是否影响已提交的 `is_port_reuse_failure` 日志降级（7c177fd）？

**裁决：保留，不撤销；root fix 落地后可视情况保留为永久兜底。**

- `is_port_reuse_failure`（`swarm_events.rs:327`）把 AddrInUse 降级为 debug，是**症状止血**（防刷屏），与本次**根因修复**（消除 AddrInUse 来源）是两个层面：
  - root fix 消除「本机/ws 地址进 kad → 拨号自撞」的主要来源；
  - 但**其它潜在的自撞来源**（如对端上报了未被三层过滤覆盖的异常地址、未来新入口漏过滤）仍可能出现 AddrInUse。保留日志降级作为**兜底防刷屏**是合理的。
- **不建议立即撤销**：即使 root fix 后 AddrInUse 归零，日志降级本身无副作用（只是少打一条噪音），保留成本为零。可在 root fix 落地并观察一段时间后，确认零 AddrInUse，再评估是否把该降级日志改为带诊断字段的精确输出。

### Q6. 架构裁决总纲

**方案可行、安全、符合连接哲学。**

- **符合连接哲学**：项目连接哲学是「事件驱动懒拨号 + 有目的的拨号」——kad 对路由表的自动拨号（`PortUse::Reuse`）拨本机死地址是**无目的的浪费**，过滤它正是哲学的直接落实（类似 connection-policy §11.2「不做无目的的拨号浪费」的精神）。
- **安全**：过滤只删「必然失败的本机/ws 死地址」，不误伤合法对端，不影响 peer 匹配、DHT 查询、peer 发现（Q3 论证）。
- **分层正确**：改动全在 p2p 层事件处理（swarm_events/dht），不动 kernel 门面、不动协议线形、不动存储键。**无对外契约变更**，不需要 golden vectors 升级。

**实施边界**：
- 改：identify 灌 kad 过滤（root fix）+ 抽公共过滤 helper + seed 兜底 + ConnectionEstablished 兜底。
- 留：业务拨号点、`is_port_reuse_failure` 降级、libp2p kad 配置（另一层优化）。

---

## 4. 候选方案对比

| 方案 | 能力边界 | 代价 | 风险 | 结论 |
|---|---|---|---|---|
| **A. 仅 identify 灌 kad 加 self_addr + ws 过滤（root fix）** | 消除主污染源；桌面 ws 不再进 kad | 极小（一处 + helper） | 低；极端情况路由表略空 | **推荐** |
| B. A + seed_kad_routing 兜底过滤 | 覆盖启动回灌路径 | 极小（复用 helper） | 低 | 采纳（与 A 合并实施） |
| C. A + ConnectionEstablished 兜底 | 覆盖连接建立即时灌 kad 路径 | 极小 | 低 | 采纳（兜底） |
| D. 改 libp2p kad `PortUse` / `record_publication_interval` | 治另一层问题 | 中；牵动 kad 行为/记录生命周期 | 中 | 不做（另一层优化） |
| E. 仅保留日志降级（不修根因） | 只止血刷屏，不消除来源 | 零 | AddrInUse 持续存在 | 不采纳（治标不治本） |

---

## 5. 实施拆分

> 前置：无（本方案纯 p2p 层，无跨层依赖；落地即可独立提交）。

| 步 | 内容 | 涉及文件/层 | 依赖 |
|---|---|---|---|
| S1 | 抽公共过滤 helper `filter_kad_addr(addr) -> bool`（本机监听剔除 + 通配剔除 + ws 剔除），落在 `swarm_events.rs` 或独立 `peer_targets` helper | p2p / swarm_events | 无 |
| S2 | `Identify(Received)` 遍历时用 helper 过滤后再 `kad.add_address`（root fix） | p2p / swarm_events | S1 |
| S3 | `seed_kad_routing` 回灌前套同款过滤（防御纵深） | p2p / dht | S1 |
| S4 | `ConnectionEstablished` 灌 kad 处加 self 地址断言兜底 | p2p / swarm_events | S1 |
| S5 | 加一条诊断日志：identify 收到但被过滤的地址计数（观察跨机污染闭环是否复现） | p2p / swarm_events | S2 |
| S6 | 单测：identify 灌入本机/ws/通配地址被过滤，合法对端 TCP 地址保留 | p2p / tests | S2–S4 |

---

## 6. 另一层优化（本次不做，单列）

**DHT 手动周期重发 vs libp2p 自动 republish 的职责划分**：
- 现状：手动 tick 每 240 tick（60s/tick ≈ 4h）重发节点存在记录与 provided 记录（`tick.rs:64-82`），记录 TTL=8h（`DHT_RECORD_TTL_SECS`）。
- libp2p-kad 底层 PutRecordJob/AddProviderJob 默认 22h/12h 自动 republish **本地持有且未过期的记录**。本地记录 8h 后过 TTL 被 MemoryStore 清理，**libp2p 22h/12h 的自动 republish 在本地记录过期后才触发，届时记录已失效**，自动 republish 实际不生效。
- 结论：**当前手动 4h 重发（< 8h TTL）是必要兜底**，不能让 libp2p 接管。若要「删 tick 手动重发」，须先把 `record_publication_interval`/`provider_publication_interval` 调到 **< 8h**（如 6h）让 libp2p 在本地记录过期前接管。这涉及 kad 记录生命周期语义与「record 过期即远端删除」的风险（6h 重发期内若偶发失败，记录 8h 仍会过期，需重发节奏 < TTL 留余量）。
- **裁决：本次不纳入**。当前手动 4h < 8h 安全；libp2p 接管是「少一处自维护」的优化，但引入 kad 配置敏感性，收益小、回归面大，单列评估。

---

## 7. 风险与回滚

**风险**：
- **路由表过空退化（低）**：极端情况下（邻居池几乎只剩污染地址），过滤后 bootstrap 目标过少。缓解：S5 诊断日志观察；`seed_kad_routing` 只在 `added=true` 时 bootstrap，可加「过滤后仍有 ≥1 条」守卫。
- **桌面 ws DHT 能力微降（低）**：桌面 kad 不再拨纯 ws 地址。缓解：浏览器/ws 节点通常也上报 TCP 地址；Spark 桌面间主链路为 TCP。诚实标注：**纯 ws-only 节点无法被桌面 kad 路由**，这是取舍而非缺陷。

**回滚**：改动集中于 2 个函数 + 1 个 helper，且只影响「哪些地址进 kad 路由表」。若出现路由退化，撤销 S2/S3/S4 即可完整回退，无存储/协议残留。`is_port_reuse_failure` 降级始终保留作为兜底，回滚期日志不刷屏。

---

## 8. 是否需先诊断再修

**裁决：不需要再「先诊断坐实」，可直接修 root fix。** 跨机地址污染闭环已在 `.debug-logs/p2p-capture.err.log` 坐实（§2.2），证据充分。S5 的过滤计数诊断日志作为**修复后验证手段**（确认污染仍被拦截、且计数归零）即可，不必阻塞 root fix。

---

## 9. 做不到的部分（诚实标注）

1. **纯 ws-only 节点（纯浏览器）无法被桌面 kad 路由**——桌面自监听 ws 使「拨 ws 必自撞」成立，取舍剔除。若未来桌面移除 ws listener 或 ws 独立端口，需重评。
2. **根因的远端侧**：我们无法控制其他实例/对端上报了本机地址；root fix 只保证**本端**不把死地址用于拨号，不改变对端行为。跨端协议上无强制「不得上报他人本机地址」的约束（也不该有——本机地址的语义是对端视角的 reachability）。
3. **libp2p 自动 republish 接管手动重发**：本次不做，需单独评估（§6）。

## 10. 决策点（需人拍板）

1. **桌面 ws 剔除进 kad 是否接受**「纯 ws-only 节点不可被桌面 DHT 路由」的取舍？本设计推荐接受（§3-Q1），但这是产品级连通性取舍，需确认。
2. **libp2p republish 接管手动重发**是否单独立项评估（§6）？本设计推荐不纳入本次。
3. **`is_port_reuse_failure` 降级日志**保留为永久兜底（本设计推荐），还是 root fix 稳定后撤除？本设计推荐保留。
