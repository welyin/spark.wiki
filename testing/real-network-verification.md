# 真实网络验证（试点前一次即可）

> 本文档从 [testing.md](testing.md) 拆分出来，独立覆盖真实网络环境验证。

以下能力无法在 localhost 验证，试点前用 2~3 台真机 + 手机热点/VPS 做一次：

- UPnP 端口映射（真实家用路由器）；
- DCUtR 打洞（两个 NAT 后节点，手机热点 + 家庭宽带即可）；
- AutoNAT 公网可达性确认（一台 VPS 常驻节点）；
- IPv6 GUA 可达（手机热点通常直接给真前缀）。

## 实测记录

### 2026-08-10 手机蜂窝 5G ↔ PC WiFi（同账号双设备）

**拓扑**：Android 真机（Redmi，中国移动 5G，蜂窝）↔ macOS（WiFi）。同 rootId（`e315e86a...`）两台设备，PC peerId=`12D3KooWCNTL...`，手机 peerId=`12D3KooWJV5p...`。分支 `feat/plugin-runtime-quickjs`。

**联调链**：vite 独立起（`--host` 0.0.0.0）→ Android 经 `adb reverse tcp:1420` 走 USB 加载前端（断 WiFi 不影响热重载）→ 桌面端复用同一 vite。命令 `npm run tauri dev android`（`scripts/dev-multi.mjs` 的 android 模式）。

**结论**：

| 项 | 结果 | 证据 |
| --- | --- | --- |
| IPv6 GUA 直连 | ✅ 一次成功，无 relay | 手机蜂窝获 `2408:8453:...` 全球地址，dialer 方向拨 PC `2408:8352:...` 成功；PC listener 收到入站。`num_established=1`，双方 peerId 互认 |
| pdsync 自设备同步 | ✅ 双向工作 | PC 收到手机 `pdsync-hello`+`pdsync-data`；`handle_hello ct:friend diff`、`PROFILE_CHAIN applied=true` |
| 自消息互通 | ⚠️ 通，但**首次延迟明显** | 见下方根因 |

**消息延迟根因（非网络问题）**：两端自 FriendRecord（`ct:friend:{自己rootId}`）的 `peer.peer_id` 被**自指污染**（指向本机而非对端），`deliver_to_devices` 找不到有效投递目标。直到 `heal_self_pointing_friend_record` 自愈（等 device-sync 交换设备记录后重写）才恢复投递。**延迟全部来自自愈触发时机，与 P2P 连接层无关**（连接早已建立）。

```
PC：  ConnectionEstablished(dialer) → self-heal CNTL→JV5p → P2P_DM_INBOUND kind=chat
手机：self-heal JV5p→CNTL（21:17:08）→ 之后才能投递
```

**自愈后仍存在单向**：PC←手机 方向通（手机拨号 PC），手机←PC 方向因「PC 在邻居池无可拨地址 + 手机蜂窝端只能 listener 入站（无 relay）」暂不通。

**附带发现的邻居池噪音**（不阻塞，另行排障）：
- 大量过期 peer 的 `192.168.31.134` / `10.x` / `192.168.240.1` 地址拨号超时/拒绝；
- Android 禁用 websocket 后，邻居池 `.../ws` 地址报 `MultiaddrNotSupported`（预期）；
- `WrongPeerId`/`InvalidData`：邻居池串台的过期 peer 记录。

**诊断能力补强（本次联调落地）**：
- P2P swarm 事件日志（`[p2p]` 前缀 eprintln）：`core/src/p2p/node/swarm_events.rs`，覆盖连接生命周期/地址事件/拨号错误；
- log crate → stderr 桥接：`core/src/log_bridge.rs`（`RUST_LOG` 控制，缺省 Info），原被静默丢弃的全库 `log::info!`（`[P2P_DM_INBOUND]`/`[CT_SYNC]`/`[BLOB]` 等）全部可见；
- chat 投递起点/终点日志：`core/src/kernel/dm_delivery/spawn.rs` 的 `[chat-delivery] send/result`。

观测命令：`adb logcat -s RustStdoutStderr:I | grep -E '\[p2p\]|\[chat-delivery\]|\[deliver-to-devices\]|P2P_DM_INBOUND'`。

### 2026-08-10 晚 跨网 IPv6 TCP 直连复测（手机蜂窝 ↔ PC 宽带）

**拓扑**：手机（Redmi，中国移动纯蜂窝，WiFi 已断）↔ PC（macOS，家宽）。两端均有全球 IPv6 GUA（手机 `2408:8554/8453:*`，PC `2408:8352:443:cb81:*`）。

**网络层实测结论（决定性）**：**IPv6 ICMP 双向通，但 TCP 入站双向被拦。**

| 方向 | ICMP ping6 | TCP 15002 | 判定 |
| --- | --- | --- | --- |
| 手机 → PC | ✅ 通（RTT ~85ms，0% 丢包） | ❌ 全 Timeout（3 个地址，应用层 + shell nc 双重验证） | PC 宽带运营商拦入站 TCP |
| PC → 手机 | ✅ 通 | ❌ 全 Timeout（nc 3 个地址） + 手机 netstat 显示 `SYN_SENT` 卡住无回应 | 移动蜂窝拦入站 TCP |

**关键判别证据**：手机 nc PC 的 80 端口也是 `Timeout` 而非 `Connection refused`——若仅端口未开应是立刻 `refused`，`Timeout` 说明 **TCP SYN 包未到达对端即被路径防火墙丢弃**；而 ICMP ping 通说明 IP 层路由正常。两者并存 = 运营商对入站 TCP 做协议级过滤，放行 ICMP。

**结论**：当前跨运营商网络下，**IPv6 地址虽端到端可路由（ICMP 通），但非标端口的 TCP 直连不可用**。应用层无法解决。dcutr 打洞在此无效（无 NAT，是运营商 TCP 过滤，非地址映射问题）。

唯一可靠的跨网保底路径是**中继**：双端各自**出站**连到一台公网可达的中继节点（出站方向运营商不拦），经其转发收发。注意定位——Spark 是完全去中心化的，**内核不内置、不绑定任何中继节点**；中继以**插件**形态存在，由用户自备公网服务器跑 Spark 充当（方案见 `wiki/product/p2p-relay.md`）。内核职责仅是把「直连不可达」如实上报，并提供可插拔的传输/中继能力接口。

**本次修复验证（代码层，已全部生效）**：
- `AddrInUse` 端口冲突修复（6 个拨号点 `allocate_new_port()`）：PC 端 AddrInUse 由 42 次归零，主动拨号恢复正常（错误变为真实网络 Timeout）；
- 编译时间戳注入（`core/build.rs` 生成 `SPARK_BUILD_TIME`，P2P 启动打印 `[p2p] node build_time=... peer_id=...`）：联调时一眼确认跑的是否新代码，解决「缓存导致旧代码在跑」的反复误判；
- 地址排序（公网 IPv6 优先）：手机首个拨号目标即公网 IPv6，不再先拨回环/私网；
- 遗留：Android ws 过滤（`filter_dial_candidate`）在 `build_dial_targets`/`merge_neighbor_addresses` 两条路径生效，但仍有 `/ws` 地址经其他路径（DHT/identify 直喂 swarm）被拨出报 `MultiaddrNotSupported`，需后续排查第三条注入路径。

**联调踩坑记录（供后人）**：
- `tauri dev` 对 path 依赖的 spark-core 缓存判断不可靠，改动后常不重编（`Finished in 0.9s` 即未重编）。可靠做法：手动 `cargo build` 后直接跑二进制，或删 `target/debug/deps/libspark_core-*` 强制重编。**build_time 时间戳是根治此困惑的手段**。
- Android 打包 `./gradlew assembleArm64Debug -x rustBuildArm64Debug` 会跳过 .so 复制，APK 时间戳不更新但内容可能已变——用 `unzip -p apk lib/arm64-v8a/libspark_app_lib.so | md5` 对比验证。
