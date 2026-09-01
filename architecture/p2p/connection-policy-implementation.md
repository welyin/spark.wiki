# 连接策略：事件驱动懒拨号——实施追踪

> 关联：核心设计见 [connection-policy](connection-policy)（v1 评审已确认，§11 三点已决）。
> 实施顺序依赖：本方案是所有「断线恢复」类改造（peer-rediscovery、org-data-sync、social-feed S3）的上游连接哲学。

## 1. 实施路径总览

| 步 | 内容 | 依赖 | 风险 |
|---|---|---|---|
| M1 | **只读核对发送路径懒拨号能力**（connection-policy §6） | 无 | 低（只读） |
| M2 | 登录流程改「读清单 → DHT 刷新 → 拨一次」（§3.2） | M1 | 中（改登录链路） |
| M3 | 组织空间改「网关优先 + 够用即停」（§4），删组织候选周期拨号 | M1, M2 | 中（改 orgsync） |
| M4 | 个人空间改「懒拨号」（§5），删自设备周期补拨 + 断线自动竞速 | M1, M2 | 中（改 rediscovery 触发） |
| M5 | 删覆盖网周期补拨 + 冷却期逻辑（§7.1/§7.3） | M3, M4 | 低（覆盖网有 DHT/relay 兜底）——[x] 完成，见 §7 |

> 原 M6「发送拨号失败计数 + 暂不可达标记」已随 §11 裁决取消。

---

## 2. M1 核对结论（只读，2026-08 完成）

> 只读核对发送路径的懒拨号能力，未改任何代码。核对范围：DM 投递、orgsync 推送、自设备同步、以及 social-feed S3 所需的补充点。

### 2.1 DM 投递路径——**已具备懒拨号**

**现状行为（引用代码）**：
- 发送入口 `Kernel::prepare_chat_delivery`（`code/core/src/kernel/dm_delivery.rs:61`）先 `resolve_conv_peer` 解析对端，再 `spawn_chat_delivery`。
- `spawn_chat_delivery`（`code/core/src/kernel/dm_delivery/spawn.rs:108`）spawn 到 runtime，调用 `node.dm_direct(&peer, envelope)`。
- `dm_direct`（`code/core/src/p2p/node/api.rs:236`）发 `Command::DmDirect` → `begin_dm_attempt`（`code/core/src/p2p/node/dm.rs:39`）。
- **无连接时确实逐地址拨号**：`begin_dm_attempt` 先做已连接短路（dm.rs:49-72，`swarm.is_connected` 为真则直发），否则 `merge_neighbor_addresses`（合并邻居池最新地址，dm.rs:224）+ `build_dial_targets`（`p2p/peer_targets.rs:75`，逐地址 + 自动补 `/p2p/<peerId>` 尾段、IPv6 优先排序）构造目标队列，`dial_next_org_target` 逐个拨号（`p2p/node/org_direct.rs:111`）。
- **拨号失败状态机**：逐地址串行尝试，全部耗尽时 `finish_exhausted`（`p2p/node/event_loop.rs:110`）对 DM 返回 `Ok(None)`。kernel 层据此：
  - chat 消息：`spawn_chat_delivery` 回写 `failed` 状态（CAS，`set_message_status_if_sending`），前端收 `ChatStatus` 事件；用户可手动 `message_resend`（`message_ops/send.rs:383`）重发——**非自动离线队列，失败即标 failed 待用户重发**。
  - 控制/设备同步信封：`spawn_deliveries`（spawn.rs:37）尽力而为，失败静默，**不入重试**。
  - 邀请类（org-invite / friend-request 等「丢失即静默卡死」信封）：`spawn_deliveries_with_retry`（spawn.rs:79）带 2s/5s 退避重试，`delivery_needs_retry` 判定瞬态/终态。

**判定**：**已具备懒拨号**。发送时无连接 → 拨号一次（逐地址）→ 失败 → 消息标 failed（非丢失，可重发）。这正是 §5.2 要的「检查到目标 peer 无连接 → 拨一次 → 成功发 / 失败入离线待投」。

**对方案的意义**：DM 路径**无需补「无连接则拨一次」**——已经拨。改的是**上游**：`resolve_conv_peer` 的地址来源（静态 FriendRecord.peer → DHT 刷新地址，M2）、以及**删周期补拨后**确保断连时有路径再拨（懒拨号已覆盖）。

> ⚠️ 注意一个语义差异：chat 失败标 `failed`（用户手动重发），**没有自动离线队列**。connection-policy §5.2 说「失败入离线待投」、§9 说「失败入离线队列」——但现状 DM 聊天消息失败是 failed + 手动重发，非自动离线队列。这与 social-feed S3 要建的 `dm:pending:` 离线补投是**同一需求的两种形态**。M3/M4 实施时需裁决：是沿用现有「failed + 手动重发」，还是接入 S3 的 `dm:pending:` 自动补投。**建议：M1 阶段明确此分歧点，避免后续重复实现**（见 §3.3）。

### 2.2 orgsync 推送路径——**已具备懒拨号**（org-share 旧链路）

**现状行为（引用代码）**：
- 推送入口 `push_org_to_known_members`（`code/core/src/kernel/org_sync/push.rs:181`）：读取组织记录 → `sync_recipients` 取成员 → 逐成员端点 `sync_org_to_member`。
- `sync_org_to_member`（push.rs:29）：推送前**先 `node.connect_peer(node_info)` 显式拨号**（push.rs:79），再 `wait_topic_subscriber` 等订阅者，然后直连 `org_share_direct` 优先 → pubsub 5 次重试兜底。
- **无连接时不跳过，而是拨号**；`connect_peer` 失败即 `map_err` 提前返回。成员离线不视为失败（push.rs:205-209 仅告警，预录模型）。
- **离线信封机制现状**：组织成员的离线投递**未实现为显式持久队列**，而是「预录模型 + sync-state 记账」——对端上线后经 orgsync 反熵拉取（`reconcile_from_peer`）收敛。网关代收（org-data-sync §2「网关账号代收离线信封」）**仍是设计，尚未作为独立队列实现**；当前收敛靠复制组反熵 pull，非网关代收的 push 离线队列。

**判定**：**已具备懒拨号**（推送即拨号）。组织数据写入 → `sync_org_to_member` → connect_peer 拨号 → 失败入 sync-state（下轮 pull 反熵兜底）。这符合 §4.4 的「检查到无连接 → 拨一次 → 失败入离线队列」。

**注意**：orgsync 已进化为 orgsync-hello/need/data 反熵（O2a，`orgsync_capable_member_peers` 能力探测），org-share 旧快照链路对 capable 端已停用（push.rs:41-52）。懒拨号接入点应同时在「反熵 hello 发送」与「org-share 推送」两处，且 `maybe_send_orgsync_hello` 目前挂在 keepalive tick（tick.rs:167），改懒拨号后需迁到「组织数据写入」事件触发。

### 2.3 自设备同步路径——**需补「无连接则拨一次」**

**现状行为（引用代码）**：
- `maintain_self_device_link`（`code/core/src/kernel/org_sync/tick.rs:181`）挂在 `maintain_org_tick` 内**每 tick 周期调用**：断连 → `Action::Dial` → `connect_peer_with_timeout`（tick.rs:285-295）；断→连跳变 → `Action::Resync` → `send_self_snapshots`；稳态 → `maybe_send_steady_hello`（digest 变化触发 pdsync-hello）。
- pdsync 触发链：个人域写入 → `local_personal_write_digest` 递增 → `maybe_send_steady_hello` 检测 → `send_pdsync_hello`（tick.rs:321）用 `dm_direct` 直发。**但 `send_pdsync_hello` 假定已连接**（`target.addresses = Vec::new()`，注释「已连接：dm_direct 短路直发」，tick.rs:343）——未连接时 `dm_direct` 走 `begin_dm_attempt` 无地址直接 `finish_exhausted` 失败。

**判定**：**需补「无连接则拨一次」**。当前自设备同步的写入触发点（`maybe_send_steady_hello`）**只能发 hello 给已连接设备**，未连接设备无地址、无拨号，靠 keepalive tick 周期补拨（`Action::Dial`）维持连接。

**改造点**：
- 写入触发点接入懒拨号：在个人域写入路径（`put_personal` 家族，或 `maybe_send_steady_hello` 之前）检查自设备连接状态；未连接时先解析自设备 peer（`self_device_peers`，addressing.rs:103）→ 拨一次 → 再发 hello。
- 拨号成功后复用现有 `send_pdsync_hello` / `send_self_snapshots`（Resync 路径已具备断→连重发快照能力）。
- 删除 keepalive tick 里的 `Action::Dial` 周期补拨（M4），改为写入时懒触发。

### 2.4 补充核对（social-feed S3 依赖）

#### 2.4.1 `on_peer_connected` 接线点——**通畅，可挂 flush 钩子**

- `swarm_events.rs` `ConnectionEstablished` 分支：`self.emit(P2pEvent::PeerConnected { peer_id })` + `self.host.on_peer_connected(&peer_id.to_base58())`（swarm_events.rs:174-177）。
- kernel 层 `P2pHost::on_peer_connected`（`code/core/src/kernel/host/mod.rs:415`）**已实现且路径通畅**：按 peer_id 扫描 `ct:friend:` 记录 → 命中则发 profile-sync。这正是 S3 需要的「PeerConnected → 反查 rootId → flush dm:pending 队列」的**现成挂点**——在 host 的 `on_peer_connected` 内追加一个「flush 该 peer/rootId 的 dm:pending」分支即可。
- 事件泵侧：`P2pEvent::PeerConnected` 已 emit 到内核事件流，也可选事件驱动（但 host 同步回调更直接，与现有 profile-sync 同模式）。

#### 2.4.2 `resolve_conv_peer` 多设备升级（S4 依赖）——**单 peer → 逐 peer，改造面小**

- `resolve_conv_peer`（`code/core/src/kernel/dm_delivery/addressing.rs:155`）当前返回**单个 `PeerNodeInfo`**（会话 peer → 朋友 peer → 组织成员首端点择优）。
- 组织空间已端点化（push.rs 遍历 `member.node_info` 端点集）；个人空间仍单 peer（FriendRecord 每 rootId 一条、`peer` 单值，注释「当前至多一台，按列表返回以为多设备留口」）。
- 调用方仅 `dm_delivery.rs:67/84` 两处（`prepare_chat_delivery` / `notify_peer`），**改造面小**。
- **逐地址 vs 逐 peer**：当前 `begin_dm_attempt` / `build_dial_targets` 是**单 peer 逐地址**尝试（同一 peerId 的多地址串行）。升级为多设备后，**多 peer 并发拨号是较大改造**——需在 `resolve_conv_peer` 返回多 peer 列表后，把「每 peer 的逐地址尝试」编排成「多 peer 并行拨号、任一成功即停」。建议：**S4 第一步只做「逐 peer 串行尝试」**（遍历 peers，逐个走现有 `begin_dm_attempt`，全部失败才放弃），保持改造面小；「多 peer 并发 + 够用即停」留给 connection-policy M3/M4 一并做（与组织「够用即停」逻辑同构，可复用）。风险点：多 peer 串行会放大失败延迟（每个 peer 多地址 × 超时），需控制单 peer 拨号预算。

#### 2.4.3 `dm_kind_is_rate_limit_exempt` 豁免表——**确认遗漏 pdsync-attachment-req/resp**

- 豁免表（`code/core/src/p2p/direct/dm.rs:61`）豁免的 pdsync kind 只有 `pdsync-hello`/`pdsync-need`/`pdsync-data`。
- kernel 常量 `KIND_PDSYNC_ATTACHMENT_REQ = "pdsync-attachment-req"`、`KIND_PDSYNC_ATTACHMENT_RESP = "pdsync-attachment-resp"`（`code/core/src/kernel/dm_envelope.rs:68-71`）**确实不在豁免表**。
- 影响：P6 blob 按需拉取的 `req→resp` 是背靠背往返（同一 1s 限流桶内），resp 可能被 `rate-limited` 误标 failed（`dm.rs:143` 限流判定在验签前，按 kind 全局判定）。与 pdsync-data 同属「反熵多信封往返」，应同列豁免。
- 协议守护已在规格层面确认遗漏（任务描述），此处为代码级复核——**确认遗漏**。改造点：在 `dm_kind_is_rate_limit_exempt` 的 `Some(...)` 匹配补 `"pdsync-attachment-req" | "pdsync-attachment-resp"`（p2p 层字面量，kernel 常量同步已有）。

---

## 3. 结论与对 M2–M5 / S3 的建议

### 3.1 核心结论

| 路径 | 懒拨号能力 | 判定 |
|---|---|---|
| DM 投递 | `begin_dm_attempt` 无连接即逐地址拨号；失败标 failed 可重发 | **已具备** |
| orgsync 推送 | `sync_org_to_member` 推送前 connect_peer 拨号；失败入 sync-state | **已具备** |
| 自设备同步 | 写入触发只能发已连接设备；无连接靠 keepalive 周期补拨 | **需补「无连接则拨一次」** |
| on_peer_connected | host 已实现，可挂 dm:pending flush 钩子 | **通畅** |
| resolve_conv_peer | 单 peer 返回，升级为多设备改造面小 | **需小改（S4）** |
| 限流豁免 | pdsync-attachment-req/resp 遗漏 | **确认遗漏** |

**直接推论**：M1 核对确认 **DM 与 orgsync 两条发送路径已具备懒拨号**，connection-policy §6「若发送路径已具备懒拨号：删后台周期拨号即可」的前提**成立**。方案主体工作量集中在「删周期拨号」（M3/M4/M5）而非「补发送路径拨号」。

### 3.2 建议实施顺序

1. **M2 先行（登录一次性拨号）**：DM/orgsync 发送路径已验证会拨号，但地址来源是静态快照（FriendRecord.peer / 组织 member.nodeInfo）。M2 把登录拨号地址改为「DHT 刷新」是提高懒拨号命中率的前置。**M2 落地点**：`resolve_conv_peer`（DM）与 `sync_org_to_member`（orgsync）的目标地址装配点，改走 DHT 节点存在记录（§3.2）。
2. **M3 / M4 删周期**：删 `maintain_org_tick` 的组织候选周期拨号（M3）、自设备周期补拨 + 断线自动竞速（M4）。**M4 前提**：自设备懒拨号触发点（§2.3 改造点）必须先落地，否则删周期后自设备同步失联。**建议 M4 内「补触发点」与「删周期」同批**，避免中间态。
3. **M5 删覆盖网补拨**：依赖低，可穿插。
4. **social-feed S3 依赖 M1 结论**：S3 的「检查连接 → 无则拨一次」能力，DM 路径已具备（`begin_dm_attempt`）；S3 需自建的仅是 `dm:pending:` 队列 + `on_peer_connected` flush 钩子（挂点已确认通畅，§2.4.1）。**S3 可独立于 connection-policy M2–M5 先行**，只依赖 M1 结论。

### 3.3 风险与决策点

1. **「失败即标 failed」vs「入离线队列」语义分歧**（§2.1 ⚠️）：现状 DM 聊天失败标 failed 待用户重发，connection-policy §5.2/§9 与 social-feed S3 则主张自动离线队列。**需在实施前裁决**：是否把现有 chat 失败路径统一接入 S3 的 `dm:pending:` 自动补投（会改变现有「重发」UX 与 `message_resend` 语义），还是保留两种机制并存。建议：connection-policy 与 social-feed 负责人对齐此分歧，避免 M4 与 S3 重复实现。
2. **orgsync 双链路**：org-share 旧链路（connect_peer 拨号）与 orgsync 反熵（hello/need/data）并存。懒拨号接入点要覆盖反熵 hello 触发（目前挂 keepalive tick，tick.rs:167），改事件驱动需「组织数据写入 → 立即 hello」的信号（现有 `self_hello_now` 的 orgsync 版）。
3. **多 peer 并发**：S4 若上「多 peer 并发拨号」，与 M3/M4「够用即停」逻辑同构，建议合并到同一批实现，避免两处各写一套并发编排。首版可只做串行。
4. **网络恢复事件补拨**（§11.1 已决）：M2 登录一次性失败后，本机断网→恢复需补拨一次（`redial_priority_peers` 现有实现可复用）。此点在删覆盖网周期补拨时**不可一并删**，属保留项。

---

## 4. M3 实施记录（组织空间：网关优先 + 够用即停 + 冷却期）

> 2026-08 完成。改动文件：
> - `code/core/src/kernel/org_sync/dial.rs`（新增）——网关拨号计划纯逻辑 + 常量；
> - `code/core/src/kernel/org_sync/mod.rs`——`mod dial;` + `OrgSyncContext.org_dial_success_at`（冷却状态）；
> - `code/core/src/kernel/mod.rs` / `p2p_ops.rs`——冷却状态字段注册与初始化；
> - `code/core/src/kernel/org_sync/tick.rs`——`maintain_org_tick` 网关优先拨号 + 冷却过滤；
> - `code/core/src/kernel/org_sync/orgsync_hello.rs`——orgsync-hello 发送前对网关目标懒拨号。

### 4.1 网关优先 + 够用即停（§4.2）

`maintain_org_tick` 的组织候选拨号从「每 tick 无条件拨 ≤3 个」（`plan_organization_dials`）
改为**网关优先 + 够用即停**：

- `dial::plan_gateway_dials`：逐 orgId 分桶，取该 org 活跃网关 rootId
  （`roles::gateway_active_set`，含显式指定 `record.gateways` 与缺省活跃集推导）
  → 映射到成员端点候选 → 统计已连接网关数；某 org 已连接网关 ≥
  [`GATEWAY_ENOUGH_CONN_THRESHOLD`]（=2）即跳过其余网关拨号（不再骚扰冗余网关）；
- 网关占本轮预算（`DIAL_BUDGET_PER_TICK`）优先权。M3 期「剩余预算留给覆盖网成员周期
  轮询」的兜底段在 **M5 已随覆盖网周期拨号一并删除**（见 §7），`plan_organization_dials`
  删除——网关拨号成为 `maintain_org_tick` 内唯一的主动拨号段。

**网关身份区分**：复用 `record.gateways`（显式）+ `roles::gateway_active_set`（缺省推导），
未新增 `member.gateway` 字段（成员结构无此标志，身份由组织记录角色声明推导）。

### 4.2 成功拨号冷却（§7.3）

`OrgSyncContext.org_dial_success_at: HashMap<peerId → 拨通时间>`。拨通即写入冷却时间戳，
窗口（[`ORG_DIAL_SUCCESS_COOLDOWN_MS`]=60s，与 fast-redial 上限对齐）内跳过重复拨号，
减少带宽浪费。冷却集每 tick 顺带清理过期条目（防 map 无限增长）。

### 4.3 orgsync-hello 懒拨号接入（M1 核对建议 §2.2 双链路）

`maybe_send_orgsync_hello` 增加网关懒拨号：遍历成员端点时，若目标是**本 org 活跃网关**
且未连接 → `connect_peer` 拨一次 → 再发送 hello（dm_direct 短路/重拨兜底）。普通成员
未连接仍跳过（反熵拉取/下次 tick 兜底）。覆盖 orgsync 反熵 hello 触发侧的懒拨号接入点。

## 5. M4 实施记录（个人空间：懒拨号 + 删断线自动竞速）

> 2026-08 完成。改动文件：
> - `code/core/src/kernel/org_sync/tick.rs`——`maintain_self_device_link` 删周期补拨
>   （`Action::Dial` → `Action::Idle`）；`self_hello_now` 加写入触发懒拨号 +
>   `resolve_self_device_peer` 辅助；
> - `code/core/src/p2p/node/swarm_events.rs`——`ConnectionClosed` 删自设备/好友 fast-redial
>   （`start_rediscovery` 调用）。

### 5.1 自设备懒拨号（§5.1/§5.2 + §2.3 改造点）

- **删除周期补拨**：`maintain_self_device_link` 的 `Action::Dial`（每 tick 对离线配对设备
  补拨）改为 `Action::Idle`——不再周期骚扰死设备。
- **写入触发懒拨号**：`self_hello_now`（由 `last_local_write_ms` 变更 watch 触发，覆盖
  任何个人域写入，含 pdsync）无已连接自设备时 → `resolve_self_device_peer`（FriendRecord.peer
  优先带地址 / DeviceRecord 兜底）→ `connect_peer` 拨一次 → 拨通后补发 pdsync-hello。
  失败即沉默，下次写入再拨（§9 裁决）。拨号是网络操作，不触碰 io_lock。
- 断→连跳变的 Resync（重发快照）仍由 tick 状态机维持（`self_device_link` 检测跳变）——
  懒拨号打通连接后自动触发。

### 5.2 断线不再自动重拨（§5.3）

`swarm_events.rs` `ConnectionClosed` 分支删除 `is_priority_peer` 触发的
`start_rediscovery`（并行竞速）——断线后只标记离线，等下次发送时懒拨号或对端拨过来。

**保留**（§11.1 + §7.2）：本机网络恢复事件重拨（`event_loop.rs redial_priority_peers`，
含其内部对无缓存地址 peer 的 `start_rediscovery`）、mDNS 即连、好友申请/接受即时拨号、
profile-sync 尽力投递、连接质量拨号策略、网关地址收集。竞争收敛兜底：fast-redial「快速档」
语义保留在懒拨号内部（`build_dial_targets` 并发多地址尝试，未改动）。

## 6. 状态

- [x] **M1 只读核对发送路径懒拨号能力**（本文件 §2）——完成，未改代码。
- [x] **M2 登录一次性拨号**（§3.2「读清单 → DHT 刷新 → 拨一次」）——完成。
  - 接入点：`Kernel::bootstrap_login_dials`（`code/core/src/kernel/p2p_ops.rs`），在 `start_p2p` 完成设备广播后调用。
  - 读清单（自设备 DeviceRecord + 联系人 FriendRecord.peers，去重合并兜底地址）→ 逐 peerId 查 DHT `spark:node:{peerId}`（`node_presence_record_key` + `verify_announce_text` 验签）拿新鲜地址 → 未命中用清单旧地址兜底 → `connect_peer` 拨一次，失败即沉默。
  - 仅改登录/启动路径，**不删周期拨号**（删周期属 M3–M5）。
- [x] **M3 组织空间网关优先 + 够用即停**（§4）——完成。
- [x] **M4 个人空间懒拨号**（§5）——完成。
- [x] **M5 删覆盖网周期补拨 + 冷却期**（§7）——完成。
- [x] **M6 tick 内主动外联全删，彻底事件驱动**（§9）——完成（2026-08-12 架构师裁决：
  connection-policy.md 状态头追加「tick 内主动外联（组织网关拨号 + 失联恢复查询）全删」；
  收尾：管理员补副本 `replenish_replicas` 一并挪到组织写入事件点，tick 内自此零主动外联，
  见 §9.6）。

---

## 7. M5 实施记录（删覆盖网成员周期轮询拨号 + 冷却期处置）

> 2026-08 完成。改动文件：
> - `code/core/src/kernel/org_sync/tick.rs`——`maintain_org_tick` 删除覆盖网成员
>   周期轮询拨号段（`plan_organization_dials` 驱动）；`sorted`/`sort_candidates_by_priority`
>   前置排序段一并删除（仅服务覆盖网成员轮询）；`gateway_dialed` 中间变量删除。
> - `code/core/src/p2p/keepalive.rs`——删除 `plan_organization_dials` 纯逻辑函数
>   （覆盖网成员周期拨号判定，无生产调用方后清理）。
> - `code/core/tests/unit_p2p/keepalive.rs`——删除 `org_dial_plan_caps_at_max` 测试
>   （随 `plan_organization_dials` 删除）。
>
> ✅ **验证状态（2026-08-11 补跑）**：lib 编译恢复（全绿 409 passed）后补跑
> `cargo test --test kernel_orgsync_inbound --test kernel_network --test kernel_org`。
> 结果：`kernel_network` 3 passed、`kernel_org` 4 passed 全绿；
> `kernel_orgsync_inbound` 34 passed，deliver 链路偶发 flaky（每次跑失败的具体用例
> 不同，单跑 deliver:: 5/5 连续三次全绿）。失败均为 orgq-req/orgq-resp 时序竞态
> （8s 等待窗口 vs 连接建立/1s dm 限流），**非 M5 删覆盖网周期拨号引入的确定性回归**
> （M5 仅删 `maintain_org_tick` 周期轮询段，未触碰 orgq 投递/在线判定链路）。

### 7.1 删除覆盖网成员周期轮询拨号（§7.1 组织候选周期拨号）

`maintain_org_tick` 的 step 2（覆盖网成员周期轮询）整体删除：

- 删除 `remaining_budget` / `member_candidates`（含冷却过滤）/ `plan_organization_dials`
  调用 / `to_dial` 拨号循环 / `connected_members` 归并；
- 删除前置的 `sorted = sort_candidates_by_priority(...)`（仅为覆盖网成员拨号排序，
  删除后无消费方；`PeerActivityStore` 的 `sort_candidates_by_priority` 方法本身保留，
  仍供 peer_activity 模块测试）；
- 删除 `gateway_dialed` 中间变量（仅用于计算 `remaining_budget`）。

**覆盖网成员连接自此只由懒拨号（发送时 / 登录时 / 网络恢复时）+ 被动接受入站建立**，
不再有后台周期骚扰。

### 7.2 保留项（未动）

- **网关拨号段（M3）**：`plan_gateway_dials` + connect_peer 循环保留——它是
  `maintain_org_tick` 内唯一的主动拨号段；
- **orgsync-hello 前网关懒拨号（M3）**、**登录刷新（M2）**、**网络恢复补拨（§11.1）**
  均保留；
- **`collect_org_peer_candidates` + `candidates.is_empty()` 早退**保留：仅用于
  「无任何已知成员地址 → 重 recovery + 早退」判定（网络恢复补拨的 recovery 形态区分），
  不再作拨号候选池。

### 7.3 冷却期逻辑处置（§7.3）

M3 的 `ORG_DIAL_SUCCESS_COOLDOWN_MS`（=60s）**同时作用于网关拨号段与覆盖网成员轮询段**。
评估结论：

- **保留**：`ORG_DIAL_SUCCESS_COOLDOWN_MS` 常量 + `OrgSyncContext.org_dial_success_at`
  冷却状态 + `in_cooldown` 集——它们继续服务**网关拨号段**（`plan_gateway_dials` 过滤
  + step 1 拨通后写冷却时间戳，防重复骚扰网关）；
- **删除**：仅服务覆盖网成员轮询的消费段（step 2 中 `member_candidates` 的 `in_cooldown`
  filter）随 step 2 整段删除。

`run_keepalive_tick`（`p2p/node/tick.rs`）第 1 步的 **overlay 邻居池补拨**
（`overlay_dial_budget` / `OVERLAY_DIAL_TARGET` / `OVERLAY_TICK_DIAL_BUDGET`）——
§7.1 删除清单亦列此项，但**本 M5 任务边界仅覆盖 `maintain_org_tick` 的组织成员
周期拨号段**（任务描述明确限定），overlay 邻居池补拨属 p2p 事件循环层、另一改动面，
**本次未动**。**[已决，2026-08-11 架构师裁决：保留，不删]**（DHT 路由基础设施，见
§8.1），故 overlay 邻居池补拨维持现状，不在任何 M 的删除范围内。

### 7.4 风险确认（§9 风险 2：org 写入不依赖覆盖网连接）

M1 核对（本文件 §2.2）已确认 orgsync 推送路径 `sync_org_to_member` **推送前显式
`connect_peer` 拨号**，失败入 sync-state（下轮 org-pull 反熵兜底）；且 M3 网关链路
保留（org 写入经网关投递 / 反熵收敛）。故覆盖网长期 0 成员连接时，**org 写入仍经
网关链路 + 反熵 pull 收敛，不依赖覆盖网成员直连**。删除覆盖网成员周期轮询不会
阻断 org 数据写入路径。

## 8. 遗留与决策点

1. **`run_keepalive_tick` 第 1 步 overlay 邻居池补拨**（`p2p/node/tick.rs`，
   `overlay_dial_budget` / `OVERLAY_DIAL_TARGET` / `OVERLAY_TICK_DIAL_BUDGET`）：
   §7.1 删除清单亦列此项，但本 M5 任务边界仅覆盖 `maintain_org_tick` 的组织成员
   周期拨号段。overlay 邻居池补拨属 p2p 事件循环层、另一改动面，**本次未动**。
   **[已决，2026-08-11 架构师裁决：保留，不删]** ——overlay 邻居池补拨是 DHT 路由
   基础设施：DHT 查询（M2 登录刷新的 `spark:node:{peerId}` 地址发现）需覆盖网至少
   一连接才能发出；删除后覆盖网长期 0 连接，DHT 查询能力丧失，懒拨号的「刷新地址」
   环节断裂。connection-policy 的删除目标是业务对象（成员/设备）的周期重拨，不是
   DHT 路由层的邻居维护。故 §7.1 删除清单中该项已从删除改为保留（见 connection-policy
   §7.1 标注），M5 不改此段。
2. **`collect_org_peer_candidates` 文档注释过时**：mod.rs 中 DeviceRecord 候选注释
   「未连接时靠 keepalive tick 的补拨建立连接后再投递」已随 M5 过时（补拨已删）。
   函数本身仍用于 `candidates.is_empty()` 早退判定，未改动；注释待清理（任务边界外）。
3. **`sort_candidates_by_priority` 无生产调用方**：删除覆盖网成员轮询后，该方法仅剩
   peer_activity 模块自身测试引用，无生产消费方。按「保留 pub 方法」原则未删（可能被
   外部/后续使用），是否清理待确认。

---

## 9. M6 实施记录（tick 内主动外联全删，彻底事件驱动）

> 2026-08-12 架构师裁决：connection-policy.md 状态头追加「tick 内主动外联全删，彻底
> 事件驱动」。tick（`maintain_org_tick`）内保留的两个周期外联（M3 网关拨号、失联恢复
> 查询）全部删除；social-feed 的 60s 补投 tick 兜底一并删除。组织成员连接自此只由
> 懒拨号（发送时/登录时/网络恢复时）与被动接受入站建立，本地记录端点全不通即沉默。
>
> **M6 收尾（补副本也事件驱动）**：tick 内最后一处主动外联——管理员补副本
> （`replenish_replicas`，内部 `sync_org_to_member` 含 `connect_peer`）一并删除。
> 补副本挪到组织写入事件点（push.rs `push_org_to_known_members` 主推送完成后挂
> `ensure_replicas_after_write`，带每 org 5min 节流，见 §9.6）。tick 自此零主动外联，
> 仅剩只读可达性发布 + 已连接集上的反熵/hello。

### 9.1 删除项

| 项 | 位置 | 说明 |
|---|---|---|
| 网关周期拨号段 | `org_sync/tick.rs` `maintain_org_tick` step 1 | `plan_gateway_dials` + `connect_peer` 循环删除 |
| 成功拨号冷却集 | `tick.rs` `in_cooldown` 构建 + `OrgSyncContext.org_dial_success_at` | 周期拨号删除后无消费方，一并清理 |
| `dial::plan_gateway_dials` + `GATEWAY_ENOUGH_CONN_THRESHOLD` + `ORG_DIAL_SUCCESS_COOLDOWN_MS` | `org_sync/dial.rs` | 无其他调用方（orgsync_hello 未复用），删除；对应单测删除 |
| `DIAL_BUDGET_PER_TICK` | `org_sync/mod.rs` | 仅服务网关拨号段，删除 |
| 离线补投 60s tick 兜底 | `tick.rs` `flush_pending` + `flush_pending_personal_full` + `resolve_pending_peer` | social-feed §6.3 周期兜底删除；`flush_pending_for_recipient` / `is_terminal_rejection` / `write_back` 保留（`on_peer_connected` 钩子用） |
| 失联恢复 tick 触发 | `tick.rs` 两处 `maybe_run_org_recovery` 调用 | tick 不再触发恢复 |
| 管理员补副本 tick 调用（M6 收尾） | `tick.rs` `maintain_org_tick` step 3 `replenish_replicas(&root_id)` + 函数本体 | 补副本挪到组织写入事件点（见 §9.6），tick 自此零主动外联 |
| `RecoveryTrigger.on_tick` / `reset_cooldown` / `dead_tick_count` | `p2p/keepalive.rs` | 周期触发删除；`state()` / `note_query()` 保留（UI 展示用） |
| `RECOVERY_COOLDOWN_MS` / `RECOVERY_TRIGGER_CONSECUTIVE_TICKS` | `p2p/constants.rs` | 周期触发删除后无消费方 |

### 9.2 保留项

| 项 | 位置 | 说明 |
|---|---|---|
| `connected_gateway_candidates` | `org_sync/dial.rs` | 反熵拉取源 + 失联判空依据（M6 后 tick 不再拨号，已连接候选仍供拉取；无已连接候选时拉取循环天然空转，正是「没连接就不拉取」） |
| `member_endpoint_candidates` | `org_sync/dial.rs` | `connected_gateway_candidates` 的辅助 |
| 网关 DHT 提供 / 公开组织地址发布 | `tick.rs` `refresh_gateway_providing` / `refresh_org_address_publishing` | 发布自己的可达性记录，非拨号 |
| `recovery_trigger` / `RecoveryState`（UI 展示） | `org_overview.rs` | 恢复状态 UI 保留，`note_query` 记录最近一轮查询时间 |
| `refresh_org_endpoints_and_dial`（原 `maybe_run_org_recovery` 改造） | `org_sync/recovery.rs` | DHT 解析能力保留，挪为懒连接链「DHT 刷新」环节 |

### 9.3 懒拨号链完整性核对（只读 + 缺则补）

懒连接解析链：**本地记录端点 → DHT 刷新 → 组织成员端点 → 全不通就沉默**。各触发点核对：

| 触发点 | 现状 | 核对结论 |
|---|---|---|
| 登录一次性刷新（M2） | `bootstrap_login_dials` 已做节点存在记录 DHT 查询（`spark:node:{peerId}`） | ✅ 已覆盖（节点地址刷新） |
| 网络恢复 redial（§11.1） | `redial_priority_peers` 对优先类目缓存地址重拨 | ✅ 已覆盖（事件驱动，非周期） |
| orgsync-hello 网关懒拨号（M3） | ~~网关本地端点拨不通 → `refresh_org_endpoints_and_dial`~~ | ❌ **M8 已删**：hello 是 tick 驱动，挂载拨号等于伪装周期拨号；未连接网关一律跳过 |
| org 写入推送（`sync_org_to_member`） | `push_org_to_known_members` 全部成员推送失败 → **新增** `refresh_org_endpoints_and_dial` | ✅ 补齐（仅在 org 写入推送路径触发；M6 收尾后 tick 侧补副本已删，补副本走同一事件路径，见 §9.6） |

**验证**：`maintain_org_tick` 内不再有 `connect_peer` / DHT 恢复查询 / 补副本调用；全仓无
`plan_gateway_dials` / `flush_pending_personal_full` / `org_dial_success_at` /
`on_tick` / `replenish_replicas` 等遗留引用。lib 单测全绿，`kernel_org`/`unit_org`/
`kernel_orgsync_inbound`/`kernel_p2p` 等集成测试全绿。

### 9.4 测试更新

- `tests/unit_p2p/keepalive.rs`：删除 `recovery_trigger_cadence`（on_tick 已删），
  `recovery_state_snapshot` 改用 `note_query` 语义。
- `org_sync/dial.rs`：删除 `plan_gateway_dials` 相关单测（够用即停/冷却/预算），保留
  `connected_gateway_candidates` 单测。
- `org_sync/tick.rs` 单测（steady hello / digest）未受影响，保留。

### 9.5 在途改动处置（与拨号失败退避的关系）

- 网关失败退避 / flush per-recipient 退避：均在本次删除范围内，随删除一并清理。
- **自指地址过滤（本机地址剔除 + 共享解析函数）保留**——独立缺陷修复，不在删除范围。

### 9.6 M6 收尾：补副本也事件驱动（懒拨号彻底化）

> 2026-08-12 追加：`maintain_org_tick` 内最后残留的周期主动外联——管理员补副本
> （`replenish_replicas`，内部逐成员 `sync_org_to_member` 含 `connect_peer`）删除，
> tick 自此只做只读可达性发布 + 已连接集上的反熵/hello，零主动外联。

**事件接入点**：组织写入推送路径 `push_org_to_known_members`（`org_sync/push.rs`）主
推送完成后，由管理员触发一次副本充足性检查 `ensure_replicas_after_write`。不足 K 才向
未同步成员推快照（复用现有 `replenish_replicas` 逻辑本体，逐成员 `sync_org_to_member`
内部本来就是发送时懒拨号，语义不变）。该路径覆盖所有 org 写入入口（`org_ops.rs` 的
addMember/claim/update 等 + `host/mod.rs` 入站 org-share apply，均经 worker 队列
`PushOrg`）。

**节流取舍**：选「每 org 最小检查间隔 5min」的轻量节流（状态存 `OrgSyncContext`
`replica_check: HashMap<orgId, lastCheckMs>`），而非仅靠「副本已足」短路。理由：副本
不足且目标离线时，推送失败不写 sync-state → 仍持续判定不足，若连续多次写入每次都
全量扫描+推送会成风暴；5min 间隔把这类重复检查压掉。「副本已足」时 sync-state 记账
让检查近乎零成本短路（读本地记录 + sync-state，无网络）。

**纯决策拆分**：`ensure_replicas_after_write` 的网络推送前，先经 `org_sync/replica.rs`
`plan_replica_push_targets`（无网络纯函数）算出应补推目标；副本已足 / 非管理员 / 无未
同步可寻址成员时返回空（零外联短路）。配 `replica_check_due` 节流判定。

**可选第二事件点（未做）**：组织成员 PeerConnected（`on_peer_connected` 钩子侧）成员
上线是补副本的天然时机，但该钩子当前仅处理自设备/朋友 profile-sync，无 org 分支；
接入需按 peerId 反查所属组织（一个 peer 可能属多个 org）并逐 org 发 `PushOrg`，成本
高且与写入事件点功能重叠。取舍：不做，保持单一事件入口（写入触发），文档留记。

**测试**：`org_sync/replica.rs` 单测覆盖——副本不足 → 推送目标正确；副本充足 → 零外联
（空返回）；非管理员不推；目标上限 2；无可寻址成员不推；节流窗口（间隔内跳过/越界
允许/未检查允许）。tick 路径 `maintain_org_tick` 已无 `replenish_replicas` 调用（grep
全仓 `replenish_replicas` = 0）。

### 9.7 M7：覆盖网邻居池补拨——0 连接才自举 + 新鲜度过滤 + 失败退避

> **裁决（2026-08-12）**：M6 删 tick 内全部业务外联后，剩余唯一周期拨号是
> `run_keepalive_tick` step 1 的覆盖网邻居池补拨（连接数 < 4 时每 tick 拨 ≤2 个）。
> 其合法目的只有 DHT 自举（0 连接时查询发不出去，必须先拨通任意 Spark 节点），但
> 现状两缺陷：每 60s 无条件补拨（有 1 个连接 DHT 已能工作，无需凑 4 个）；
> `sample_dial_candidates` 无新鲜度过滤无失败冷却，死快照（IPv6 前缀变更 / DHCP 复用
> 后的尸体地址）被每轮捞出重拨，`OutgoingConnectionError` 刷屏。裁决改为三处改动：
> **只在 0 连接时补拨（孤岛自举）+ 只拨近期见过的候选 + 失败指数退避**。

**三处改动**：

1. **触发条件改孤岛自举**（`p2p/node/tick.rs` + `p2p/keepalive.rs`）：补拨分支以
   `connected.is_empty()` 为前提，有 ≥1 连接直接静默。`overlay_dial_budget` 语义随之为
   `connected_count == 0` 才非零（不再有 target 4 概念），常量 `OVERLAY_DIAL_TARGET`
   删除；`OVERLAY_TICK_DIAL_BUDGET`（每轮 ≤2）保留。注释写明：唯一目的是 DHT 自举。
2. **新鲜度过滤**（`p2p/overlay_store.rs` `sample_dial_candidates`）：新增
   `OVERLAY_DIAL_CANDIDATE_MAX_AGE_MS = 24h` 窗口，过滤 `last_seen_at` 超窗候选；
   调用方（tick）同步传 `now_ms`。同时复用共享地址解析过滤函数 `filter_dial_candidate`
   （`peer_targets.rs`，`build_dial_targets` / `merge_neighbor_addresses` / `dm.rs` 三处
   收敛的那处）清洗候选地址，剔通配/无效地址——本机通配监听 0.0.0.0 因此不会当候选。
   **取值理由**：IPv6 前缀 / DHCP 快照半衰期短，越新越好；但窗口过严会让刚启动的孤岛
   无新鲜邻居可拨、DHT 永远自举不了。24h 在「尽量新」与「孤岛至少能捞到可拨地址」间
   取平衡。
3. **失败指数退避**（`p2p/keepalive.rs` `OverlayDialBackoff` + `EventLoop` 内存态
   `overlay_dial_backoff`，不持久化）：按 peerId 键控，档位 1min → 5min → 15min → 1h
   封顶；失败（`OutgoingConnectionError` 中 `pending_overlay_dials` 的 peer）递增，
   成功（`ConnectionEstablished` 同落点）重置。退避中候选在 sample 后被过滤，本轮预算
   让给退避期外的候选；全部候选退避中 → 本轮静默跳过（零拨号）。

**测试**：`unit_p2p/keepalive.rs` 覆盖退避递增/上限/成功重置/预算 0 连接才拨；
`unit_p2p/overlay_store.rs` 覆盖新鲜度窗口过滤与不可拨地址剔除；`p2p/node/tests.rs`
覆盖孤岛补拨、全候选退避零拨号、失败挂点清 pending+记退避、成功挂点重置。

---

## 10. M8 实施记录（覆盖网自举彻底事件驱动 + 排序制去重，退拨号退避）

> **裁决（2026-08-12）**：M7 的「0 连接才补拨 + 失败退避」在单节点死网络实测中仍
> 每 60s 开火（孤岛门控恒真 + 退避只压同一 peer，池内死候选轮着捞）。用户裁决：
> **拨一次不通就沉默，直到真实事件（用户发消息 / 网络重连 / 对端拨过来）**——不做
> 任何形式的周期重试，退避也不要（到点自动重试本质仍是周期）。去重不靠失败记忆：
> **没有周期触发就不需要记忆**；候选状态记回 peer 记录本身（排序制），活的在前
> 死的沉底，该 peer 有新信息刷新 lastSeenAt 后自然浮回队首。
>
> 同裁决一并删除 orgsync-hello 的网关懒拨号（M3 引入）：hello 是 tick 驱动的，
> 挂在上面的「发送前懒拨号」等于换马甲的周期拨号——死网关每 60s 被 connect_peer
> 级联拨全部地址变体 + DHT 刷新，是 OutgoingConnectionError 刷屏主力。

**改动**：

1. **tick 删自举段**（`p2p/node/tick.rs`）：`run_keepalive_tick` step 1 覆盖网补拨
   整段删除，tick 内自此**零拨号**（只剩 peer-exchange / announce / DHT 记录重发等
   已连接集上的动作与可达性发布）。`KeepaliveStats.overlay_dialed` 字段保留（恒 0，
   避免 DTO 线形变更）。
2. **事件驱动自举**（`p2p/node/event_loop.rs` `bootstrap_overlay_dial`）：仅 0 连接时
   从邻居池按排序拨一轮 ≤`OVERLAY_TICK_DIAL_BUDGET` 个，失败沉默。触发点：**节点启动**
   （`run()` 开头）+ **网络变更确认**（tick step 6 debounce 确认地址变化分支，与
   `redial_priority_peers` 并列）。候选新鲜度过滤（24h）与地址清洗沿用 M7。
3. **排序制去重**（`p2p/overlay_store.rs` `sort_for_sample`）：verified 优先 →
   `last_dial_result != failure` 优先（失败沉底）→ lastSeenAt 降序。拨号结果记账
   （`mark_dial_result`）保留，纯粹作为排序输入。M7 的 `OverlayDialBackoff` /
   `overlay_dial_backoff` / `overlay_dial_budget` / `OVERLAY_DIAL_BACKOFF_MS`
   **全部删除**——失败记忆类状态不必要：无周期触发即无重复。
4. **orgsync-hello 删网关懒拨号**（`kernel/org_sync/orgsync_hello.rs`）：未连接成员
   （含网关）一律跳过，不再 `connect_peer` + `refresh_org_endpoints_and_dial`。网关
   连接只由真实事件建立：登录一次性（M2）/ 网络变更 / org 写入推送懒拨号（push.rs
   的 `refresh_org_endpoints_and_dial` 保留，那是写入事件路径）。

**测试更新**：`p2p/node/tests.rs` 两个 M7 测试改写——`overlay_bootstrap_event_driven_not_tick`
（tick 零拨号 + 事件点自举）、`overlay_bootstrap_result_marks_dial_result`（失败记
failure 沉底 / 成功记 success 队首）；`unit_p2p/keepalive.rs` 删退避/预算用例。

## 11. M9 实施记录（地址生命周期闭环 + 全量并发拨号 + 网络变化重连）

> **背景（2026 真机排障）**：地址存储全是只增不删的并集，死地址累积（实测单 peer
> 12 地址 × 2 形态 ≈ 24 目标）；`connect_peer`/`dm_direct` 串行级联拨全部目标，单次
> 调用拖几分钟、刷几百条 OutgoingConnectionError；「本机 IP 变化 → 重宣告+重连」链路
> 代码齐全但 `p2p_network_changed` 命令零调用方，防抖从未触发。
>
> **裁决**：不搞失败惩罚（失败不计分不压序，靠自然淘汰）；确定性错误硬删；取消
> 「连 2 败即停」类早停（全量都试）。

**改动**：

1. **地址记分卡（`overlay_store.rs` `AddrScore`）**：每地址 `{ successCount, lastSuccessAt,
   validCount, lastValidAt }`。success = dialer 方向 `ConnectionEstablished` 的 remote addr
   真实连上；valid = 签名 node-announce / 签名 DHT 节点记录 / peer-exchange 采样中出现。
   排序：`lastSuccessAt` 降序 → `successCount` 降序 → `lastValidAt` 降序；零分/同级按
   静态优先级。上限维持 `MAX_ADDRESSES_PER_PEER`=20，超限按排序淘汰垫底。确定性错误
   （`WrongPeerId` 尤其 obtained=本机、或命中本机监听地址）硬删该地址。**自过滤**：写入
   时排除本机 peerId 与本机监听地址（多实例同机开发污染源）。
2. **线形兼容（红线）**：`addresses: Vec<String>` 保持原样不动（FriendRecord 走 pdsync，
   协议守护）。新增可选附加字段 `addrMeta: HashMap<String, AddrScore>`（serde default +
   skip_serializing_if empty），旧数据缺省零分自然迁入；`PeerRef` 同构。pdsync 对端为旧
   版本时转发/覆盖会丢 addrMeta——接受降级零分重建。
3. **拨号目标构造（`peer_targets.rs` `build_dial_targets`）**：按 (ip, port, transport) 去重
   （raw 与 `/p2p/<id>` 变体互认）；记分卡证据优先 + 静态优先级（IPv6 公网 tcp → IPv6
   公网 ws → IPv4 tcp → IPv4 ws → loopback/link-local 垫底）；**不截断**全量参与。
4. **串行级联 → 分批并发**：`begin_connect`（PendingConnect）与 `OrgAttempt`（org-share/
   org-pull/dm 共用）改为**分批并发**，每批 [`DIAL_BATCH_SIZE`]=4 个同时拨（按 §2 顺序填
   批），批内任一连通即收手（取消本批其余），全批失败再开下一批；**取消「连 2 败即停」
   早停**。失败归属沿用 ConnectionId 精确匹配（同批多 conn_id 各自移除，批空才开下批）。
5. **网络变化重连（A+B）**：
   - **B（兜底，必做）**：`run_keepalive_tick` 内 `detect_local_network_change` 纯本地对比
     `listen_addr_strings()` 与上轮快照，变化即武装既有 `pending_network_change` 防抖
     （等价收到 `Command::NetworkChanged`），零网络开销、不依赖壳层。
   - **A（秒级感知）**：前端监听 `window` `online`/`offline` → 调 `p2p-network-changed`
     （App.vue 挂载监听；command-map 已有映射）。
6. **清理排障插桩**：删 `api.rs` 的 `[p2p-trace]` backtrace（connect_peer/dm_direct 两处）
   与 6 处 `[p2p-dial]` 来源标记（event_loop ×3、org_direct ×1、rediscovery ×2）。

**测试**：记分卡排序（成功>有效>零分；同级静态优先级 IPv6>IPv4、tcp>ws）、淘汰垫底、
WrongPeerId 硬删、自过滤、地址去重、分批并发（批内竞速/全批失败开下批/连通即收手）、
tick 本地地址对比武装防抖。全量 `cargo test` + src-tauri + 前端 vitest 全绿。

## 12. M10 实施记录（删优先类目 rediscovery 退避状态机）

> **裁决（2026-08）**：M6/M8 删 tick 内全部周期拨号后，p2p 层残留最后一处「tick 到点自动重试」——
> 优先类目 rediscovery 的退避状态机（`RediscoveryState::Backoff/Offline`、`poll_rediscovery_retries`、
> `rediscovery_backoff_ms`、`REDISCOVERY_MAX_FAILURES`、`REDISCOVERY_BACKOFF_MAX_MS`）。它本质是
> 周期重试，与 M8 删除 `OverlayDialBackoff` 同裁决。删除后 `RediscoveryState` 收敛为 Idle/Racing
> 两态，tick 内零主动拨号彻底闭环。评估见 [退避删除评估](rediscovery-backoff-removal-assessment)。

**改动**：

1. **删 tick 调用**（`p2p/node/tick.rs`）：`run_keepalive_tick` step 8 `poll_rediscovery_retries()` 删除。
2. **删退避状态机**（`p2p/node/rediscovery.rs`）：删 `Backoff`/`Offline` 变体、`poll_rediscovery_retries`、
   `rediscovery_backoff_ms`；`fail_rediscovery_attempt` 改写为 **`abort_rediscovery_attempt`**（失败即回
   Idle 静默 + 清理 `pending_rediscovery_confirm` 暂存）；`rediscovery_failures` 连续失败计数字段随退避
   一并删除（event_loop.rs / mod.rs / tests.rs 同步清理）。
3. **守卫收敛**（`rediscovery.rs` `start_rediscovery` + `event_loop.rs` `redial_priority_peers`）：
   仅保留 Racing 去重守卫（拒绝 Racing 时重复触发），删 Offline/Backoff 分支。
4. **删常量**（`p2p/constants.rs`）：`REDISCOVERY_MAX_FAILURES` / `REDISCOVERY_BACKOFF_MAX_MS`。
5. **测试**：删 `rediscovery_backoff_schedule` / `rediscovery_backoff_can_retry_after_deadline` /
   `rediscovery_exhaustion_reaches_offline`；改写 `rediscovery_dial_failure_attribution`；新增
   `rediscovery_failure_aborts_to_idle`（失败回 Idle 不卡 Racing）。

**验证**：`run_keepalive_tick` 内零拨号路径（`bootstrap_overlay_dial`/`redial_priority_peers` 均事件驱动），
rediscovery 只由事件（发送懒触发 / 网络恢复 / 对端拨入）驱动，失败即沉默到下个真实事件。
全量 `cargo test` 全绿。

**保留**：`Racing` 状态 + `start_rediscovery` 并行竞速本体（缓存拨号 ∥ DHT 查询，事件驱动核心）、
`on_rediscovery_dht_hit/miss/dial_failed` 事件接线、`redial_priority_peers`（网络恢复补拨）。


## M11 追加（2026-09-01）：M9 快照假抖动根治

真机实测定性：懒连接改造后残余的「拨号突发」非 tick 周期驱动，而是 M9
本地地址快照**假变化**——Windows 上 IPv6 临时隐私地址轮换 + VPN/虚拟网卡
把环回地址带进快照，每数分钟抖动一次 → 武装 NetworkChangeFired →
redial_priority_peers + 孤岛自举突发重拨（实测 75→96→118 conn_id 阶梯）。
证据：`[NETCHG] snapshot changed` 打点（event_loop.rs，保留为诊断日志）。

修复：`network_snapshot()` 可达性归一——环回地址剔除（与远端可达性无关）、
IPv6 仅保留 /64 前缀（同前缀临时地址轮换不算网络变化）。修复后实测：
启动一次性拨号后，任意 2 分钟窗口零新增拨号错误。

注：本项与 M1–M10 同属「彻底懒连接」的落地收尾，未改设计语义。
