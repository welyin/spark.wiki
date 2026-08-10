# p2p-known-issues

## 17. 常量速查

| 参数 | 值 | 位置 |
|---|---|---|
| Kad 协议名 | `/spark/kad/1.0.0` | §13.1 |
| DhtMode 档位 / 默认 | Off / Client / Server；默认 Server | §13.1 |
| DHT 记录 TTL / 周期重发 | 8 h / 4 h（挂 60s keepalive tick 计数） | §13.2 |
| DHT 路由表健康区间（DHT_MIN_PEERS） | 5–10，低于 5 重试 bootstrap | §13.1 |
| 节点存在记录 key | `sha256("spark:node:" + peerId)` | §13.2 |
| node-challenge 协议名 | `/spark/node-challenge/1.0.0` | §14 |
| node-challenge nonce / 新鲜窗口 / 响应侧限流 | 16B→32hex / ±10 min / 30 s | §14 |
| node-challenge 读超时（响应侧 / 请求侧） | 3000 ms / 4000 ms | §14.1 |
| 组织私有 DHT key | `sha256hex(orgSecret + ":members")` | §15 |
| 组织地址记录 DHT key / gossip 承载 | `sha256(orgPublicKey)` / `spark-overlay` 信封 `type='org-address'` | §16 |
| 组织地址本地缓存键前缀 | `p2p:org-address:` | §16 |


## 18. 已知不一致与实现坑（Rust 对齐必读）

1. **信封验签是"自证式"**：公钥取自消息自身，密钥每次进程启动临时生成。签名不绑定任何身份，
   只起完整性/反垃圾作用。不要把 pubKey 与 rootId/libp2p peerId 做任何关联假设
2. **org-sync-state 两种形状共存**（org-share-sync.ts:393、396、439、464 vs org-pull-sync.ts:288）：
   share 路径把 `{versions, sections, lastSyncedAt}` 外壳当 versions 写入；
   由此 share 路径的 stale 检查（:396，`isOrganizationSyncStale(previousState.versions, snapshot.sync)`）
   传入的 incoming 是外壳对象，`summaryVersion` 等字段全为 undefined，四个比较恒 false →
   **只要存在历史 sync-state，后续对该 peer 的 org-share 推送恒被 "skip stale sync" 跳过**；
   且 overview 的 coversCurrent 对污染记录恒为 true（见 [org-sync](org-sync) §12.3 的影响）
3. **org-share 推送与 org-pull 响应的 organization 线形不同**：推送发的是**原始 OrganizationRecord**
   （service 传入的记录带 `sync` 字段，org-share-sync.ts:393 原样上线），pull 响应发的是
   `normalizeIncomingSnapshot` **重建的快照**（org-pull-sync.ts:232）。接收方两种都能吃
   （normalizeIncomingSnapshot 按有无 `summary` 分派），Rust 必须同时接受两种形状
4. **history-response 无生产方**：当前代码只有入站处理；`history-request` 类型不存在
5. pubsub 上 **org-share/org-share-ack 不强制签名**（只有 update/delete/history-response 强制）；
   但任何类型只要带了 pubKey+signature 就必须验签通过，否则丢弃
6. 直连读帧是"**第一个非空帧即返回**"，不是读到 EOF；响应方写完即关闭写侧（send 模式）。
   实现时不要在响应侧等待请求方半关闭
7. 版本探测协议请求方**不写请求体**，响应方连接打开即写；读超时 2500ms 与其余协议（3000/4000ms）不同
8. org-recovery 冷却计时是**全局单值**（lastRecoveryQueryAt），多组织失联时一轮最多查 3 个组织
9. announce 时间戳校验用 `Math.abs`：未来 10 分钟内的公告同样接受（claim 同口径；邀请码只查过去 24h，
   **未来 createdAt 不设上限**，invite.ts:76-79）
10. gossipsub 配置 `floodPublish: true` + `allowPublishToZeroTopicPeers: true` + `emitSelf: false`：
    发布不依赖 mesh，零订阅主题也发；本机收不到自己的发布
11. 【互通验证记录 2026-07（阶段②收官）】TS↔Rust 真实互通实验
    （desktop `npm run p2p:lab -- interop`；Rust 例程 `code/core/examples/lab_node.rs`，
    stdio JSON 行驱动）四场景全过：A 互连（multistream-select 协商出 `/yamux/1.0.0`）+
    gossipsub topic 互见 + 版本探测双向；B 双向签名 update（Rust 验 TS 的 PEM、
    TS 验 Rust 的 SPKI DER base64）且两侧落库回调触发；C node-announce 双向验签 verified 入池；
    D peer-exchange 双向请求响应并入池。实验发现的真实线级不一致仅版本协议一处
    （见 §6 记录，修 Rust 侧）；muxer 与公钥线形差异按迁移桥接破例收口（见 §1.1、§3.3 记录），
    TS 其余协议面未动
