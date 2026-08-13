# 节点重新寻址——实施追踪

> 关联：核心设计见 [节点重新寻址：基于 DHT 的方案](peer-rediscovery)

## 1. 实施路径

### 阶段 A：核心重新寻址链路

按依赖关系拆分为四个工作包，可并行推进 WP1 与 WP2：

#### WP1：relay 客户端预约（前置，零实现）

> 预估工作量：2–3 天。这是整个方案的承重墙，且是从零实现。

1. `p2p/relay_manager.rs`（新文件）：relay 候选选择（优先信任线节点）、预约请求、预约状态管理
2. `swarm_events.rs`：`SparkBehaviourEvent::RelayClient` 事件处理（`ReservationReqAccepted` / `ReservationReqFailed` / `ReservationReqDenied`）
3. `event_loop.rs`：`relay_reservations: Vec<RelayReservation>` 状态字段；`listen_addr_strings` 追加电路地址
4. `tick.rs`：预约失效重选。**注**：rust-libp2p relay client 在 circuit listener 存活期间会**自动续期**预约，tick 无需实现续期逻辑，只需在 `ReservationReqFailed`/连接断开时移除并重选候选——工作量比预估小
5. **地址过滤**：`listen_addr_strings` 组装时剔除 IPv6 link-local（`fe80::/10`，仅链路本地有效）——避免向 gossip/DHT 发布无意义地址；私有 IPv4（`192.168.0.0/16` 等）保留，同 LAN 场景有用
5. `behaviour.rs`：relay server 按 `enable_relay_server` 配置条件挂载（`Toggle<relay::Behaviour>`），移动端关闭
6. `constants.rs`：`RELAY_RESERVATION_TARGET = 2`（主备各一）、`RELAY_RENEWAL_THRESHOLD_SECS = 1800`（剩余 30min 续期）

**验收**：两个本地节点，A 经 relay B 建立预约后，C 通过电路地址 `/p2p/B/p2p-circuit` 能连通 A。

#### WP2：DHT 事件驱动重发 + NetworkChange 命令

> 预估工作量：1–2 天。依赖 WP1（电路地址需包含在重发内容中）。

1. `api.rs`：`Command::NetworkChanged` 变体
2. `swarm_events.rs`：`ExternalAddrConfirmed` 追加 `publish_node_presence_record` 调用
3. `event_loop.rs`：debounce 计时器状态（`pending_network_change: Option<Instant>`）
4. `tick.rs`：debounce 到期检查 → 执行重发布
5. `P2pConfig`：`dht_republish_interval_ticks: Option<u64>` 覆盖项（移动端传 120 = 2h）
6. **协议规格同步**（"先规格后实现"纪律）：announce 携带 circuit 地址是内容扩展而非格式变更（签名结构与键序不变，无需新 golden vectors），但仍需在 [p2p](../../protocol/p2p) §5.1 补一句地址列表可含 `/p2p-circuit` 中继地址、§13.2 注明事件驱动重发路径、§17 速查表登记新常量——规格先行，实现随后

**验收**：手动修改节点监听地址后，5s 内 DHT 记录包含新地址。

#### WP3：优先类目集合与竞速

> 预估工作量：2–3 天。依赖 WP2（DHT 查询路径可用）。

1. `p2p/priority_peers.rs`（新文件）：`PriorityPeerStore` 实现（sled 持久化）
2. `p2p/host.rs`：`P2pHost` trait 新增 `is_priority_peer` 方法
3. `kernel/host.rs`：`P2pHost` 实现中桥接 `PriorityPeerStore`
4. `swarm_events.rs`：`ConnectionClosed` 分支中检查 `is_priority_peer`，触发竞速
5. `dht.rs`：`confirm_dht_node_record` 新增"未连接先拨号"分支；`pending_rediscovery_confirm` 暂存
6. `event_loop.rs`：`rediscovery_states: HashMap<PeerId, RediscoveryState>` 状态管理
7. `tick.rs`：~~Backoff 到期检查 → 重新竞速~~（M10 已删 `poll_rediscovery_retries`，tick 内零主动拨号）
8. `kernel/contact_ops.rs` / `kernel/inbound_dm/friend.rs`：好友确认/删除/拉黑钩子维护 `PriorityPeerStore`
9. **DM 拨号目标合并邻居池地址**（关键接缝）：现有 DM 发送路径的 `PeerNodeInfo` 仅从 `FriendRecord.peer`（加好友时刻的静态地址）装配，`build_dial_targets` 不查邻居池——竞速写入 `OverlayPeerStore` 的新地址 DM 拨号看不到。已连接时 `dm_direct` 短路直发不受影响，但"断连时立即发消息"会用旧地址拨号失败。修补：新增统一的 `resolve_peer_node_info(peer_id)` 装配点——邻居池最新地址在前（已经过 IPv6 优先排序）、`FriendRecord.peer` 静态地址兜底去重，DM/自设备同步等所有 `dm_direct` 调用方改走此装配点

**验收**：两个节点建立好友关系后，模拟 A 地址变化，B 在 60s 内通过 DHT 竞速恢复连接。

#### WP4：壳层网络事件

> 预估工作量：1–2 天（Android）。依赖 WP2（`NetworkChanged` 命令可用）。

1. Android：`ConnectivityManager.NetworkCallback` 封装为 Tauri plugin
2. iOS：`NWPathMonitor` + 前台恢复事件（iOS 壳启动后）
3. Desktop：可选——`ExternalAddrConfirmed` 已覆盖大部分场景，壳层网络变化可作为补充
4. 移动端构建配置：强制 `DhtMode::Client`

**验收**：Android 真机 WiFi → 蜂窝切换后 10s 内完成 DHT 重发布。

### 阶段 A 总验收标准

- 手机 WiFi → 蜂窝切换后，**主动重连路径** ≤10s 恢复（桌面地址缓存有效时）
- **DHT 竞速路径** ≤60s 恢复（双方地址均变化时）
- 蜂窝 CGNAT 场景下恢复经 relay 电路地址达成，非直连
- 连接恢复走完整三层身份确认，无跳过验签
- 全部 488+ 现有测试无回归

### 阶段 B：精细化（非阻塞，阶段 A 验收后迭代）

1. **dcutr 接入**：电路连接建立后自动尝试打洞升级为直连
2. **自适应重发布间隔**：根据网络切换频率动态调整（频繁切换 → 临时缩短间隔）
3. **DHT 查询结果缓存优化**：延长 peer 地址在 PeerStore 中的 TTL，减少重复查询
4. **账号级 rendezvous 目录**：`key = sha256("spark:devices:" + rootId)`，根密钥签名的设备目录记录，一次查询发现全部在线自设备，替代逐 peerId 查询。注意 Kad 同 key 多发布者互相覆盖（last-writer-wins），目录记录需 seq 合并机制

---

## 2. 常量与配置

### 2.1 新增常量（`constants.rs`）

```rust
/// 网络切换 debounce（5s）。
pub const NETWORK_CHANGE_DEBOUNCE_MS: i64 = 5_000;

/// 移动端 DHT 周期重发间隔（keepalive tick 计数：120 tick ≈ 2h）。
pub const DHT_MOBILE_REPUBLISH_TICKS: u64 = 120;

/// relay 预约目标数（1 主 1 备）。
pub const RELAY_RESERVATION_TARGET: usize = 2;

/// relay 预约续期阈值（剩余不足 30 min 时续期）。
pub const RELAY_RENEWAL_THRESHOLD_SECS: u64 = 30 * 60;

/// 优先类目 peer 集合的 sled 存储键。
pub const P2P_PRIORITY_PEERS_KEY: &str = "p2p:priority-peers";
```

### 2.2 配置项（`P2pConfig`）

```rust
/// DHT 周期重发间隔覆盖（tick 计数；None = 默认 240 = 4h，移动端传 120 = 2h）。
pub dht_republish_ticks: Option<u64>,

/// 是否启用 relay server（接受他人预约）。桌面默认 true；移动端强制 false
/// （节省流量与电量，移动端只作 relay client）。
pub enable_relay_server: bool,
```

### 2.3 参数速查

| 参数 | 值 | 说明 |
|---|---|---|
| 网络切换 debounce | 5 s | 避免短时间多次切换导致的重复发布 |
| 移动端 DHT 周期重发 | 2 h（120 tick） | 蜂窝地址池与 CGNAT 绑定回收更频繁 |
| 桌面端 DHT 周期重发 | 4 h（240 tick） | 现有值不变 |
| 优先类目触发竞速 | 发送时懒触发 / 网络恢复事件（connection-policy M4/M10） | 本地拨号与 DHT 查询并行发起；断线不再自动触发 |
| 组织成员断开触发 DHT 查询 | 连接断开 + 30 s | 维持现有串行兜底口径 |
| DHT 查询失败 | 静默回 Idle（M10 删退避） | 等下一个真实事件（网络恢复 / 发送懒触发 / 对端拨入）；删 `rediscovery_backoff_ms` / `REDISCOVERY_MAX_FAILURES` / `REDISCOVERY_BACKOFF_MAX_MS` |
| relay 预约目标 | 2（1 主 1 备） | 移动端也应维护 |
| relay 预约续期阈值 | 剩余 < 30 min | 自动续期 |
| 移动端 DhtMode | `Client` | 只查询和发布自身记录，不参与路由 |

---

## 3. 与现有模块的映射

### 3.1 新增文件

| 文件 | 职责 |
|---|---|
| `code/core/src/p2p/relay_manager.rs` | relay 候选选择、预约请求、预约状态管理、`relay::client::Event` 处理 |
| `code/core/src/p2p/priority_peers.rs` | `PriorityPeerStore`（sled 持久化的优先类目 peer 集合） |

### 3.2 修改文件

| 文件 | 变更 |
|---|---|
| `code/core/src/p2p/node/dht.rs` | `confirm_dht_node_record` 新增"未连接先拨号"分支；新增 `pending_rediscovery_confirm` 暂存 |
| `code/core/src/p2p/node/swarm_events.rs` | `ExternalAddrConfirmed` 追加 DHT 重发；`ConnectionClosed` 新增优先类目竞速触发；新增 `RelayClient` 事件分支；`ConnectionEstablished` 新增 rediscovery 确认完成 |
| `code/core/src/p2p/node/tick.rs` | 新增：debounce 到期检查、relay 预约过期检查；竞速 Backoff 到期检查（M10 已删 `poll_rediscovery_retries`） |
| `code/core/src/p2p/node/event_loop.rs` | 新增状态字段：`relay_reservations`、`rediscovery_states`、`pending_network_change`、`pending_rediscovery_confirm`；`listen_addr_strings` 追加电路地址 |
| `code/core/src/p2p/node/api.rs` | `Command::NetworkChanged` 变体；`P2pNode::network_changed()` 公开方法 |
| `code/core/src/p2p/node/mod.rs` | `P2pConfig` 新增 `dht_republish_ticks` 覆盖项 |
| `code/core/src/p2p/host.rs` | `P2pHost` trait 新增 `is_priority_peer` 方法 |
| `code/core/src/p2p/constants.rs` | 新增 §2.1 全部常量 |
| `code/core/src/p2p/announce.rs` | 不变（签名结构不变，仅 `listen_addr_strings` 返回的地址内容扩充） |
| `code/core/src/p2p/peer_targets.rs` | 地址排序：直连地址在前、circuit 地址在后 |
| `code/core/src/p2p/behaviour.rs` | relay server 改为 `Toggle<relay::Behaviour>`，按 `enable_relay_server` 条件挂载（§2.2） |
| `code/core/src/kernel/host.rs` | `P2pHost::is_priority_peer` 实现（桥接 `PriorityPeerStore`）；`PriorityPeerStore` 持有与持久化 |
| `code/core/src/kernel/contact_ops.rs` | 自设备配对完成回调 → `PriorityPeerStore::add` |
| `code/core/src/kernel/inbound_dm/friend.rs` | 好友确认/删除/拉黑回调 → `PriorityPeerStore::add`/`remove` |
| `code/app/` (Tauri 壳) | Android：`ConnectivityManager.NetworkCallback` plugin；iOS：`NWPathMonitor` + 前台恢复事件；移动端 `DhtMode::Client` 强制配置 |

### 3.3 不变文件

| 文件 | 说明 |
|---|---|
| `code/core/src/p2p/challenge.rs` | 三层确认逻辑不变 |
| `code/core/src/p2p/envelope.rs` | 信封签名不变 |
| `code/core/src/p2p/overlay_store.rs` | 邻居池结构不变 |

---

## 4. 测试计划

### 4.1 单元测试

| 测试 | 文件 | 验证点 |
|---|---|---|
| `relay_reservation_lifecycle` | `relay_manager.rs` | 候选选择 → 预约请求 → 事件处理 → 状态更新 |
| `circuit_addr_in_announce` | `event_loop.rs` | `listen_addr_strings` 包含电路地址 |
| `priority_peer_store_crud` | `priority_peers.rs` | add/remove/is_priority/list + sled 持久化往返 |
| `rediscovery_failure_aborts_to_idle` | `rediscovery.rs` | 失败（DHT 未命中 / 确认失败 / 拨号失败）回 Idle 并清暂存，不卡 Racing（M10） |
| `address_sort_ipv6_first` | `peer_targets.rs` | 排序为 IPv6 直连 → IPv4 直连 → 电路中继 |

### 4.2 集成测试（`code/core/tests/`）

| 测试 | 验证点 |
|---|---|
| `p2p_relay_reservation` | A 经 B 建立预约后，C 通过电路地址连通 A |
| `p2p_dht_event_republish` | 地址变化后 5s 内 DHT 记录包含新地址（不等 4h 周期） |
| `p2p_priority_rediscovery` | A/B 好友关系 → A 地址变化 → B 竞速恢复连接（≤60s） |
| `p2p_priority_rediscovery_idle` | A 长期不在线 → B DHT 未命中后回 Idle 静默，不残留退避/offline 状态（M10） |
| `p2p_non_priority_no_race` | 非优先类目 peer 断开不触发竞速 |

### 4.3 真机验证（阶段 A 验收）

1. Android 手机 + PC 互加好友
2. 手机 WiFi 下正常收发消息
3. 手机切到 4G/5G
4. 验证：10s 内恢复（主动重连路径）或 60s 内恢复（DHT 竞速路径）
5. 验证：消息收发正常，三层确认日志完整
