# M1/M2 实施方案：新设备通知与设备撤销（授权集 + 断连）

> 状态：设计定稿（2026-08-11，决策点已拍板），实施中（kernel-dev / ui-dev 并行）。
> 契约：[device-revocation-and-recovery-contracts](device-revocation-and-recovery-contracts) §2.1（新设备通知）、§2.2（设备撤销：授权集 + 断连）。不含 §2.3 密钥轮换。
> 关联：[personal-data-sync](../sync/personal-data-sync)（pdsync 自设备管道）、[peer-rediscovery](../p2p/peer-rediscovery)（优先类目/重拨）、[device-trust-and-biometric](device-trust-and-biometric)、[android-notifications](../p2p/android-notifications)（系统通知薄壳）、[coding-standards](../../review/coding-standards)（分层与收敛点）。

## 1. 问题定义与范围

**要解决**：
- M1：同身份新设备配对成功后，全部既有设备得到「新设备加入」的本地通知 + 设备管理页红点。通知是 best-effort（离线收不到不补投）。
- M2：用户在设备管理页撤销一台设备：从设备授权集移除、广播带 revoked 标记的设备快照、连接层黑名单立即断连并拒收其后续连接/DM、安全日志留痕。不含密钥轮换。

**不解决（如实标注）**：
- 持根私钥者换新 peerId 重新配对——M2 黑名单按 peerId 键控，挡不住「同一被偷身份生成新密钥对再走自动接受」。这是契约 §2.3（M3 轮换）的存在理由，M2 不假装能挡住。
- 被撤销设备上已保存数据的本地可读性（物理安全边界，§2.2 已声明）。
- 系统级（OS 通知栏）通知依赖 [android-notifications](../p2p/android-notifications) 的薄壳（设计草案未实施）；M1 本期交付应用内通知 + 红点，系统通知列为增强（见 §3.4）。
- 解除撤销（un-revoke）：M2 无此路径，见 §5 边界。

## 2. 现状（已验证的代码锚点）

- **配对自动接受**：`code/core/src/kernel/host/dm_handler.rs` `KernelDmHandler::handle_dm` → `friend-request` 且 `from == my_root_id` 分支调用 `inbound_dm/friend.rs::handle_self_friend_request`（自动接受 + contact-sync 回推）→ `replies.rs::spawn_auto_accept` 回发 `friend-accept`。**新设备侧**在 `handle_friend_accept` 的 `from == my_root_id` 分支（friend.rs:73-105）收到确认——该分支已调用 `spawn_device_sync_reply`（回推本机设备记录）。**M1 的通知发送点就挂在这里**。
- **设备清单模型**：`code/core/src/device/mod.rs` `DeviceRecord`（`device:` 键，pdsync personal 域传播）+ `DeviceService`（`upsert_self`/`apply_remote`/`get`/`list`，LWW 按 `updated_at`）。清单当前**无撤销语义**。
- **自设备寻址**：`kernel/dm_delivery/mod.rs::self_device_peers`（self FriendRecord peer）+ `dm_delivery/addressing.rs::self_device_peer_infos`（DeviceService 清单 fallback）。两处都要学「排除 revoked」。
- **快照广播**：`kernel/dm_delivery/device_sync.rs::broadcast_device_sync`（`pub(crate)`，`KIND_DEVICE_SYNC` 信封 → `spawn_deliveries`）；入站应用 `inbound_dm/sync.rs::handle_device_sync`（LWW apply + DeviceUpdated 事件 + 自愈 heal）。
- **连接层**：`p2p/node/swarm_events.rs::handle_swarm_event`（`ConnectionEstablished` ~L253）、`p2p/node/dm.rs::handle_dm_inbound`（~L166，spawn_blocking 进宿主前）与 `begin_dm_attempt`（~L39，出站起点）、`p2p/node/challenge.rs::handle_challenge_inbound`。事件循环持有 `storage`，宿主回调经 `p2p/host.rs::P2pHost`（`is_priority_peer` 为同型先例）。
- **门面/壳层**：`kernel/device_ops.rs::devices_view`（仅有查询）；壳层 `app/src-tauri/src/commands/device.rs` 仅 `devices_list`；命令注册 `lib.rs:305`；前端收敛 `api/command-map.ts`（`'devices-list'`）+ `api/index.ts` `devices` 域 + `api/types.ts`（`P2pEventPayload` 为 `{kind, data}` 联合，`DeviceDto` 派生自 `ElectronAPI['devices']['list']`）。**capabilities/default.json 不逐命令列 ACL（自定义 command 默认放行），新命令无需改 ACL**。
- **事件桥**：`lib.rs::spawn_p2p_event_forwarder`（`serde_json::to_value(P2pEvent)` → `p2p-event`）→ 前端 `listenP2pEvents`；App.vue:507 已有消费实例。
- **前端设备页**：`app/src/components/mine/DevicesModule.vue`（列表 + DeviceUpdated 监听已有）；入口 `pages/MinePage.vue:229`（menu-items 循环）、`pages/SettingsPage.vue:113`。应用内反馈统一 `ElMessage`/`ElMessageBox`（项目无 ElNotification/tauri-notification 依赖）。
- **无通用安全审计日志**：`core/src/evidence` 是同步哈希链存证，不是安全事件日志。M2 新建本地 append-only KV（见 §4.4）。

## 3. M1 设计：新设备通知

### 3.1 线形（先协议规格）

复用既有 DM 信封（`dm_envelope.rs`），**新增 kind 常量**：

```
KIND_DEVICE_NOTICE = "system/device-notice"   // dm_envelope.rs，对齐契约 §2.1 的 "type"
body = { "kind": "device_joined", "deviceId": "<发送方 peerId>", "deviceName": "...", "ts": <ms> }
```

契约的扁平 JSON 映射：`type` → 信封 `kind`，其余字段入 `body`；`from == to == 本身份 rootId`（自设备管道），验签/freshness 由 `handle_dm` 外层既有逻辑保证。**不加入** `p2p/direct/dm.rs::dm_kind_is_rate_limit_exempt` 豁免清单（单发/低频，1s 桶不碍事）。

规格落点：`wiki/protocol/p2p/p2p-dm.md` 新增小节 + `code/spec/vectors/dm_envelope.json` 加一条 `system/device-notice` golden vector（`code/core/tests/dm_envelope_vectors.rs` 消费）。

### 3.2 发送路径（新设备侧）

两个时机，幂等键控 `p2p:device:noticeSent:{peerId}`（本地键，`p2p:` 前缀天然不同步）：

**时机 1 — 配对确认即时广播（契约触发点）**：
- 文件：`kernel/inbound_dm/friend.rs` `handle_friend_accept` 的 `from == my_root_id` 分支（friend.rs:73-105），在现有 `self.spawn_device_sync_reply(...)` 旁新增 `self.spawn_device_notice_broadcast(&my_root_id)`；该分支返回前写本地标记 `p2p:device:noticeSelfUntil = now + 24h`（「我是新设备」窗口，供时机 2）。
- 新增 `kernel/host/dm_handler/replies.rs::spawn_device_notice_broadcast`：照 `spawn_device_sync_reply` 模式取 `node_shared`/`signing_key_shared` → `tokio::spawn` 内：目标 = 自设备寻址全量（见下）排除本机与已 `noticeSent` 者 → 逐目标 `build_dm_envelope(KIND_DEVICE_NOTICE, ...)`（body 的 `deviceId` = 本机 peerId（`node.local_node_info()`）、`deviceName` 取 `DeviceService::get` 本机记录，缺省 `collect_local_device_info().device_name`）→ `node.dm_direct` → 成功后写 `noticeSent` 标记。
- **目标枚举抽取**：`dm_delivery/mod.rs::self_device_peers` 与 `addressing.rs::self_device_peer_infos` 的「self FriendRecord peer + DeviceService fallback」逻辑当前是 `impl Kernel` 方法，host 侧不可达。抽取纯函数 `pub(crate) fn list_self_device_peer_infos(storage: &SledStorage, root_id: &str) -> Result<Vec<PeerNodeInfo>, ContactError>` 放 `dm_delivery/addressing.rs`，两个 Kernel 方法改为薄包装（行为不变）；replies.rs 直接调纯函数。**同一函数内完成 revoked 过滤（§4.2）**，寻址语义单点收敛。

**时机 2 — 建连补发（覆盖「配对瞬间未知」的设备）**：
- 文件：`kernel/host/mod.rs::KernelHost::on_peer_connected`（现有朋友 profile-sync 逻辑旁加自设备分支）：`DeviceService::get(peer_id)` 命中且未 revoked 且 `noticeSelfUntil` 未过期且无 `noticeSent` 标记 → 复用上面的 spawn 逻辑定向补发单台。
- 为什么挂建连而非「学到清单记录时」：DeviceRecord 不含地址，学到记录 ≠ 能送达；`on_peer_connected` 天然保证已连接可投递。
- 覆盖链：新设备 C 配对时只知确认方 A（时机 1 覆盖）；A↔C pdsync 反熵后 C 学到 B 的记录，C↔B 建连时时机 2 补发 B。离线设备始终收不到（契约接受）。

**接收侧幂等在内核之外**：内核每次收到合法通知都 emit 事件（无状态管道），去重由前端 store 按 `deviceId` 做（§3.3）。

### 3.3 接收路径（既有设备侧）

- 新文件 `kernel/inbound_dm/notice.rs`：

```rust
pub(super) fn handle_device_notice(
    from: &str, body: &Value, my_root_id: &str,
    event_tx: &broadcast::Sender<P2pEvent>,
) -> Value
```

校验：`from == my_root_id`（非自身份一律 `ok(false)` 静默）→ `body.kind == "device_joined"` → `body.deviceId` 非空。通过则 `event_tx.send(P2pEvent::DeviceNoticeReceived(json!({ kind, deviceId, deviceName, ts })))`，返回 `ok(true)`。**不入消息库**（非聊天消息，不进 message inbox）。不强制 `deviceId == remote_peer_id`：同身份设备共享根私钥，互相冒充无增益；伪装拦截由连接层黑名单（§4.3）负责。
- dispatch：`inbound_dm.rs` 加分支 `other if other == KIND_DEVICE_NOTICE => notice::handle_device_notice(...)`（置于 sync 类分支旁，验签/freshness 已由外层完成）。
- 事件：`p2p/mod.rs::P2pEvent` 加 `DeviceNoticeReceived(Value)` 变体——自动经 `lib.rs` forwarder 序列化上桥（forwarder 的 `match` 仅日志用，`_ => "Other"` 兜住，无需改）。

### 3.4 前端

- `api/types.ts`：`P2pEventPayload` 联合加 `| { kind: 'DeviceNoticeReceived'; data: { kind: string; deviceId: string; deviceName: string; ts: number } }`。
- 新增 `app/src/stores/device-notices.ts`（对齐 `pending-*` 模式 + `space-notifications.ts` 的 localStorage 持久化）：
  - 键 `spark:device-notices:<rootId>` → `Array<{ deviceId, deviceName, ts }>`；`pendingDeviceNotices` ref 水合。
  - `handleDeviceNotice(data)`：`deviceId` 已存在 → 仅更新 ts（不重复弹）；`deviceId === 本机 peerId` → 忽略（`setCurrentDevicePeerId` 由 DevicesModule `load()` 后回写）。
  - `markDeviceNoticesSeen()`：清空并持久化（设备页挂载时调）。
- App.vue 既有 `listenP2pEvents`（App.vue:507）加分支：`event.kind === 'DeviceNoticeReceived'` → `handleDeviceNotice` + `ElMessage({ type: 'warning', message: \`新设备「${deviceName}」加入了你的账号，如非本人操作请立即在设备管理中撤销\` })`。
- **红点**：MinePage menu-items 循环中 `key === 'devices'` 项包 `el-badge is-dot`（`pendingDeviceNotices.length > 0`）；SettingsPage「设备管理」项同型。DevicesModule `onMounted` → `markDeviceNoticesSeen()`；`load()` 后命中 pending 的卡片显示「新加入」`el-tag`（当次查看）。
- **系统级通知（增强，非本期）**：依赖 android-notifications 草案的 `system_notify_*` 薄壳（未实施）；落地后 device notice 走其 `system` 通道。本期窗口后台时用户只能回应用后看到红点——边界如实接受。
- mock 层：现状无 `devices` 域 mock，本期不新增；渲染测试直接以 store 种子驱动。

## 4. M2 设计：设备撤销（授权集 + 断连）

### 4.1 线形：DeviceRecord 加可选字段

`core/src/device/mod.rs::DeviceRecord` 加 `revoked_at: Option<i64>`（`#[serde(default, skip_serializing_if = "Option::is_none")]`，camelCase `revokedAt`）。向后兼容：旧版本收到带字段记录 serde 忽略未知字段；缺字段反序列化为 `None`。规格同步 `wiki/protocol/p2p/p2p-dm.md` + vectors 补带 `revokedAt` 的序列化样例。**老版本盲区**（不识别字段、黑名单不生效）如实写入协议文档与 §5。

### 4.2 内核拆步

**① 授权集移除** —— 数据结构 = `DeviceRecord.revoked_at` + self FriendRecord.peer + `PriorityPeerStore`：

- `device/mod.rs` 新增 `DeviceService::mark_revoked(storage, peer_id, now_ms, node_id) -> Result<Option<DeviceRecord>>`：get → 置 `revoked_at = Some(now)`、`updated_at = now`（LWW 赢面）→ `upsert_pdsync`（personal 域，离线设备经反熵延迟学到）→ 返回记录。
- **撤销粘性（双挂钩，缺一即破）**：`upsert_self` 构造新记录时保留既有 `revoked_at`（防本机重采集洗白）；**`apply_remote` 同样保留本地已有 `revoked_at`**（防 device-sync 通道的干净远端值洗白）。**同 deviceUid 换 peerId 重新配对走新记录**（`tombstone_same_device_peers` 清掉旧 revoked 记录）——这是 M2 内唯一的「恢复」路径，需用户在旧设备上重新初始化。
- 新文件/函数落点：`Kernel::revoke_device(&mut self, device_id: &str) -> Result<()>`（`kernel/device_ops.rs`，`io_lock` + `require_storage` + `current_root_id` 需解锁态，同 `devices_view` 模式）：
  1. `device_id.trim()` 空 → `KernelError::Internal("Device id required")`；
  2. **本机保护**：`device_id == 本机 peerId`（p2p 运行时 `node.peer_id()`，未运行读 `p2p:identity`）**或** 目标记录 `device_uid == 本机 device_uid` → `Internal("Cannot revoke current device")`（双保险防 peerId 漂移；本机不可用走 `root_lock`/删除身份）；
  3. `DeviceService::get` 为 None → `Internal("Device not found")`；
  4. `mark_revoked` 置标（授权集移除 = revoked 标记，记录保留作黑名单与 UI 灰态数据源）；
  5. self FriendRecord：`ContactService::find_friend(me, me)` 的 `peer.peer_id == device_id` → `upsert_friend_pdsync(..., peer: None)` 并**主动 heal**：取清单中 `revoked_at.is_none() && last_seen_at` 最新的记录回填 peer（无则留 None）——避免 FriendRecord 单槽模型下寻址停摆；
  6. `PriorityPeerStore::remove(device_id)`（出优先重拨类目，`p2p/priority_peers.rs:80`）；
  7. `event_tx.send(P2pEvent::DeviceUpdated(record_json))`（带 `revokedAt`，前端列表即时灰态）；
  8. 安全日志两条（§4.4）；即时断连（§4.3 e）；快照广播（②）。

**② 快照广播带 revoked 标记**：
- 复用 `dm_delivery/device_sync.rs::broadcast_device_sync(&record)`（record 即带 `revokedAt` 的记录）。**前置**：`list_self_device_peer_infos` 纯函数内过滤 `revoked_at.is_some()`（①.8 之前改好），被撤销设备不再是投递目标；其余设备 `handle_device_sync::apply_remote` LWW 学到标记（黑名单生效）+ 各自 emit `DeviceUpdated`（契约「DeviceUpdated 携带 revoked 标记」由此满足）。
- pdsync 是第二传播通道（`upsert_pdsync`），覆盖当时不在线的设备：其下次上线反熵即学到——「离线设备延迟到达」语义由此承载。
- **pdsync 通道撤销粘性（🔴3 裁决，2026-08-12 定稿）**：`device:` 键经 pdsync 反熵合入时（`kernel/inbound_dm/pdsync.rs::handle_pdsync_data` 落点 ~L481，与 `profile:self` 同型的专用前置分支，先于通用 `apply_personal_remote`），执行与 `DeviceService::apply_remote` 等价的粘性合并：**本地记录带 `revokedAt` 而远端记录为 `None` 时，合入值强制保留本地 `revokedAt`**，远端其余字段与 pmeta 照常推进。裁决理由与否则复现链见 §5.4。**失败语义（补充裁决，同日定稿）**：非 tombstone 的 `device:` 键远端值解析 `DeviceRecord` 失败时，`continue` 跳过应用、**不推进 pmeta**（镜像 `msg:conv` 分支既有做法）——否则损坏/不兼容写入方推送的不可解析值会盖掉本地已撤销记录，解析失败使 `is_revoked_peer` 得 false，黑名单被绕过（🔴3 洗白洞的收窄变体）。tombstone 记录不走粘性分支（既有墓碑路径先行判定）。

**③ 连接层黑名单**：
- 判定回调（不跨层引用 `crate::device`，走宿主同型先例）：`p2p/host.rs::P2pHost` 加默认方法 `fn is_revoked_peer(&mut self, _peer_id: &str) -> bool { false }`；`kernel/host/mod.rs::KernelHost` 实现为 `DeviceService::get(peer_id).revoked_at.is_some()`（单键 KV get，符合「轻量查询」约束）。
- 拦截点（`p2p/node`）：
  - a. **入站连接** `swarm_events.rs::handle_swarm_event` `ConnectionEstablished`（~L253）：revoked → `swarm.disconnect_peer_id(peer_id)` + 不写 overlay/activity 直接 return（连接层黑名单第一闸）。
  - b. **入站 DM** `node/dm.rs::handle_dm_inbound`（~L166）开头：revoked → 回 `{"ok":false,"reason":"revoked"}`，不进 spawn_blocking（其 friend-request 重配对、聊天、同步全部到此为止）。
  - c. **入站 challenge** `node/challenge.rs::handle_challenge_inbound`：revoked → 静默忽略（不签响应）。
  - d. **出站抑制** `node/dm.rs::begin_dm_attempt`（~L39）与 `event_loop.rs::begin_connect`：目标 peerId revoked → 立即失败回包/跳过拨号。
  - 邻居池残址（OverlayPeerStore）可能被 keepalive 重拨命中 → 由 a 拦截即断，可接受（注明不额外清池）。
- e. **即时断连**：`p2p/node/api.rs` 加 `Command::DisconnectPeer { peer_id: String, tx: oneshot::Sender<Result<()>> }` + `P2pNode::disconnect_peer(&self, peer_id: &str)`；`event_loop.rs` Command 分支执行 `swarm.disconnect_peer_id`。`Kernel::revoke_device` 末尾经 `self.runtime.spawn` 调用（p2p 在跑时）。

**④ 安全日志**（以代码落地形状为准）：
- `device/mod.rs` 新增 `append_security_log(storage, kind: &str, fields: serde_json::Value, now_ms: i64)`：键 `security:log:{now_ms}:{kind}:{deviceId}`，值 JSON；普通 `storage.put`（不进 pdsync，天然本地 append-only）。`eprintln!` 双写运行日志。
- M2 写两类：`device_revoke_initiated`（入口校验通过即写，含 `deviceId/deviceName/actor:"local"`）、`device_revoke_effective`（断连+广播完成后写，含 `deviceId`）。
- **读取口（已定，本期交付）**：内部调试命令 `security_log_list`——内核 `Kernel::security_log_list(&self, limit: Option<usize>) -> Result<Vec<(String, String)>>`（`device_ops.rs`；按 `security:log:` 前缀扫描，结果倒序后 `truncate(limit)`）；壳层 `commands/device.rs::security_log_list`（入参 `SecurityLogListArgs { limit }`，出参 `SecurityLogListResult { items: Vec<SecurityLogEntryDto> }`）+ `lib.rs` 注册；`SecurityLogEntryDto` 字段为 `{ key, kind, deviceId, deviceName?, actor?, ts }`（camelCase）。前端补齐 types/command-map/index 收敛点但**不做 UI**（供测试断言与后续调试页/M6 安全中心消费）。键空间为 M3-M6 复用预留。

### 4.3 壳层与前端

- 壳层（契约命令名 `root_revoke_device`）：
  - `commands/dto.rs`：`RootRevokeDeviceArgs { device_id: String }`、`DeviceRevokeResult { success: bool }`；`DeviceDto` 加 `revoked_at: Option<i64>`（camelCase `revokedAt`）。
  - `commands/device.rs`：`root_revoke_device(args)` → `lock_kernel` → `k.revoke_device(&args.device_id)` → `map_err` → `DeviceRevokeResult { success: true }`。
  - `lib.rs` 注册（~L305 `devices_list` 旁）。无需改 capabilities/default.json（自定义 command 不逐列）。
- 前端收敛点：
  - `api/command-map.ts` 加 `'root-revoke-device': { command: 'root_revoke_device', args: { deviceId: 'deviceId' } }`（壳层参数蛇形由收敛点转换）。
  - `api/index.ts` `devices` 域加 `revoke: (deviceId: string) => invoke<DeviceRevokeResult>('root-revoke-device', { deviceId })`；`types.ts` 加 `DeviceRevokeResult`，`DeviceDto` 自动带 `revokedAt`。
- `DevicesModule.vue` 撤销交互：
  - 行操作区：非本机且未撤销 → 「撤销」文字按钮（danger）；本机无按钮（`isCurrent`）；已撤销行灰化 + 「已撤销」`el-tag`，无操作。
  - 确认：`ElMessageBox.confirm`，标题「撤销设备『{deviceName}』？」，正文必须含三条口径——①立即断连、不再同步；②**撤销不会删除该设备上已有的数据，其已保存的聊天记录仍可查看**；③离线设备将在其下次尝试连接时失效。确认钮「撤销」type=danger。
  - 成功：`ElMessage` 成功 + 列表经既有 `DeviceUpdated` 监听自动刷新。
  - 失败按 `Error.message` 映射：`Cannot revoke current device` →「不能撤销当前设备：本机请使用「锁定设备」」；`Device not found` →「设备不存在或已被移除」。

## 5. 边界与取舍（含冲突点）

| 点 | 结论 |
|---|---|
| 契约扁平 JSON vs 信封 | `type`→信封 kind、余字段入 body；无字节冲突，协议文档注明映射。 |
| 「向全部既有设备发」 vs 配对瞬间只知确认方 | 时机 1（即时广播）+ 时机 2（24h 建连补发窗）逼近全覆盖；仍收不到的离线设备无红点但清单可见（device-sync/pdsync 反熵），符合契约 best-effort。 |
| M1 部署前已配对的设备 | 无 `noticeSelfUntil` 窗口，永不发通知（其加入发生在功能上线前）。接受。 |
| 本机撤销 | 前端不显示按钮 + 内核硬拒（peerId 与 deviceUid 双重判定）；本机不可用走 `root_lock`/删除身份。 |
| 被撤销设备的历史数据 | 密钥未轮换（M3），其本地已保存数据仍可解；确认对话框与文档统一此文案口径。 |
| 持根私钥换新 peerId 重配对 | **M2 挡不住**（自动接受只验根签名）；§2.3/M3 轮换关闭此口。文档显著标注，不在 M2 模糊承诺。 |
| 老版本设备 revokedAt 盲区 | 老版本 serde 忽略字段 → 黑名单不生效；其 `upsert_self` 亦无粘性会洗掉自己的标记。缓解=粘性写入（新版本）+ 尽快全端升级；协议文档注明「全端升级前撤销语义不闭拢」。 |
| 解除撤销 | M2 无 un-revoke；同 deviceUid 换新 peerId 重新配对是唯一恢复路径（旧设备需重新初始化）。 |
| 安全日志同步 | 本地 append-only，不上网；被撤销设备学不到「对自己的指控」无妨（其连接已被拦）。 |
| 被撤销设备的自感知 | **学不到自己的 revoked 记录**：知情设备在 ConnectionEstablished 即断连，pdsync 无从发生（§5.4 更正：本文档初版「经 pdsync 学到」的表述与黑名单设计矛盾，作废）。被撤销设备的 UI 自感知与强制重配对引导列为后续增强，M2 不做；其在任何不知情设备上能被识别，靠的是知情方本地的撤销粘性（§5.4）。 |

### 5.4 裁决：pdsync 反熵通道的撤销标记竞争（reviewer 🔴3，2026-08-12 定稿）

**复现链（已核实成立）**：A 撤销 B（t0，A 本地 `device:{B}` 带 revokedAt）→ B 重启（t1>t0；B 被所有知情设备即断，永远学不到自己的 revoked 记录，`upsert_self` 粘性在 B 本地无从触发——其本地记录本就干净，外发记录恒干净恒新 ts）→ B 连上未学到撤销的设备 D 完成 pdsync（D 的 `device:{B}` 被写成干净 + ts=t1）→ A↔D 反熵，并发裁决 ts 新者胜（`pdsync_remote_wins` 同型规则）→ A 本地 B 的 revokedAt 被洗没，`is_revoked_peer(B)` 变 false，B 重新连入。**撤销被绕过。**

**根因**：撤销粘性此前只挂在两处——`upsert_self`（本机重采集）与 `apply_remote`（device-sync DM 通道）；而 pdsync 反熵对 `device:` 键走通用裸 `apply_personal_remote`（`pdsync.rs` ~L490），并发时纯 pmeta LWW，无粘性。三条设备记录输入通道中有一条漏挂，即全破。

**候选评估**：
- ① pdsync 应用侧对 `device:` 键加与 `apply_remote` 等价粘性合并（本地有 revokedAt、远端无 → 合入值保留本地 revokedAt）：补全第三通道，改动局部于 `handle_pdsync_data` 一个前置分支（与 `msg:conv`/`profile:self` 专用分支同型），不改 LWW 本体，行为可单测。代价：本地一旦撤销即不可经同步逆转——与 M2「无 un-revoke」语义自洽。
- ② revoked 单调语义（合入时 `revoked_at = max(local, remote)`）：同能防洗白且天然承载「撤销传播」；但要求每条 `device:` 合入路径都先解析本体 JSON 再改写，侵入 `apply_personal_remote` 通用热路径，且语义扩展（未来更多单调字段）无承载点。
- ③ 记录为已知边界留给 M3：放任「撤销被一台离线设备+被撤销设备协同洗白」——M3 epoch 轮换按契约排期较远，期间撤销语义形同虚设，不可接受。

**裁决：采 ①**。落点与规则已写入 §4.2-②；`upsert_self` 粘性、`apply_remote` 粘性、pdsync 粘性三处构成「revokedAt 只增不减」的完整闭环，M2 范围内撤销语义闭拢（「换 peerId 重配对」仍属 §5 表中 M3 边界，不受影响）。

**补充裁决（同日，reviewer 增量复核）**：pdsync 粘性分支的**解析失败语义**采「跳过应用、不推进 pmeta」（镜像 `msg:conv` 分支的整键 `continue`），已钉入 §4.2-② 与 §6-7b。理由：回落通用路径会让不可解析的 `device:` 值盖掉本地已撤销记录，解析失败经 `.ok().flatten()` 使 `is_revoked_peer` 得 false——黑名单被损坏/不兼容数据绕过，是 🔴3 洗白洞的收窄变体。触发需数据损坏或未来不兼容写入方（正常链路不复现），但修复成本仅一个分支语义，不接受残余风险。

## 6. 测试点清单（交测试工程师）

**内核集成/单元**（`code/core/tests/`，新增 `kernel_device_revoke.rs` + 既有文件扩面）：

M1：
1. 配对确认（`friend-accept` from==me）后新设备向已知自设备发出 `system/device-notice`：kind/body 字段齐、签名可验、目标排除本机与已 `noticeSent` 者。
2. `handle_device_notice`：`from == me` 且验签通过 → 恰好一次 `DeviceNoticeReceived`；`from != me`、缺 `kind`/`deviceId` → 静默无事件。
3. 时机 2：`noticeSelfUntil` 窗口内 + 自设备建连 → 补发一次；窗口外/已标记 → 不发。
4. golden vector：`spec/vectors/dm_envelope.json` 新样例往返（构造/验签一致）。

M2：
5. `revoke_device` 正常流：`revokedAt` 落库、self FriendRecord peer 清除/heal、`PriorityPeerStore` 不再含该设备、`DeviceUpdated` 事件带 `revokedAt`。
6. 本机保护：peerId 命中 / deviceUid 命中均 `Cannot revoke current device`；`Device not found`；锁定态 `Locked`。
7. 粘性：revoked 后 `upsert_self`（模拟被撤销设备重启）→ `revokedAt` 保留；其外发记录仍带标记。
7b. **pdsync 粘性（🔴3 回归）**：`handle_pdsync_data` 对 `device:` 键——本地带 revokedAt + 远端干净记录（ts 更新、并发 vv）→ 合入值保留 revokedAt、pmeta 推进、远端其余字段照常合入；本地干净 + 远端带 revokedAt → 正常学到标记；tombstone 记录不经粘性分支（沿用既有墓碑路径）；**远端值不可解析 DeviceRecord → 跳过应用、pmeta 不推进**（解析失败语义，防损坏数据绕过黑名单）。
7c. **🔴3 复现链端到端回归**：A 撤销 B → B 侧干净记录（ts 新）经第三设备 D 反熵回 A → A 本地 revokedAt 仍在、`is_revoked_peer(B)` 恒 true。
8. LWW：revoked 记录（updated_at 新）覆盖正常记录；更旧的正常记录到达不覆盖标记。
9. 寻址过滤：`list_self_device_peer_infos` 排除 revoked（broadcast/notice/聊天自设备投递同享）。
10. 连接层：revoked peer 的 `ConnectionEstablished` → 立即 disconnect 且不进 overlay/activity；dm 入站 → `{"ok":false,"reason":"revoked"}` 且宿主 `handle_dm` 未被调用；challenge 入站无响应；出站 `begin_dm_attempt`/`begin_connect` 立即失败。
11. 即时断连：`disconnect_peer` 命令通道走通（已连接 peer 被断）。
12. 安全日志：`device_revoke_initiated`/`device_revoke_effective` 两条，字段完整、键递增；经 `security_log_list`（壳层 inner 直调）断言可读、倒序、limit 生效。
13. serde 兼容：无 `revokedAt` 的旧 JSON → `None`；带字段 JSON 往返无损。

**壳层/前端渲染**（`code/app/src/tests/`）：
14. `root_revoke_device` 命令：参数校验 → 内核错误透传 → 成功 `success: true`。
15. DevicesModule：带 `revokedAt` 的行灰态 + 「已撤销」tag、无撤销按钮；本机行无撤销按钮；确认对话框文案含「不会删除该设备上已有的数据」。
16. `DeviceNoticeReceived` → ElMessage 一次 + 红点出现；同 `deviceId` 重复事件不重复弹；进入设备页红点清除；本机 peerId 的通知被忽略。

## 7. 实施拆分（可独立提交/立项）

| 步 | 内容 | 层级 | 依赖 |
|---|---|---|---|
| S1 | 协议规格（p2p-dm.md 新 kind + `revokedAt`）+ golden vectors | wiki/protocol + code/spec | 无（先行） |
| S2 | M1 内核：`KIND_DEVICE_NOTICE`、`inbound_dm/notice.rs`、dispatch 分支、`spawn_device_notice_broadcast` + `noticeSelfUntil`/`noticeSent` 幂等、`on_peer_connected` 补发、`list_self_device_peer_infos` 纯函数抽取、`P2pEvent::DeviceNoticeReceived` | core/kernel + core/device | S1 |
| S3 | M1 前端：types、`stores/device-notices.ts`、App.vue 分支、MinePage/SettingsPage 红点、DevicesModule「新加入」 | app/src | S2（事件名） |
| S4 | M2 数据面：`DeviceRecord.revoked_at`、`mark_revoked`、`upsert_self` 粘性、`apply_remote` 粘性、**pdsync `device:` 键粘性分支**（§5.4 裁决）、寻址过滤（S2 抽出的纯函数内）、`P2pHost::is_revoked_peer` | core/device + core/kernel(inbound_dm/pdsync) + core/p2p(host) | S1 |
| S5 | M2 内核编排：`Kernel::revoke_device` + FriendRecord peer 清除/heal + `PriorityPeerStore::remove` + 安全日志（含 `security_log_list` 内核查询）+ `disconnect_peer` 命令（api.rs/event_loop） | core/kernel + core/p2p(node) | S4 |
| S6 | M2 连接层：四个拦截点（ConnectionEstablished/dm 入站/challenge 入站/出站抑制） | core/p2p(node) | S4 |
| S7 | M2 壳层 + 前端：dto/commands/lib.rs/command-map/api（含 `security_log_list` 壳层命令与前端收敛点，无 UI）+ DevicesModule 撤销交互 | app/src-tauri + app/src | S5 |

S2 与 S4 可并行（不同文件面）；S5/S6 可并行；S3/S7 各依赖其内核步的事件名/命令名。

## 8. 决策点（已定，2026-08-11 team-lead 拍板）

1. **通知红旗文案：保留**。ElMessage 文案定为「新设备『{deviceName}』加入了你的账号，如非本人操作请立即在设备管理中撤销」——安全引导是 M1 的存在意义（§3.4 以此为准）。
2. **24h 补发窗**：按 24h 落地（`p2p:device:noticeSelfUntil = now + 24h`），上线观察后再调。
3. **安全日志读取口**：本期加内部调试命令 `security_log_list`（内核查询 + 壳层命令，前端收敛点补齐但不做 UI），便于测试断言安全日志（§4.4 / §6.12 / §7-S5·S7 已同步回填）。
