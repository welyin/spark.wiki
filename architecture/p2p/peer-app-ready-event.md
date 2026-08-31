# 应用层连接确认事件（PeerAppReady）：根因修复 P2P 循环拨号

> 状态：**设计裁决，待实施**（2026）。根因已用 `dm_direct` 加 backtrace 实证（100% 确凿），最小验证已做（注释 host/mod.rs profile-sync 投递后 OutgoingConnectionError 归零）。
> 关联：根因上下文见 [connection-policy-implementation](connection-policy-implementation)（§2.4.1 误判 on_peer_connected 为「通畅挂点」）、[connection-policy](connection-policy)（事件驱动懒拨号哲学）、[personal-data-sync](personal-data-sync)（profile-sync 语义）、[social-feed](social-feed)（§6.3 补投 flush）、[peer-rediscovery](peer-rediscovery)（三层确认 ①②③）。
> 协作方：前端/壳层消费 `P2pEvent::PeerConnected` 与 `local_node_info().connected_peers` 做「节点是否连接」判断——本篇裁决其语义，涉及 UI 展示口径调整处标注，落 `wiki/ui/` 的由 UI 设计与开发跟进（本篇只定事件语义，不改 UI 实现）。

---

## 1. 问题定义

### 1.1 要解决的问题

P2P 循环拨号（conn_id 到 96 持续累积）的根因是**把 transport 层连接建立当成了应用层就绪**：

- libp2p `SwarmEvent::ConnectionEstablished` 是 **transport 层（TCP）连接建立事件**，不代表对端是 Spark 节点、也不代表 Spark 应用层协议可通信。
- 好友 Q4npo1vQ 的某个地址 TCP 短暂连上 → 触发 `ConnectionEstablished`（`num_established==1`）→ `host.on_peer_connected`（swarm_events.rs:208 → host/mod.rs:416）→ 好友匹配 → 投递 profile-sync → `dm_direct` → 拨号。
- 但应用层握手失败/立即断开 → 系统显示"没连接任何节点"；Q4npo1vQ 的多个地址反复 TCP 连上 → 每次 0→1 都触发 profile-sync 投递 → 反复拨号。

**最小验证**（用户已做，100% 确凿）：注释 host/mod.rs:505-519 的 on_peer_connected profile-sync 投递后，`OutgoingConnectionError` 从几十条 → **0 条**；`[p2p-dm-direct]` 从持续累积 → 仅 2 条（device-sync + profile-sync 各 1 次）。**根因确凿：on_peer_connected 里的 profile-sync 投递（进而 dm_direct 拨号）就是循环拨号的源。**

### 1.2 不解决的问题（边界）

- **不做"冷却/退避"**：需求明确「失败直接放弃，连一次不通就放弃，不做周期性重试」。本设计不引入新的重试/退避机制。
- **不改 libp2p 拨号内核**：循环拨号的**触发源**在 on_peer_connected 过早投递，拨号行为本身（`begin_dm_attempt`）正确。改的是「何时触发投递」，不是拨号器。
- **不改协议线形**：版本探测 `/spark/version/1.0.0`、dm `/spark/dm/1.0.0` 线形都不动。本次只改**事件语义与投递时机**，不新增/修改线上字节。

### 1.3 心智参照 vs 架构约束

- **用户心智**："节点连上了" = 对端是我的好友/自设备，且能收我消息（应用层可通信）。transport 层 TCP 是否连着，用户不关心、也不该由它决定业务投递。
- **架构约束**：无服务器模型 ⇒ 无厂商推送即时达；连不上就不投，等下次连接再投。事件驱动懒拨号哲学（connection-policy §5.2）不变。

---

## 2. 现状与根因（代码级）

### 2.1 事件链（根因路径）

```
SwarmEvent::ConnectionEstablished (swarm_events.rs:202 num_established==1)
  ├─ peer_connected_since.insert (relay 资历)
  ├─ emit(P2pEvent::PeerConnected)               ← transport 层事件
  ├─ host.on_peer_connected(peer_id)             ← transport 层钩子
  │    └─ 好友匹配 → 投递 profile-sync (host/mod.rs:505-519)   ←【根因源】
  │         └─ node.dm_direct(&target, envelope) → 拨号
  │    └─ maybe_spawn_device_notice_broadcast (M1)
  │    └─ flush_pending_for_recipient (social-feed §6.3 补投)
  ├─ complete_rediscovery_confirm (peer-rediscovery 三层确认②③)
  └─ begin_version_probe (rr_protocols.rs:25)    ← 应用层就绪探测（已存在！）
```

关键事实：

- **`P2pEvent::PeerConnected`（swarm_events.rs:205）只在 `num_established==1` 时发**，即"首个连接"语义。但它是 **transport 层**事件：TCP 连上即发，不等应用层。
- **`begin_version_probe`（rr_protocols.rs:25）已在每次 ConnectionEstablished 触发**（in-flight 去重），对端回 `/spark/version/1.0.0` → `resolve_version_response` → `host.on_peer_version(&version, peer)` + `emit(P2pEvent::PeerVersion)`（rr_protocols.rs:64）。**版本探测成功 = 对端响应 Spark 版本协议 = 应用层可通信**。这是现成的"应用层就绪"信号，只是目前无人消费做投递。
- `KernelHost` **未 override `on_peer_version`**（P2pHost trait 默认空实现，host.rs:107）；`P2pEvent::PeerVersion` 前端 api/types.ts 有 DTO 但**未用于"节点已连接"判断**。
- `host.on_peer_connected` **仅一个调用方**（swarm_events.rs:208），改动面收敛。

### 2.2 "节点是否连接"判断点（transport 层口径，需统一改）

当前各层用 **transport 层 `connected_peers`**（`self.swarm.connected_peers()`）或 `PeerConnected` 事件判断"已连接"：

| 判断点 | 位置 | 当前口径 | 是否需改 |
|---|---|---|---|
| `self_device_links`（自设备连接集） | p2p_ops.rs:227 事件泵 + 断连剔除 | `P2pEvent::PeerConnected/Disconnected`（transport） | **需改**：应基于应用层就绪 |
| org_sync tick 自设备连接侧维护 | org_sync/tick.rs:318 | `self_device_links` | 随上游改 |
| `local_node_info().connected_peers` → 壳层 | event_loop.rs:735 | `swarm.connected_peers()` | 需评估：壳层"已连接节点"展示 |
| 会话 `online` 字段 | message_ops/views.rs:45 | `online_peers`（来自 connected_peers） | 需评估 |
| org_overview `connected_peers` | org_overview.rs:101 | `info.connected_peers` | 需评估（组织成员在线） |
| device_ops 设备在线 | device_ops.rs:62 | `info.connected_peers` | 需评估 |
| `begin_dm_attempt` 已连接短路 | dm.rs:58-60 | `swarm.is_connected` | **保留**（transport 层直发优化，非"已连接"展示） |
| `begin_exchange`/`begin_recovery` 邻居过滤 | rr_protocols.rs:91,233 | `connected_peers()` | **保留**（transport 层协议可达即可用） |
| relay_manager 选 hop | relay_manager.rs:42 | `connected_peers()` | **保留**（transport 层） |

**裁决原则**（见 §4.6）：**"用户可感知的节点已连接/在线"** 判断点（前端展示、会话 online、自设备连接集、组织成员在线）改用应用层就绪信号；**"transport 层协议可达"** 判断点（dm/org-share 已连接短路直发、peer-exchange/recovery 邻居过滤、relay hop 选择）**保留 transport 口径**——这些是"这条 TCP 连接能发 request-response 帧"，不依赖应用层语义，改了反而漏发。

---

## 3. 逐条裁决

### 3.1 【裁决 1】应用层连接确认事件的定义

**裁决：以「版本探测成功 `on_peer_version` / `P2pEvent::PeerVersion`」作为应用层连接确认的唯一判定，不额外要求 identify 也成功。**

理由：

1. **版本协议本身就是 Spark 应用层协议之一**（`/spark/version/1.0.0`，constants.rs:8）。对端能回版本帧，说明：
   - 对端是 **Spark 节点**（非 Spark 节点不会监听 `/spark/version/` 协议，libp2p 协议协商会失败）；
   - **同一条连接上应用层 request-response 可通信**（版本协议与 dm/org-share/peer-exchange 走同一 libp2p connection 上的同构 request-response 栈）。版本通，通常其余 Spark 协议也通。
2. **版本探测已现成、in-flight 去重、连接级即时触发**（swarm_events.rs:213），改造成本最低、无新协议。
3. **identify（三层确认②）不保证到达**：identify 是 libp2p 行为层，`Identify::Received` 可能迟到/在某些连接上缺省，且它只证明"对端 libp2p 节点带 /spark/ 协议"，**不证明应用层帧往返成功**。以 identify 做投递门槛会把简单问题复杂化。
4. **非 Spark 对端**：版本探测失败（`resolve_version_failure`，rr_protocols.rs:73-80）→ 不触发 `on_peer_version` → **不投递 profile-sync**。这正是需求要求的"对端是 Spark 节点才投递"。对非 Spark 节点，`on_peer_connected`（transport）仍然发 `PeerConnected` 事件（前端可能想展示"有连接"），但不投任何业务信封。

> **边界（诚实标注）**：版本探测成功 ≠ 对端一定成功处理 dm 信封。dm 信封还有验签/落库/限流等下游环节。但本设计只要求"应用层可通信才投递"，不要求"对端一定接受"——后者由信封投递结果决定（失败即放弃，见 §3.4）。
>
> **是否要"identify + version 都成功"更严谨？** 需求 2 要求"对端是 Spark 节点 + 应用层可通信"。identify 提供"Spark 节点"（/spark/ 前缀），version 提供"应用层可通信"。**理想态是两者都满足**。但工程上 version 成功已同时蕴含"Spark 节点"（非 Spark 无法协商版本协议），identify 是冗余。**结论：version 单独足够**，不引入 identify 依赖，避免 identify 迟到导致投递延迟/漏投。若未来发现 version 通但其余 Spark 协议不通的实例（当前无证据），再升级为 identify+version 双确认（见决策点）。

### 3.2 【裁决 2】`on_peer_connected`（transport 层）职责重分配

**裁决：transport 层 `on_peer_connected` 只保留"transport 层责任"，业务投递全部移到应用层确认后。**

| 职责 | 当前位置 | 裁决 | 去留 |
|---|---|---|---|
| `emit(P2pEvent::PeerConnected)` | swarm_events.rs:205 | **保留在 transport 层**（语义重定义为"transport 层首个连接建立"，供前端展示连接状态/会话 online 刷新） | 保留 |
| `peer_connected_since.insert`（relay 资历） | swarm_events.rs:204 | **保留 transport 层**（relay 资历制基于连接存在时长，与应用层无关，见 plugin-dist §8.6） | 保留 |
| `complete_rediscovery_confirm`（三层确认②③） | swarm_events.rs:211 | **保留 transport 层**（rediscovery 竞速确认需要连接建立这个时机，是独立的确认链，不依赖版本探测） | 保留 |
| `begin_version_probe` | swarm_events.rs:213 | **保留 transport 层**（版本探测就是要抢在连接建立时发起，越早越好） | 保留 |
| profile-sync 投递（host/mod.rs:505-519） | on_peer_connected | **移除**，移到应用层确认后（§3.3） | 迁移 |
| `maybe_spawn_device_notice_broadcast`（M1 补发） | host/mod.rs:479-482 | **移到应用层确认后**（自设备建连且可通信才值得发设备通知） | 迁移 |
| `flush_pending_for_recipient`（补投 dm:pending） | host/mod.rs:493-504 | **移到应用层确认后**（见 §3.4 策略） | 迁移 |
| `host.on_peer_connected` 调用本身 | swarm_events.rs:208 | **从 ConnectionEstablished 移除**；改为 `host.on_peer_app_ready` 钩子在版本确认后调用（新钩子，见 §3.3） | 重构 |

**关键点**：`P2pEvent::PeerConnected`（transport 层事件）**保留**，但语义明确为"transport 层首个连接建立"，**不再触发任何业务投递**。业务投递由新事件 `PeerAppReady` 驱动。

### 3.3 【裁决 3】新事件/新信号

**裁决：新增 `P2pEvent::PeerAppReady`（应用层就绪）事件 + `P2pHost::on_peer_app_ready` 钩子；`PeerConnected` 与 `PeerAppReady` 语义明确区分。**

**新增事件**：

```rust
/// 应用层就绪：版本探测成功（对端响应 /spark/version/1.0.0），
/// 同一连接上 Spark 应用层协议可通信。作为 profile-sync / flush_pending /
/// device-notice 等业务投递的唯一触发信号。
PeerAppReady {
    peer_id: String,
    app_version: String,
},
```

**新增钩子**（P2pHost trait，默认空实现，KernelHost override）：

```rust
/// 应用层就绪（版本探测成功）。替换 on_peer_connected 作为业务投递触发点。
fn on_peer_app_ready(&mut self, _version: &str, _peer_id: &str) {}
```

**语义区分**：

| 事件 | 层 | 触发时机 | 语义 | 消费方 |
|---|---|---|---|---|
| `PeerConnected` | transport | TCP 首个连接建立 | "有 TCP 连接" | 前端连接状态/会话 online 刷新、relay 资历（内存态）、rediscovery 确认 |
| `PeerAppReady`（新） | application | 版本探测成功 | "对端是 Spark 节点且应用层可通信" | **业务投递**（profile-sync/flush_pending/device-notice）、"节点已连接/在线"判断 |

**前端/壳层"节点是否连接"判断改用哪个？** —— 见 §4.6：**展示类用 `PeerAppReady`**；会话 `online`、设备在线、自设备连接集都应基于 `PeerAppReady`。`PeerConnected` 仅在需要"传输层连通"细节时保留（当前前端 `scheduleOnlineRefresh` 触发逻辑可保留，但 `online` 字段的真值判定要基于 `PeerAppReady` 维护的集合）。

**接线点**：`resolve_version_response`（rr_protocols.rs:55-71）在 `parse_peer_version_response` 成功后，追加：

```rust
if let Some(version) = direct::parse_peer_version_response(&response) {
    self.host.on_peer_app_ready(&version, &peer.to_base58());   // 新钩子
    self.emit(P2pEvent::PeerAppReady { peer_id: ..., app_version: version });
    // 保留或迁移原 on_peer_version + PeerVersion 事件
}
```

### 3.4 【裁决 4】投递时机与失败放弃

**裁决：profile-sync 在应用层确认后投递一次；失败直接放弃（不重试、不因后续 ConnectionEstablished 重复触发）。补投 dm:pending 走"入队等待下次连接补投"（与 profile-sync 不同策略，二者语义本就不同）。**

#### 3.4.1 profile-sync 的"投递一次 + 失败放弃"

- **触发**：`on_peer_app_ready`（应用层确认）→ 好友匹配 → 投 profile-sync 一次。
- **失败即放弃**：profile-sync 是**尽力而为**的展示字段互推（personal-data-sync §1.1 表格：profile-sync 是记录级 LWW + 握手回发）。投递失败（dm_direct 不可达/对端拒绝）**不重试、不入 pending 队列、不记状态**——资料展示字段的临时缺失，靠**下次资料变更广播**（`broadcast_profile_to_friends`）或**下次应用层连接重新投递**自然补上。
- **幂等**：profile-sync 是 LWW 幂等信封，重复投递无害，故**无需"该好友已投递"持久状态标记**。但为避免**单次连接内因 `num_established` 0→1 抖动重复触发**，需**内存态 per-peer 去重**：应用层确认对同一 `(peer_id, connection)` 只投一次。由于应用层确认只发生一次（每次新连接 `begin_version_probe` 重新发起），天然满足"每连接投一次"；**不引入持久状态**。

> **为什么 profile-sync 不需要"已放弃"状态标记？** 因为它不是终态语义。放弃 = "本次连接不投了"，下次应用层连接建立时**重新投**（连接就绪本身就是"该好友可能上线了"的信号）。这与需求 4"失败直接放弃、不做周期性重试"一致——放弃的是**当前这次**，不是永远。若某好友持续无法应用层确认，就永远不会触发投递（`on_peer_app_ready` 不会来），自然不产生循环拨号——这正是根因修复点。

#### 3.4.2 dm:pending 补投（flush_pending）策略差异

**dm:pending 补投必须保留"入队等待下次连接"语义，与 profile-sync 的"失败即放弃"不同**：

- `dm:pending:`（social-feed §6.3/§6.4）承载 **chat 消息/feed/好友请求等有产品承诺的离线消息**，失败**必须**保留在队列等下次连接补投（前端显示"对方离线，将在其上线后送达"）。这是"离线消息"产品承诺的正式落地（messages §8.4）。
- profile-sync 是**展示字段**，无失败 UI、无产品承诺，失败放弃是合理的。
- **两者触发点统一**：都在应用层确认后 `flush_pending_for_recipient`。但 **profile-sync 是一次性即发即弃**；**flush_pending 是"把 pending 队列里的存量密文重发一遍"**——重发结果按应答出队/留队（flush.rs），留队的等下次连接。

> **结论**：把 profile-sync 与 dm:pending 补投**在应用层确认后一起做**（都在 `on_peer_app_ready` 内，先 flush_pending 再发 profile-sync，或反之，顺序无强约束）。profile-sync 失败不改变 pending 队列；dm:pending 失败留队。二者不是"同策略"而是"同触发点、不同结果语义"。

### 3.5 【裁决 5】调用点影响梳理

**改动面清单**（详见 §5 实施拆分）：

**p2p 层（core/src/p2p）**：
- `node/mod.rs`：`P2pEvent` 新增 `PeerAppReady` 变体。
- `host.rs`：`P2pHost` trait 新增 `on_peer_app_ready`（默认空实现）；保留 `on_peer_connected`（transport 语义）。
- `node/swarm_events.rs:202-214`：`num_established==1` 分支**移除 `host.on_peer_connected` 调用**；保留 `emit(PeerConnected)`、`peer_connected_since`、`complete_rediscovery_confirm`、`begin_version_probe`。
- `node/rr_protocols.rs:55-71`：`resolve_version_response` 成功分支追加 `host.on_peer_app_ready` + `emit(P2pEvent::PeerAppReady)`。

**kernel 层（core/src/kernel）**：
- `host/mod.rs:416` `on_peer_connected`：**改为 `on_peer_app_ready`**，内部保留好友匹配 + `maybe_spawn_device_notice_broadcast` + `flush_pending_for_recipient` + profile-sync 投递（重新放开被注释的 505-519），签名从 `(&mut self, peer_id: &str)` 改为 `(&mut self, version: &str, peer_id: &str)`（对齐 P2pHost trait）。
- `p2p_ops.rs:227`：事件泵 `PeerConnected` 维护 `self_device_links` 改为消费 `PeerAppReady`（自设备连接集 = 应用层就绪的自设备）；`PeerDisconnected` 仍按 transport 剔除（连接断了应用层必然不可用）。

**前端/壳层（code/app）**：
- `api/types.ts`：P2pEventDto 新增 `PeerAppReady`。
- `stores/messages.ts:264`：`PeerAppReady` 也触发 `scheduleOnlineRefresh`；会话 `online` 真值判定改为基于应用层就绪集合（见 §4.6）。

**测试（core/tests/*）**：多数测试 `wait_for(P2pEvent::PeerConnected)` 断言连接建立。**需评估**：若测试依赖 `PeerConnected` 后立即能发业务（如 dm），需改为等 `PeerAppReady`。`P2pEvent::PeerConnected` 仍会发（transport 语义保留），但业务投递时序后移，**依赖"PeerConnected 后即可投递"的测试要补 `PeerAppReady` 等待**。

### 3.6 【裁决 6】"节点已连接"判断一致性

**裁决：把"用户可感知的已连接/在线"判断点从 transport 口径迁移到应用层就绪（`PeerAppReady`）口径；"transport 协议可达"判断点保留 transport 口径。**

**需改（用户可感知在线）**：

| 判断点 | 现口径 | 改法 |
|---|---|---|
| `self_device_links`（p2p_ops.rs:227） | `PeerConnected` 增/`PeerDisconnected` 减 | 增改用 `PeerAppReady`；减保持 `PeerDisconnected` |
| 会话 `online` 字段（message_ops/views.rs:45） | `online_peers`（transport connected_peers） | `online_peers` 来源改为"应用层就绪集合"（新增维护的应用层就绪 peerId 集合） |
| 设备在线（device_ops.rs:62） | `info.connected_peers` | 同上 |
| org_overview 组织成员在线（org_overview.rs:101） | `info.connected_peers` | 同上（组织成员是否"在线"对用户是应用层语义） |
| 前端 `scheduleOnlineRefresh`（messages.ts:264） | `PeerConnected/Disconnected` | 触发加 `PeerAppReady`；真值判定用应用层就绪集合 |

**不改（transport 协议可达）**：
- `begin_dm_attempt` 已连接短路（dm.rs:58）：发 request-response 帧只需 transport 连上，保留 `swarm.is_connected`。
- `begin_exchange`/`begin_recovery` 邻居过滤（rr_protocols.rs:91,233）：协议可达即可，保留。
- relay hop 选择（relay_manager.rs:42）：transport 层，保留。
- org_direct.rs:96,125 已连接过滤：发请求只需 transport 可达，保留。

**实现方式**：在 `EventLoop` 增加**应用层就绪 peerId 集合**（内存 `HashSet<PeerId>`），`resolve_version_response` 成功时插入、`ConnectionClosed`（`num_established==0`）时移除。`local_node_info().connected_peers` 提供两套口径或加新字段 `app_ready_peers`，供壳层/前端取"应用层就绪连接"。**S1 先只提供新集合，壳层迁移；不做破坏性移除旧字段**（回滚友好，见 §4.7）。

### 3.7 【裁决 7】风险与回滚

#### 3.7.1 会漏的真实连接成功场景

| 场景 | 影响 | 评估 |
|---|---|---|
| **版本探测超时但连接可用**（对端 TCP 通、Spark 版本协议响应慢/丢帧） | 不触发 `PeerAppReady` → 不投 profile-sync、不 flush pending | **真实风险**。但版本探测是 request-response 即时往返，超时属罕见；且 dm:pending 补投会**在用户主动发消息时由 `begin_dm_attempt` 懒拨号兜底**（消息发送即补投时机，social-feed §6.3「下次发送触发」），不会永久卡死。profile-sync 靠下次资料变更广播兜底。**可接受**。 |
| identify 未到但版本已通 | 版本成功即 `PeerAppReady`，不受 identify 影响 | 无风险（§3.1 已裁决不依赖 identify） |
| 对端是 Spark 但版本协议版本号更高/旧不兼容 | 版本协商失败 → 不投递 | 新/旧版本互通属协议兼容问题，超出本设计范围；当前单版本，无此问题 |

#### 3.7.2 对 DM 投递、org 同步送达率影响

- **DM 投递送达率**：DM 主路径是**用户主动发消息时懒拨号**（`begin_dm_attempt`），不依赖 `on_peer_connected`。本改动只影响**连接建立时**的 profile-sync 展示字段互推与 dm:pending 补投时机。dm:pending 补投从"transport 连上即 flush"改为"应用层确认后 flush"，**时序后移但覆盖不减少**（应用层确认后对端更可能真正收得到）。**送达率不降反升**（避免向半死连接发信封）。
- **org 同步送达率**：org 同步（org-share/orgsync/org-pull）走各自的 `connect_peer`/懒拨号路径，**不经 on_peer_connected**。本改动不影响 org 同步送达率。
- **自设备同步（pdsync）**：`self_device_links` 改为应用层就绪口径后，`self_hello_now` 只向"应用层就绪"的自设备发 hello。**这更准**（transport 连上但应用层没握手成功的自设备，发了也是白发）。无送达率损失。

#### 3.7.3 回滚复杂度

- **低**。改动集中在**事件接线点**（swarm_events.rs / rr_protocols.rs / host/mod.rs），无协议线形变更、无存储 schema 变更、无持久状态。
- **S1 回滚**：恢复 `swarm_events.rs:208` 的 `host.on_peer_connected` 调用即可（旧钩子保留）。
- **S2 回滚**：恢复 p2p_ops.rs 事件泵消费 `PeerConnected` 即可。
- 建议：S1 与 S2 **可分可合**。S1 是根因修复（删过早投递），S2 是判断口径统一，可独立上线。

### 3.8 【裁决 8】架构裁决 + 实施边界

**裁决：方案可行，且是 root fix。分两阶段实施。**

- **是否可行**：是。应用层确认信号（版本探测）**已存在**，只需把它从"观察事件"升级为"投递触发事件 + 连接状态口径"。根因（transport 事件驱动业务投递）被消除，循环拨号源头掐断。
- **分层合规**：新增钩子 `on_peer_app_ready` 属 p2p → kernel 的**回调门面**（与 `on_peer_connected` 同层）；`PeerAppReady` 事件属 `P2pEvent` 事件线（p2p → 壳层）。不越层：纯逻辑层（org/contact/message）不受影响，编排在 kernel 门面，投递在 p2p，网络只在 p2p。
- **不动对外契约**：协议线形（version/dm 帧）零改动；`P2pEvent` 序列化线形新增一个变体（向后兼容，旧壳层忽略未知变体）。存储键零改动。

---

## 4. 实施拆分

### S1（核心，独立可提交）：新增应用层确认事件 + 投递迁移

**目标**：掐断循环拨号根因。**前置：无。**

涉及层级：p2p 层 + kernel 门面。

1. `core/src/p2p/host.rs`：`P2pHost` trait 新增 `on_peer_app_ready(&mut self, version: &str, peer_id: &str)`（默认空实现）。
2. `core/src/p2p/node/mod.rs`：`P2pEvent` 新增 `PeerAppReady { peer_id: String, app_version: String }`。
3. `core/src/p2p/node/swarm_events.rs:202-214`：`num_established==1` 分支**删除 `self.host.on_peer_connected(...)`**；保留 `emit(PeerConnected)`、`peer_connected_since`、`complete_rediscovery_confirm`、`begin_version_probe`。
4. `core/src/p2p/node/rr_protocols.rs:55-71`：`resolve_version_response` 成功分支追加 `self.host.on_peer_app_ready(&version, &peer.to_base58())` + `emit(P2pEvent::PeerAppReady { .. })`。
5. `core/src/kernel/host/mod.rs`：把 `on_peer_connected` 改造为 `on_peer_app_ready`（保留好友匹配、`maybe_spawn_device_notice_broadcast`、`flush_pending_for_recipient`，**重新放开 profile-sync 投递**，签名对齐 trait）。
6. `core/tests/*`：排查依赖"`PeerConnected` 后即可发业务"的用例，补 `PeerAppReady` 等待。

**验收**：循环拨号（conn_id 累积、OutgoingConnectionError 刷屏）消失；好友应用层确认后 profile-sync 正常投递一次；`[p2p-dm-direct]` 不再持续累积。

### S2（独立，可后置）：连接状态口径统一到应用层就绪

**目标**：消除"transport 连上但应用层未确认"的"假在线"残留。**前置：S1。**

涉及层级：p2p 层 + kernel 门面 + 壳层。

1. `core/src/p2p/node/event_loop.rs`：新增应用层就绪 peerId 集合（`HashSet<PeerId>`），`resolve_version_response` 插入、`ConnectionClosed(num_established==0)` 移除。
2. `core/src/p2p/node/mod.rs` `LocalP2PNodeInfo`：新增 `app_ready_peers: Vec<String>`（保留 `connected_peers` 供 transport 口径）。
3. `core/src/kernel/p2p_ops.rs:227`：事件泵 `self_device_links` 增改用 `PeerAppReady` 维护；`PeerDisconnected` 保持剔除。
4. `core/src/kernel/message_ops/views.rs` / `device_ops.rs` / `org_overview.rs`：`online`/设备在线/组织成员在线取 `app_ready_peers`。
5. `code/app/src/api/types.ts`：新增 `PeerAppReady` DTO；`code/app/src/stores/messages.ts:264` 会话 `online` 真值判定迁移（协作 UI，落 `wiki/ui/`）。

**验收**：对端 transport 连上但版本未确认时，前端不显示"在线"；应用层确认后才在线。

### S3（收尾，可选）：文档回写

1. `connection-policy-implementation.md` §2.4.1：更正"on_peer_connected 为通畅挂点"表述为"transport 层事件，业务投递已迁移到 PeerAppReady"。
2. `social-feed.md` §6.3：补投触发点由"PeerConnected 钩子"改为"PeerAppReady（应用层确认）"。
3. `personal-data-sync.md` / `p2p_ops.rs` 注释：同步口径。

---

## 5. 风险与回滚（汇总）

| 风险 | 等级 | 缓解 |
|---|---|---|
| 版本探测超时但连接可用 → 漏 profile-sync/flush_pending | 低 | flush_pending 由"发送即补投"兜底；profile-sync 由资料变更广播兜底 |
| 前端依赖 `PeerConnected` 的在线判断短期不同步 | 低 | S2 才迁移，S1 保留 `PeerConnected` 事件，前端不破 |
| 测试因时序后移失败 | 中 | S1 内同步排查补 `PeerAppReady` 等待 |
| 对端版本协议不兼容 | 低 | 当前单版本；协议兼容超出本设计 |

**回滚**：S1 恢复 swarm_events.rs:208 调用即可；S2 恢复 p2p_ops.rs 消费 `PeerConnected` 即可。无持久状态、无线形变更，回滚低风险。

---

## 6. 决策点（需人拍板）

1. **是否把 `P2pEvent::PeerConnected` 也逐步废弃**（前端只用 `PeerAppReady`）？还是保留 `PeerConnected` 作为 transport 语义事件供 relay 资历/rediscovery/调试用？**建议保留**（有独立用途，见 §3.2），但业务投递永不挂它。
2. **会话 `online` 字段真值**：迁移到应用层就绪后，`online` 将**延迟一个版本探测往返**（TCP 连上 → 版本确认）才变 true。用户可感知的"上线延迟"（毫秒~秒级）是否接受？**建议接受**（对端能通信才显示在线更诚实）。
3. **`app_ready_peers` 新字段 vs 直接改 `connected_peers` 语义**：S2 建议**新增字段保留旧字段**（回滚友好、transport 口径仍被内部使用）。是否接受长期双字段并存？

---

## 7. 涉及文件/函数清单（速查）

**p2p 层**：
- `core/src/p2p/host.rs`：`P2pHost::on_peer_app_ready`（新钩子）
- `core/src/p2p/node/mod.rs`：`P2pEvent::PeerAppReady`（新变体）、`LocalP2PNodeInfo::app_ready_peers`（S2）
- `core/src/p2p/node/swarm_events.rs`：`ConnectionEstablished` 分支（删 on_peer_connected）
- `core/src/p2p/node/rr_protocols.rs`：`resolve_version_response`（追加应用层就绪钩子 + 事件）
- `core/src/p2p/node/event_loop.rs`：应用层就绪集合 + `local_node_info` 新字段（S2）

**kernel 层**：
- `core/src/kernel/host/mod.rs`：`on_peer_connected` → `on_peer_app_ready`
- `core/src/kernel/p2p_ops.rs`：事件泵 `self_device_links` 消费 `PeerAppReady`（S2）
- `core/src/kernel/message_ops/views.rs` / `device_ops.rs` / `org_overview.rs`：online 口径迁移（S2）

**壳层**：
- `code/app/src/api/types.ts`、`code/app/src/stores/messages.ts`：PeerAppReady DTO + online 口径（S2）

**测试**：`core/tests/p2p_*.rs` 等 `wait_for(PeerConnected)` 用例（S1 排查）

**文档**：`connection-policy-implementation.md` §2.4.1、`social-feed.md` §6.3、`personal-data-sync.md`（S3）
