# relay 预约真机实测记录（2026-09-01）

> 角色：真机联调 / 根因定位 | 状态：**机制跑通（双根因修复后预约形成）**
> 对象：relay 单层模型（product/relay-strategy.md、architecture/p2p/relay-implementation.md）
> 拓扑：PC 双实例（A=relay、B=客户端，同 E2E 账号，同机）+ dev_harness 免 UI 驱动

## 一、结论

relay 预约此前**从未在任何环境真正形成过**——R1–R3 单元测试全部通过、
代码评审通过，但端到端路径被两个 libp2p 协议层缺陷叠加阻断。修复后
A/B 双向预约成立（`relay_status.reservations` 各含对方，期限 ≈2h，
与 RELAY_DEFAULT_DURATION_LIMIT_SECS 一致）。

## 二、根因（两个，叠加）

### 根因 1：电路监听地址缺 relay 传输段（MissingRelayAddr）

`request_relay_reservation` 用裸 `/p2p/<relay>/p2p-circuit` 调
`swarm.listen_on`。libp2p-relay 0.21 client transport 要求完整形式
`<relay-addr>/p2p/<relay>/p2p-circuit`（`parse_relayed_multiaddr`
缺 relay_addr 即 `Error::MissingRelayAddr`）。listen_on 同步返回 Err
→ 只发了一条 P2pEvent::Warning（UI 事件，日志不可见）→ 下轮 tick 重试，
无限循环且**无任何日志痕迹**。

伴随缺陷：overlay 存储的基地址可能自带 `/p2p/<peer>` 尾段（来源口径
不一），直接拼接产生 `.../p2p/<relay>/p2p/<relay>/p2p-circuit` 双重
尾段。修复时一并剥除。

### 根因 2：relay 未登记 external address（NoAddressesInReservation）

libp2p relay server 接受预约时，响应只携带 swarm 的
`external_addresses`（`relay::Behaviour` 内部 `ExternalAddresses`，
仅由 `Swarm::add_external_address` 播种）。测试网内 AutoNAT 永远
unknown（无公网探测节点）→ external 集为空 → 预约接受但响应地址数为
0 → 客户端以 `Reservation(Protocol(NoAddressesInReservation))` 失败，
电路监听随即关闭。

真实网络同样会踩：家庭 PC 有全局 IPv6 但 AutoNAT 未判 Public 时，
预约必然失败——这不是测试环境特有问题。

### 修复落点（code/core/src/p2p/node/）

- `relay_manager.rs` `request_relay_reservation`：改用
  `build_circuit_address`（含传输段）发起 listen_on；无传输段时跳过
  等下轮 tick。
- `relay_manager.rs` `build_circuit_address`：剥除基地址尾部
  `/p2p/<peer>` 再拼 `/p2p/<relay>/p2p-circuit`（改 `pub(super)` 供
  测试断言）。
- `relay_manager.rs` 新增 `register_relay_external_addrs`：relay 角色
  服务期间把公网段监听地址（`is_public_external_addr` 口径，与
  spark:relay 共享池发布一致）登记为 external address。
- `swarm_events.rs`：每个 `NewListenAddr` 都调用登记（多监听地址异步
  生效，首次事件时公网段可能尚未绑定）；AutoNAT Public / UPnP 映射
  地址显式登记。
- 排障日志转正：`[p2p] relay reservation request/accepted`、
  `relay server: reservation accepted/DENIED`（稀有事件，排障必需）。

### 排障过程备忘（方法论）

client 对预约被拒/失败**无任何事件**（libp2p-relay 0.21 无
ReservationReqFailed/Denied），失败仅表现为电路监听关闭；而 listen_on
Err 连监听都不会建立——两条失败路径在日志上都近乎隐形。定位靠
dev_harness 新增的**轮询模式**（运行期热查询 relay_status，免重启）
+ 三处临时 eprintln（候选选择/listen_on 结果/server 侧事件）逐级
排除。libp2p 内部 tracing 日志未接入本壳层 log 门面（log crate，
Info 级），server 拒绝原因只能经 RelayServer 事件观测。

## 三、验证

- 双实例实测：修复前 `reservations: []`（无限重试无声）；修复后双向
  预约成立，expiresInMs ≈ 7.13e6（≈2h 配额）。
- 新增回归测试 `relay_reservation_request_builds_full_circuit_addr`
  （完整地址构造 + 双 /p2p 剥除 + 无地址跳过三断言）。
- 回归：lib 484 passed / 0 failed；全量回归见本节末尾补充。

## 四、手机蜂窝端到端终验（2026-09-02，追加）

拓扑：PC 双实例 A（relay）/B（同机模拟 NAT 后节点）+ 手机（E2E 账号，
纯蜂窝 LTE）。为模拟「B 直连不可达」，Windows 防火墙拦 TCP 15002
（B 端口；15003/A 放行）。

- 手机 → A 直连（IPv6 蜂窝）✓；手机向 A、B 各完成 relay 预约
  （Android relay client 路径同步验证）✓
- **手机经 `/ip6/.../tcp/15003/p2p/A/p2p-circuit/p2p/B` 拨通 B**
  （direction=dialer，双电路连接），B 的直连 15002 全部 Timeout ✓
- 电路上同步流量确认：`handle_dm pdsync-data remote_peer=B` ✓

终验再抓出两个根因并当场修复：

### 根因 3：电路基地址误选（双电路段）

`build_circuit_address` 选基地址时不排除已含 `/p2p-circuit` 的地址——
relay 自己的电路地址被误作基地址再拼，产生
`.../p2p-circuit/p2p/<relay>/p2p-circuit` 双重电路段，对端拨号
`MultipleCircuitRelayProtocolsUnsupported`。修复：跳过电路段基地址、
ws 基地址降权垫底（Android 无 ws 传输）。`220a5cf`

### 根因 4：电路地址拨号缺目的段（MissingDstPeerId）

DHT/announce 分发的电路地址（`<relay-addr>/p2p/<relay>/p2p-circuit`）
在**全部拨号路径**被原样使用——libp2p relay client 拨号要求地址带
`/p2p/<dstPeer>` 尾段（`DialOpts::peer_id().addresses()` 也不会自动
追加）。修复：`peer_targets::ensure_circuit_dst_peer` 统一补全，6 处
拨号构造点接入（rediscovery×2、overlay tick、pending-connect 批次、
org-direct 批次）。`a3057f9`

### 测试环境备忘

- **Android 后台冻结假死**：MIUI/Android cached-app freezer 会把退到
  后台的 App 整机冻结（所有线程 `do_freezer_trap`，0% CPU、日志静默），
  症状酷似代码挂死。真机测试前：
  `device_config put activity_manager_native_boot use_freezer false` +
  `settings put global stay_on_while_plugged_in 7`。
- **VPN（TUN 模式）会劫持入站连接的回包路由**：表现为 ping 通、TCP
  入站全 Timeout。联调 p2p 入站前确认 VPN/TUN 已关。
- dev_harness 指令经 run-as 写文件时 shell 转义易碎，用 base64 投递。

## 五、遗留观察（未阻断，登记）

- relay 响应回带的地址集 = 已登记 external 地址（公网段监听地址）；
  本机发布对外电路地址走 `build_circuit_address`（overlay 已知 relay
  地址），两者口径独立，均已验证可用。
- `spark:relay` 共享池 provide 仍需 AutoNAT Public 才触发（R1 设计）；
  测试网内 poolSize=0 属预期，真实网络由公网节点补足。
- overlay/announce 中修复前发布的双电路脏地址自然过期；新发布已干净。
