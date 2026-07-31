# P2P 消息与协议规格（p2p）

> 来源：反向提取自 `desktop/src/main/p2p/`（p2p-node / pubsub-message-handler / node-announce /
> peer-exchange / org-recovery / org-share-sync / org-pull-sync / overlay-peer-store /
> peer-activity-store / stream-utils / peer-targets / constants）与 `desktop/src/main/db/collection.ts`。
> Rust 实现必须逐字节对齐签名/哈希输入构造；行号对应 TS 源码，便于复核。
> 组织层语义（邀请码、nodeInfoClaim、K 副本口径）见 [org.md](org)。

## 1. 网络栈与监听

### 1.1 libp2p 装配（p2p-node.ts:640-677）

- transport：`webSockets()`、`circuitRelayTransport()`（v2 中继传输）
- streamMuxer：`mplex({ disconnectThreshold: 100 })`（默认 5 被显式调高到 100）+ `yamux()`
  - 【互通验证记录 2026-07】Rust 内核仅有 yamux（rust-libp2p 已弃 mplex）。TS 侧按迁移桥接破例
    在 mplex 之后追加 yamux：拨号方按序提议，TS↔TS 仍优先 mplex，TS↔Rust 经 multistream-select
    落到 `/yamux/1.0.0`。已验证：lab interop 场景 A 连接 `multiplexer='/yamux/1.0.0'`，
    TS↔TS 既有 lab 场景（overlay/invite/recovery）无回归
- connectionEncrypter：`noise()`
- peerDiscovery：`mdns()`
- services：`identify()`、`autoNAT()`、`uPnPNAT()`、`dcutr()`、
  `circuitRelayServer({ reservations: { maxReservations: 15, defaultDurationLimit: 2*60*60*1000, defaultDataLimit: 256*1024*1024 } })`、
  `gossipsub({ emitSelf: false, allowPublishToZeroTopicPeers: true, floodPublish: true })`

### 1.2 监听地址与端口（p2p-node.ts:631-702、listen-port.ts、constants.ts:20-25）

- 监听 multiaddr：`/ip4/0.0.0.0/tcp/<port>/ws`；OS 支持 IPv6 时追加 `/ip6/::/tcp/<port>/ws`（双栈同端口）；
  双栈绑定失败时回退 IPv4 单栈重建节点
- 默认首选端口 `15002`（`P2P_DEFAULT_LISTEN_WS_PORT`）；持久化键 `p2p:listen:wsPort`（值是十进制字符串）
- 端口选择：从首选端口起向后扫描最多 50 个（`pickListenPort`，listen-port.ts:63-82），
  可用性以"能绑定 0.0.0.0（且 IPv6 模式下能绑定 ::）"判定；全部占用时退化为 0（OS 分配临时端口）
- 实际绑定端口从 `getMultiaddrs()` 里用正则 `/\/tcp\/(\d+)\/ws(?:\/|$)/` 解析并写回 `p2p:listen:wsPort`

### 1.3 libp2p 节点身份（identity-store.ts:13-28、constants.ts:14）

- Ed25519 keypair（`@libp2p/crypto` `generateKeyPair('Ed25519')`）
- 持久化：LevelDB 键 `p2p:identity:privateKey`，值 = `privateKeyToProtobuf(privateKey)` 的 **base64**；
  读取失败即重新生成并写回。PeerId 由该公钥派生，重启稳定
- node-announce 签名用的就是这把密钥（见 §5）

## 2. 主题（topic）命名

| 主题 | 用途 | 来源 |
|---|---|---|
| `spark-sync` | 业务数据与组织同步（update/delete/history-response/org-share/org-share-ack，以及插件经 IPC 的自定义广播） | p2p-node.ts:770、org-share-sync.ts:390 |
| `spark-overlay` | 覆盖网控制面：node-announce，以及组织地址记录（org-address 信封，§16） | constants.ts:76、p2p-node.ts:775 |

两个主题在节点启动时均订阅（p2p-node.ts:771-776）。入站按 topic 分流：
`spark-overlay` 中线形为 §3 信封且 `type='org-address'` 的消息 → 组织地址记录校验链（§16），
其余 → NodeAnnounceService；其余主题 → 统一 pubsub 消息处理器（p2p-node.ts:795-802）。

## 3. pubsub 信封（P2PMessageBody）与签名

### 3.1 信封字段（p2p/types.ts:7-24）

```
version:  string                      // 固定 "1"
type:     string                      // 'update' | 'delete' | 'history-response' | 'org-share' | 'org-share-ack' | 'org-address'（§16） | 插件自定义
domain:   string                      // 业务域；org-share/org-share-ack 固定 'system'
collection?: string
id?:      string
payload:  any                         // delete 时为 null
meta?:    { vv: Record<string,number>, ts: number, nodeId?: string, tombstone?: boolean }
schema?:  { syncStrategy: 'append-only'|'lww', governance?: boolean, enableEvidence?: boolean }
evidenceHeadHash?: string | null      // sha256 hex 或 null（恒存在，见下）
timestamp: number                     // Date.now()，毫秒
pubKey?:  string                      // SPKI PEM（"-----BEGIN PUBLIC KEY-----\n..."）
signature?: string                    // base64
```

### 3.2 发送侧构造（p2p-node.ts:843-857 `broadcast`）

1. 组信封：`envelope = { version:'1', ...body, evidenceHeadHash: await getEvidenceHeadHash(db), timestamp: Date.now() }`
   - `evidenceHeadHash` 键**总是存在**（无存证头时为 `null`，序列化为 `"evidenceHeadHash":null`）
2. `envelope.pubKey = this.publicKeyPem`
3. `envelope.signature = signEnvelope(envelope)`
4. 发布字节 = `Buffer.from(JSON.stringify(envelope))`（紧凑 JSON，无空格）

`update` 发送方：db/collection.ts:227-235；`delete`：db/collection.ts:284-292（payload=null）。
meta 由 `generateUpdatedMeta` 生成（db/sync.ts:38-46）：`vv[nodeId] += 1`、`ts = Date.now()`，nodeId = 本机 PeerId 字符串。

### 3.3 签名算法与验签输入构造（p2p-node.ts:950-969）

- 算法：**Ed25519（PureEd25519，无预哈希）**。Node `crypto.sign(null, data, key)` / `crypto.verify(null, ...)`
- 签名密钥：**每次 P2PNode 构造时 `crypto.generateKeyPairSync('ed25519')` 临时生成，不持久化**（p2p-node.ts:105-108）。
  既不是 root 身份，也不是域身份，也不是 libp2p 节点密钥
- `pubKey` = 该临时公钥的 **SPKI PEM** 字符串
  - 【互通验证记录 2026-07】Rust 内核的上线形态是同一 SPKI DER 的 **base64**（无 PEM 头尾，
    DER = 12 字节 Ed25519 SPKI 前缀 `302a300506032b6570032100` + 32 字节原始公钥）。
    TS 验签侧按桥接破例扩展为 PEM / DER base64 双形态（p2p-node.ts `createEnvelopeVerifyKey`）；
    Rust 验签侧本就兼容 PEM/DER/raw32。已验证：lab interop 场景 B 双向签名 update 验签通过
- 签名输出：64 字节签名的 **base64**（标准字母表，含 padding）
- **签名输入字节** = `JSON.stringify({ ...envelope, signature: undefined })` 的 UTF-8：
  - 即整个信封去掉 `signature` 字段后的紧凑 JSON
  - **键序 = 对象插入序**：`version` → body 各键（按调用方书写顺序；`update` 为
    `type, domain, collection, id, payload, meta, schema`；`org-share`/`org-share-ack` 为 `type, domain, payload`）
    → `evidenceHeadHash` → `timestamp` → `pubKey`
  - 值为 `undefined` 的键被 JSON.stringify 丢弃；嵌套对象（payload/meta）按其自身插入序递归序列化
- **验签输入**（p2p-node.ts:958-969）：对**接收到的 JSON 文本** `JSON.parse` 后做同样变换
  （`{...parsed, signature: undefined}` 再 stringify）。`JSON.parse` 保留 wire 上的键序，
  因此验签字节 = 接收文本移除 `signature` 成员后的结果（键序不变）
- 验签公钥 = 消息内嵌的 `pubKey` 字段（`crypto.createPublicKey(pem)`）——**自证式，无身份绑定**：
  该签名只提供完整性/反垃圾门槛，不证明任何 rootId/域身份。Rust 侧不得把它当身份凭证
- 数字按 JS Number→JSON 规则序列化（毫秒时间戳为整数，无小数点）

### 3.4 入站处理与强制签名规则（pubsub-message-handler.ts:49-138）

处理顺序（全部在 JSON.parse 之后）：

1. 若消息**携带** `pubKey` 且 `signature`：必须验签通过，否则丢弃（所有类型一视同仁，:57-64）
2. `update` / `delete` / `history-response` 三类**强制要求签名**；未携带签名直接丢弃（:68-72）。
   其余类型（org-share、org-share-ack、插件自定义）不强制签名
3. `update`/`delete`：要求 `domain/collection/id/meta` 齐备（payload 缺省归一为 null），
   调 `applyRemoteUpdate` 落库；若带 `evidenceHeadHash` 且与本地存证头不一致，仅告警不丢弃（:74-90）
4. `history-response`：同样落库（meta 缺省归一 null）。**注意：当前代码库没有任何 history-response
   的发送方，也不存在 history-request 消息类型**——该分支仅为入站兼容保留（:92-101）
5. `org-share`：交 OrgShareSyncService.applyIncomingOrgShare（见 [org.md](org) §8）；接受且有 syncId 时
   经 `broadcast('spark-sync', { type:'org-share-ack', domain:'system', payload: ackPayload })` 回发 ack（:103-118）
6. `org-share-ack`：按 `payload.syncId` 唤醒发送方等待器（只匹配 syncId，不校验 receiverRootId，:120-132）

### 3.5 org-share / org-share-ack 的 pubsub payload

- org-share（org-share-sync.ts:423-433）：
  ```
  payload = {
    targetRootId: string,           // 64 hex
    syncId: string,                 // 12 字节随机 → 24 hex（org-share-sync.ts:391）
    organization: <组织记录或快照，两种线形并存，见 [org.md](org) §4.5>,
    pluginDocs: PluginDocSyncItem[], // 见 [org.md](org) §11
    nodeInfo: { peerId?: string, addresses: string[] }   // 目标节点地址回显
  }
  ```
- org-share-ack（org-share-sync.ts:243-251）：
  `payload = { syncId, orgId, targetRootId, receiverRootId }`

## 4. 直连协议通用约定（stream-utils.ts）

- 六个直连协议（§6 version、§7 peer-exchange、§8 org-recovery、§9 org-share、§14 node-challenge、§19 dm）均为"写一帧 JSON → 读一帧 JSON"的 request-response：
  - 写：`writeStringToStream`（stream-utils.ts:101-132）——整段 UTF-8 JSON 作为**单帧**写入
    （sink 模式 yield 一次；send 模式 send 后按需 onDrain 并 close）
  - 读：`readStreamAsString`（stream-utils.ts:66-99）——**读第一个非空帧即返回**，不读到 EOF；
    帧文本剔除 `\u0000` 并 trim 后为空则继续等下一帧，直到超时
  - 应用层无长度前缀、无分隔符；帧边界由 mplex/ws 承载保证
- 解析失败一律返回 null 并告警（`parseJsonSafely`），不抛异常

## 5. node-announce（spark-overlay 主题，node-announce.ts）

### 5.1 消息格式（node-announce.ts:25-32）

```json
{
  "type": "spark-node-announce",
  "version": 1,
  "peerId": "<libp2p peerId 字符串>",
  "addresses": ["<multiaddr 字符串>", ...],
  "timestamp": 1720000000000,
  "signature": "<base64>"
}
```

### 5.2 签名（node-announce.ts:35-43、90-105）

- **待签名载荷**（`buildNodeAnnouncePayload`）= 固定键序的紧凑 JSON：
  `{"type":...,"version":...,"peerId":...,"addresses":...,"timestamp":...}`（不含 signature）
- 密钥：本机 **libp2p Ed25519 私钥**（§1.3 持久化那把）。优先 `nacl.sign.detached(utf8(payload), rawSecretKey)`，
  退回 `privateKey.sign(...)`——Ed25519 确定性签名，两者逐字节一致
- 输出：64 字节签名的 **base64**；整条消息为 `{...unsigned, signature}` 的紧凑 JSON 发布到 `spark-overlay`
- 验签（node-announce.ts:185-216）：从 `peerId` 字符串解析出内嵌的 Ed25519 原始公钥
  （`peerIdFromString(...).publicKey.raw`，须 32 字节），tweetnacl detached verify；
  签名 base64 解码后须恰为 64 字节

### 5.3 接收侧校验链（node-announce.ts:116-162）

按序全部通过才入池，任一失败静默丢弃：

1. JSON 可解析且结构匹配（type/version/字段类型）
2. 时间戳新鲜度：`|now - timestamp| ≤ 10 min`（`NODE_ANNOUNCE_MAX_AGE_MS`，constants.ts:100；未来 10 分钟内也算新鲜）
3. 地址数 1–20（`MAX_ANNOUNCE_ADDRESSES=20`），单地址长度 1–512（`MAX_ANNOUNCE_ADDRESS_LENGTH=512`）（:21-23）
4. 非本机 peerId
5. 限流：同一 peerId 距上次接受 ≥ 60s；若携带邻居池中**未知的新地址**则放宽到 ≥ 5s
   （constants.ts:88-95；判定依据 OverlayPeerStore 中已存地址，node-announce.ts:169-182）
6. 验签通过
7. `overlayPeers.remember(peerId, addresses, 'announce', verified=true)` 入池

### 5.4 发送节奏

- 周期：每 5 min（`NODE_ANNOUNCE_INTERVAL_MS`，constants.ts:81），由 keepalive tick 内 `announceIfDue` 触发（p2p-node.ts:341-353）
- 地址变化（`self:peer:update` 事件：UPnP 映射、relay 预约、前缀轮换）立即补发一次（p2p-node.ts:779-785）
- 发布内容 = 当前 `getMultiaddrs()` 全部地址（含 /p2p-circuit 预约地址），过滤空串与超长后截断到 20 条；无地址则不发

## 6. 直连协议 `/spark/version/1.0.0`

- 常量 `DIRECT_VERSION_PROTOCOL`（constants.ts:9）
- 响应侧（p2p-node.ts:748-756）：连接打开后**立即写入**一帧：
  `{"type":"peer-version","appVersion":<string>,"nodeId":<本机 peerId>,"timestamp":<ms>}`
- 请求侧（p2p-node.ts:188-219）：`dialProtocol` 后**不写任何内容**，直接读一帧（超时 2500ms）；
  取 `appVersion` 上报。每次 peer:connect 与 connectPeer 成功后触发，in-flight 去重
- 【互通验证记录 2026-07】Rust 初版以 request-response 行为承载本协议：请求方发**空请求帧**，
  响应侧须先读到请求 EOF 才回帧。该实现 Rust→TS 方向可用（TS 响应侧不读请求、开流即写），
  但 TS→Rust 方向必败：TS 请求方不写字也不半关闭，Rust 入站 `read_request` 等 EOF 直至
  2500ms 超时重置子流（TS 侧报 `StreamResetError`）。判定 TS 为规格基准，**修 Rust 侧**：
  version 协议改用专用 `VersionFrameCodec`（code/core/src/p2p/behaviour.rs），
  `read_request` 不读字节立即返回空串 → 响应侧子流打开即写版本帧，与 TS 语义一致；
  Rust 请求方仍写空帧（0 字节）以保持 request-response 框架形状。lab interop 场景 A3
  双向版本探测通过，Rust↔Rust loopback 测试无回归

## 7. 直连协议 `/spark/peer-exchange/1.0.0`（peer-exchange.ts）

- 常量 `DIRECT_PEER_EXCHANGE_PROTOCOL`（constants.ts:55）
- 请求（peer-exchange.ts:88）：`{"type":"peer-exchange-request","want":<int>}`
  - want 缺省/非法 → 16；上限 16（`PEER_EXCHANGE_MAX`，constants.ts:60）
- 响应：`{"ok":bool,"type":"peer-exchange-response","peers":[{"peerId":string,"addresses":string[],"lastSeenAt":ms}], "reason"?:string}`
  - 非 `peer-exchange-request` 或限流时 `ok:false`（限流附 `reason:"rate-limited"`）
- 响应侧规则（:30-64、139-160）：
  - 读请求超时 3000ms
  - 同一请求方服务间隔 ≥ 60s（`PEER_EXCHANGE_MIN_INTERVAL_MS`，constants.ts:70）
  - 抽样：排除请求方、排除 `lastSeenAt` 早于 14 天（`PEER_EXCHANGE_MAX_AGE_MS`，constants.ts:65）的条目；
    verified 优先、其余按 lastSeenAt 降序；取前 want 条
- 请求侧规则（:70-118）：仅向**已连接**邻居发起；读响应超时 4000ms；
  每条样本取 ≤16 条处理，跳过自 peerId 与应答方 peerId，地址过滤空串后截 20 条；
  一律 `remember(..., 'exchange', verified=false)` 入池（未验证线索）
- 发起节奏：keepalive 每 tick 轮选一个已连接邻居交换一次（游标轮转，p2p-node.ts:356-370）

## 8. 直连协议 `/spark/org-recovery/1.0.0`（org-recovery.ts）

### 8.1 恢复 token（org-recovery.ts:33-41、constants.ts:110）

```
timeBucket = floor(nowMs / 600000)                      // 10 分钟桶，十进制整数（JS number → string，无前导零）
token      = sha256hex(`${orgId}:${recoverySecret}:${timeBucket}`)
```

- 输入字节 = 上述**冒号拼接**字符串的 UTF-8（注意分隔符是 `:`，orgId 形如 `org_<16hex>`，recoverySecret 为 64 hex）
- 输出：sha256 的 **hex**（64 字符小写）
- 有效 token 集合 = 当前桶 + 上一桶两个 token（消除桶边界漏配）；发起查询时用当前桶 token

### 8.2 消息格式

- 请求（org-recovery.ts:143）：`{"type":"org-recovery-query","token":<64hex>,"ttl":<int>,"want":<int>}`
- 响应：`{"ok":bool,"type":"org-recovery-response","peers":[{"peerId"?:string,"addresses":string[]}], "reason"?:string}`

### 8.3 响应侧（org-recovery.ts:59-116）

1. 读请求超时 3000ms；type/token 校验（token 必须匹配 `^[0-9a-f]{64}$`），不符回 `ok:false`
2. 同一请求方服务间隔 ≥ 30s（`RECOVERY_QUERY_MIN_INTERVAL_MS`，constants.ts:135），命中回 `ok:false, reason:"rate-limited"`
3. want 归一：缺省/非法 → 8，上限 8（`RECOVERY_QUERY_WANT`，constants.ts:130）
4. 命中：遍历本机恢复视图（当前身份为成员的组织，见 [org.md](org) §10），
   token ∈ activeRecoveryTokens 即返回该组织 `memberNodeInfos` 前 want 条（仅含有地址的成员）
5. 未命中且 `min(max(0,ttl), RECOVERY_TTL=2) > 0`：向**除请求方外**的已连接邻居取前 2 个，
   以 `ttl-1` 转发查询，结果按 peerId 去重合并地址后截断到 want；ttl≤0 回空

### 8.4 请求侧（org-recovery.ts:119-159、p2p-node.ts:453-504）

- 触发条件（keepalive 内）：组织"全员不可达"连续 3 个 tick（`RECOVERY_TRIGGER_CONSECUTIVE_TICKS`，constants.ts:125），
  且距上轮查询 ≥ 10 min（`RECOVERY_COOLDOWN_MS`，constants.ts:120；**冷却为全局单值，非每组织**）
- 每轮：恢复视图前 3 个组织 × 已连接邻居前 3 个，ttl=2、want=8；读响应超时 3000ms
- 候选过滤：peerId 或地址须存在，地址滤空截 20；合并后最多取 16（`RECOVERY_QUERY_WANT*2`）；
  每轮最多拨号 4 个候选；命中只拨号，**不写组织成员表**（组织校验仍走 pull/claim 链路）

## 9. 直连协议 `/spark/org-share/1.0.0`（org-share-sync.ts / org-pull-sync.ts）

同一协议承载三类请求（按 `type` 分派，org-share-sync.ts:281-290）。

### 9.1 org-share（推送组织快照）

- 请求：`{"type":"org-share","payload":<§3.5 的 org-share payload>}`
- 成功响应：`{"ok":true,"syncId":...,"orgId":...,"receiverRootId":...}`
- 失败响应：`{"ok":false,"reason":<string>}`（含 'empty or invalid json' / 'invalid type' / 'not accepted' / 异常文本）
- 响应侧读超时 4000ms；接收语义（targetRootId 匹配、成员包含校验、合并落库）见 [org.md](org) §8
- 请求侧 `tryDirectOrgShare`（org-share-sync.ts:320-382）：逐个拨号目标地址（buildDialTargets），
  读响应超时 4000ms；`ok && syncId 匹配` 即视为送达（等价于收到 ack），随后写 org-sync-state（§11）

### 9.2 org-pull-list（列出对请求方可见的组织）

- 请求（org-pull-sync.ts:26-33）：
  ```json
  {"type":"org-pull-list","payload":{"requesterRootId":"<64hex>","requesterPeerId":"<可省>","nodeInfoClaim":<可省>}}
  ```
- 响应：`{"ok":bool,"type":"org-pull-list-response","organizations":[{"orgId":string,"sync":<versions>}],"reason"?:string}`
  - 缺 requesterRootId → `ok:false, reason:"missing-requester-root"`
  - 仅列出通过成员校验的组织（见 [org.md](org) §9.2），`sync` 为该组织 `record.sync.versions`
- **nodeInfoClaim 处理顺序**（org-pull-sync.ts:162-198）：先判定 requesterRootId 是否为本地任一组织成员，
  是才处理 claim（claim 可能 bump 版本），处理后**重新读取全部组织记录**再生成响应列表

### 9.3 org-pull-org（拉取单个组织）

- 请求：`{"type":"org-pull-org","payload":{"requesterRootId":...,"requesterPeerId"?:...,"orgId":...}}`
- 响应：`{"ok":bool,"type":"org-pull-org-response","orgId":...,"status"?:'member'|'removed',"organization"?:<快照>,"pluginDocs"?:[...],"reason"?:string}`
  - 组织不存在 → `ok:true, status:'removed', reason:'org-not-found'`
  - 成员校验失败 → `ok:true, status:'removed', reason:'not-member'|'peer-mismatch'`（**与真删除不可区分**，见 [org.md](org) §9.4）
  - 成功 → `status:'member'` + `normalizeIncomingSnapshot(record)` 重建的快照 + pluginDocs
- 请求侧读响应超时 4000ms，逐个地址尝试直到拿到可解析响应（org-pull-sync.ts:243-272）

## 10. 邻居记录

### 10.1 覆盖网邻居池 OverlayPeerRecord（overlay-peer-store.ts:20-29）

存储键 `p2p:overlay:peer:<peerId>`（constants.ts:35），值 JSON：

```
{ peerId, addresses: string[], firstSeenAt: ms, lastSeenAt: ms,
  source: 'connect'|'exchange'|'announce'|'org'|'mdns',
  verified: boolean,                 // announce 验签通过即 true；只升不降（sticky）
  lastDialResult?: 'success'|'failure' }
```

- 合并规则（:84-108）：按 peerId 合并地址（去重、trim、滤空，每 peer 截 20 条 `MAX_ADDRESSES_PER_PEER`）；
  每次 remember 刷新 lastSeenAt；firstSeenAt 保留首值
- 容量 200（`OVERLAY_POOL_MAX`，constants.ts:40）；超限淘汰：未验证者优先淘汰（同组内最久未见先走），
  全部已验证时才淘汰最久未见的验证条目；拨号失败不触发淘汰（:162-180）
- 拨号抽样（:145-156）：排除给定 peerId 集，verified 优先、其余按 lastSeenAt 降序
- 覆盖网拨号目标：活跃连接 < 4（`OVERLAY_DIAL_TARGET`）时补拨，每 tick 预算 2 次
  （`OVERLAY_TICK_DIAL_BUDGET`，constants.ts:45-50；p2p-node.ts:301-338）

### 10.2 节点活跃度 PeerActivityRecord（p2p/types.ts:60-73、peer-activity-store.ts）

存储键 `p2p:peer:record:<peerId>`（constants.ts:30），值 JSON：

```
{ peerId, addresses: string[],
  firstSeenAt, lastSeenAt, lastConnectedAt: ms|null, lastDisconnectedAt: ms|null,
  successCount, failureCount, consecutiveFailureCount?: number,
  cumulativeConnectedMs, currentSessionConnectedAt?: ms, lastError?: string }
```

- `rememberNodeInfo(result)`：'seen' 仅刷地址与 lastSeenAt；'success' 累计 successCount、
  置 lastConnectedAt、清零 consecutiveFailureCount；'failure' 累计 failureCount、
  consecutiveFailureCount+1（旧数据缺省时的基线：successCount==0 ? failureCount : 0）、记录 lastError
- 清除（:17、131-142）：`consecutiveFailureCount ≥ 10` 且"完全不活跃"
  （successCount==0 && cumulativeConnectedMs==0 && 无当前会话 && lastConnectedAt==null）时整条删除
- 连接结算：markConnected 记 currentSessionConnectedAt（幂等）；markDisconnected 把会话时长累入
  cumulativeConnectedMs 并置 lastDisconnectedAt
- **打分公式**（computePriority，:201-204）：
  ```
  priority = cumulativeConnectedMs + successCount*60000 - failureCount*30000 - max(0, now - lastSeenAt)
  ```
  无记录的候选按 `Number.MIN_SAFE_INTEGER` 处理（排最后）
- 到期清理：lastSeenAt 超 90 天删除（data-management/constants.ts:14、cleanup.ts:65-77）

## 11. org-sync-state 记账（org-share-sync.ts:31-34、63-86）

- 存储键 `p2p:org-sync-state:<peerId>:<orgId>`（constants.ts:146），值 JSON：
  `{ "versions": {summaryVersion,membersVersion,memberDetailsVersion,transactionsVersion}, "lastSyncedAt": ms }`
- 写入时机：
  1. org-share 直连送达确认后（org-share-sync.ts:439）
  2. org-share pubsub 收到 ack 后（org-share-sync.ts:464）
  3. org-pull 成功拉取某组织后（org-pull-sync.ts:279-296，经 onSyncState 回调）
- 到期清理：lastSyncedAt 超 90 天删除（data-management/constants.ts:17、cleanup.ts:80-92）
- ⚠️ **形状污染（已知不一致，详见 §18.2）**：路径 1/2 写入的 `versions` 实际是
  `{versions, sections, lastSyncedAt}` 外壳对象，路径 3 写入的才是规范 versions；两种形状共存于同一键前缀下

## 12. keepalive 与拨号候选

- 保活周期 60s（`ORG_KEEPALIVE_INTERVAL_MS`，bootstrap.ts:21），tick = `maintainOrganizationNetwork`（p2p-node.ts:379-445）：
  1. 覆盖网维护（§10.1 拨号目标 + §7 peer-exchange + §5.4 周期通告）
  2. 组织候选拨号：按活跃度打分排序，每 tick 最多新拨 3 个
  3. 反熵拉取：从最多 2 个已连接候选执行 org-pull（捎带自签 nodeInfoClaim）
  4. 管理员补副本（见 [org.md](org) §12）
  5. org-recovery 触发判定（§8.4）
- 登录引导 `bootstrapOrganizationNetworkOnLogin`（p2p-node.ts:252-293，由解锁 IPC 触发 ipc/identity.ts:22）：
  先覆盖网维护，再按打分遍历全部组织候选：连接 → org-pull（捎带 nodeInfoClaim）
- 拨号目标构造（peer-targets.ts:46-60）：原始地址 + （地址无 `/p2p/` 段且已知 peerId 时）自动补
  `<addr>/p2p/<peerId>` 候选；peerId 可从地址尾段 `/\/p2p\/([^/]+)$/` 反解（:23-37）

## 13. 公共 DHT（Kademlia）承载约定

> 本节所述 DHT 三件套**已实现并验证**（见 [development_plan](development_plan)）；原「先行规格（实施计划 Phase 1–3，尚无线上实现）」标注作废。
> 常量落在 `code/core/src/p2p/constants.rs`。

### 13.1 Kad 挂载与 DhtMode

- Kademlia 协议名 `/spark/kad/1.0.0`（`KAD_PROTOCOL_NAME`）
- `SparkBehaviour`（code/core/src/p2p/behaviour.rs）挂 `Toggle<kad::Behaviour<kad::store::MemoryStore>>`：
  内存存储 + 本地周期重发，不接 sled；记录都带 TTL（§13.2），到期淘汰
- `DhtMode` 三档（`BehaviourOptions.dht_mode`，默认 **Server**）：

  | 档位 | 行为 |
  |---|---|
  | `Off` | 不挂 kad behaviour（隐私开关「完全私有」） |
  | `Client` | 挂载但 `set_mode(Client)`：可发起查询，不响应入站查询、不提供记录存储（移动端预留） |
  | `Server` | 全量：参与路由、存记录、响应查询（默认） |
- bootstrap：`OverlayPeerStore` 现有条目 + 启动时已知节点 `kad.add_address`，随后 `kad.bootstrap()`；
  路由表可用节点数低于 5 时重试 bootstrap，目标维持 5–10（`DHT_MIN_PEERS`）
- Kad 与邻居池双写并存：Kad 路由表自动维护，`OverlayPeerStore` 照旧；DHT 发现的节点经三层确认
  （§13.3）后按 `source=Exchange` 同款**未验证口径**入池（`verified=false`），不改现有信任边界（§10.1）

### 13.2 节点存在记录（公共 DHT 节点发现）

- key = `H("spark:node:" + peerId)` = sha256(`"spark:node:" + peerId` 拼接字符串的 UTF-8)；
  文档与日志中记作小写 hex
- 记录内容 = §5.1 node-announce 签名报文的完整紧凑 JSON 字节（含 `signature`；
  复用 `sign_node_announce`，code/core/src/p2p/announce.rs）；字段、签名与验签口径同 §5.1–§5.3
- 记录 TTL 8h（`DHT_RECORD_TTL_MS = 8*60*60*1000`）；周期重发 `DHT_REPUBLISH_INTERVAL_MS = 4h`
  （取 TTL 之半），挂 60s keepalive tick 计数触发（§12），不另起定时器；地址变化即时补发同 §5.4

### 13.3 三层身份确认（DHT 查询命中后）

按序全部通过才入池，任一失败静默丢弃：

1. **记录签名与 PeerId 匹配**：按 §5.2/§5.3 校验记录内嵌的 node-announce 报文——从 `peerId`
   字符串提取内嵌 Ed25519 公钥（`public_key_from_peer_id_str`，announce.rs）验签通过
2. **identify 协议识别**：与该 peer 的 identify 交换中 protocols 列表含 `/spark/` 前缀协议即判定
   Spark 节点；identify 协议串本身不改（现为 `/ipfs/id/1.0.0`，对齐 JS，无需改动即满足语义）
3. **challenge-response**：向候选发起 `/spark/node-challenge/1.0.0`（§14），回执验签通过且
   回执 `peerId` 与连接对端一致

通过后 `overlayPeers.remember(peerId, addresses, 'exchange', verified=false)` 入池（§10.1）。

### 13.4 限流与存储配额节制

与 peer-exchange（§7）/ org-recovery（§8）同一节制哲学：

- 存储：MemoryStore 有界内存配额，记录 TTL 到期淘汰，不持久化、不接 sled
- 写入：仅发布本机节点存在记录与本机网关职责内记录（§15/§16）；周期重发统一挂 keepalive
  tick 计数，不另起定时器
- 查询：对同一目标的重复查询按既有口径限流（参照 `PEER_EXCHANGE_MIN_INTERVAL_MS` 60s /
  `RECOVERY_QUERY_MIN_INTERVAL_MS` 30s 的同一请求方最小间隔模式）
- 结果：DHT 线索一律未验证入池，与 exchange/recovery 候选同口径；邻居池容量、拨号预算
  与淘汰规则不变（§10.1）

## 14. 直连协议 `/spark/node-challenge/1.0.0`

轻量 challenge-response：请求方发 nonce，响应方用本机 libp2p 私钥签回执，
证明"对端确实持有该 peerId 对应的私钥"（§13.3 第 ③ 层）。

### 14.1 消息格式

- 请求：
  ```json
  {
    "type": "spark-node-challenge",
    "nonce": "<16 字节随机 → 32 hex 小写>",
    "timestamp": 1720000000000
  }
  ```
- 响应：
  ```json
  {
    "type": "spark-node-challenge-response",
    "nonce": "<回显请求 nonce>",
    "peerId": "<响应方 libp2p peerId 字符串>",
    "signature": "<base64>"
  }
  ```
- request-response 模式与帧形状同 §4（写一帧 JSON → 读一帧 JSON；单帧、无长度前缀、
  读第一个非空帧即返回；解析失败返回 null 不抛异常）
- 超时对齐既有 rr 协议：响应侧读请求 3000ms、请求侧读响应 4000ms（同 peer-exchange 口径，§7）
- 响应侧限流：同一请求方两次服务的最小间隔 ≥ 30s（对齐 `RECOVERY_QUERY_MIN_INTERVAL_MS` 口径）；
  命中限流直接关闭子流不回帧（请求方按超时处理）

### 14.2 签名

- **待签名载荷** = 固定键序紧凑 JSON（不含 type/peerId/signature）：
  `{"nonce":<请求 nonce 原样>,"timestamp":<请求 timestamp 原样>}`
- 密钥：响应方本机 **libp2p Ed25519 私钥**（§1.3 持久化那把，与 node-announce 同钥）
- 输入字节 = 载荷字符串 UTF-8；输出 = 64 字节签名的 **base64**
- ⚠️ 响应帧**不携带 timestamp**：请求方以本地保存的（nonce, timestamp）重建载荷验签

### 14.3 校验链

响应侧（决定是否为该请求签回执，按序）：

1. 结构：`type == "spark-node-challenge"`；`nonce` 匹配 `^[0-9a-f]{32}$`；`timestamp` 为整数毫秒
2. 新鲜度：`|now - timestamp| ≤ 10 min`（同 `NODE_ANNOUNCE_MAX_AGE_MS` 的 `Math.abs` 口径）
3. 限流（§14.1）

请求侧（验收回执，按序，任一失败视为挑战未通过）：

1. 结构：type/字段形状匹配；`signature` base64 解码后恰 64 字节
2. `nonce` 回显 == 本端发出的请求 nonce
3. `peerId` == 连接层对端 peerId（防代答）
4. 验签：从 `peerId` 提取内嵌 Ed25519 公钥（同 §5.2 口径），对 §14.2 重建载荷做 detached verify

> ⚠️ **回执新鲜度窗口（待议）**：Rust 实现在请求侧验收回执时另加一道
> `|now - timestamp| ≤ 60s`（`CHALLENGE_MAX_AGE_MS`）——远严于响应侧的 ±10min
> 与 node-announce 的 ±10min（§5.3）。该窗口是**有意更严**：回执是一次性临场
> 身份证明，nonce 唯一已防重放，无需宽窗口；代价是与本端时钟偏移 >60s 的节点
> 挑战会失败（校验链报 Stale）。是否放宽至与 announce 同口径待议。

## 15. 组织级私有 DHT（网关代理）

- **key 派生**：`H(orgSecret + ":members")` = sha256(`orgSecret + ":members"` 拼接字符串的 UTF-8)
  （code/core/src/org/recovery.rs 的 sha256hex 模式；orgSecret 见 [org.md](org) §13）
- **网关节点**（[org.md](org) §14 `gateways` 字段指定的成员节点）：检测到本机是某组织网关 →
  在该 key 上 `start_providing` + 周期重发（节奏同 §13.2，挂 keepalive tick 计数）
- **查询响应**：响应成员地址查询时只返回 `{peerId, addresses}` 条目，
  不含 orgId、组织名等任何组织语义
- **查询方**：组织失联触发 RecoveryTrigger（§8.4 口径）后，向已知网关发起该 key 的 provider
  查询；命中结果按未验证提示入邻居池（`verified=false`），组织校验仍走 pull/claim 链路
  （[org.md](org) §9），信任边界不变
- **不可枚举性**：key 由 orgSecret 单向派生——非持密者无法计算 key、无法枚举该组织的
  provider 集合；provider 记录本身不携带组织标识

## 16. 自认证组织地址记录的 DHT 与 gossip 承载

记录线形、签名与五步校验链见 [org.md](org) §16；本节只定承载方式。

- **DHT key** = sha256(orgPublicKey 原始 32 字节)——即 orgAddress 内嵌的哈希本体
  （orgAddress 与该 key 一一对应，[org.md](org) §15）
- **发布**：**公开组织**（org 记录 `isPublic` 标志 + 组织设置开关）的网关节点 `put_record`，
  记录 TTL 8h、周期重发同 §13.2
- **gossip 扩散**：作为 §3 信封载荷随 `spark-overlay` 主题低频发布、随连接捎带：
  - 信封 `type='org-address'`（§3.1 枚举新增）、`domain='system'`、
    `payload` = 组织地址记录线形（[org.md](org) §16）
  - 信封**不强制签名**（§3.4「其余类型」口径）；记录的权威防伪是其自身的组织根密钥签名；
    信封层既有规则不变（携带 pubKey+signature 则必须验签通过，否则丢弃）
  - `spark-overlay` 入站分流见 §2
- **冲突裁决**：同一 orgAddress 的多条有效记录取 `seq` 最大者；`seq` 相同取 `publishedAt` 最新
- **本地缓存**：sled 键前缀 `p2p:org-address:`，尊重记录 `ttl`（过期即失效）；
  解析顺序 = 本地缓存 → gossip 副本 → DHT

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
   且 overview 的 coversCurrent 对污染记录恒为 true（见 [org.md](org) §12.3 的影响）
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

## 19. 直连协议 `/spark/dm/1.0.0`（1:1 消息与好友请求）

应用层 1:1 投递通道：聊天消息、已读回执、撤回通知、好友申请、申请通过与
申请回复、资料同步、组织邀请与邀请应答。
request-response 模式，帧约定同 §4（写一帧 JSON、读一帧 JSON、无长度前缀），
协议读超时 10 s（`DM_READ_TIMEOUT_MS`），命令侧外层超时 15 s（略大于一次完整
逐地址尝试量级：协议 10 s + 拨号余量）。入站按 peer 间隔限流
（`DM_MIN_INTERVAL_MS` = 1 s，命中回 `rate-limited`）：**仅 read、recall、
friend-accept 三个控制类信封豁免**，chat/friend-request/friend-reply/
profile-sync/org-invite/org-invite-reply 均计入限流
（避免「发消息+已读回执」连发被误伤）；限流器容量上限 1024 条（满时回收
过期条目，仍满则整体清空，防内存无界）。入站处理（验签/落库）spawn 出
swarm 事件循环线程执行，应答经完成通道送回后再 send_response——存储 IO
不再阻塞 ping/gossip/其它协议。Rust 实现：
`core/src/p2p/node/dm.rs`（传输）、`core/src/kernel/dm_envelope.rs`（信封）、
`core/src/kernel/inbound_dm.rs`（入站编排）。

注意：dm 与 org-share 两个 request-response behaviour 的 `OutboundRequestId`
各自从 1 递增会互相碰撞，应答/失败必须按协议来源（attempt kind）隔离匹配
（`core/src/p2p/node/swarm_events.rs`），否则「边同步边聊天」时 org ack 会被
当成 dm 应答。

### 19.1 信封（应用层，透明承载于请求帧）

```json
{ "kind": "chat|read|recall|friend-request|friend-accept|friend-reply|profile-sync|org-invite|org-invite-reply",
  "from": "<rootId>", "to": "<rootId>", "ts": 1720000000000,
  "body": { "...": "按 kind 定义" },
  "pubKey": "<base64>", "sig": "<base64>" }
```

- 签名载荷 = **固定键序 body/from/kind/to/ts 的紧凑 JSON 串**，签其 UTF-8 字节
  （Ed25519 Pure，根身份密钥；与 §3.3 的临时自证密钥不同，**dm 签名绑定根身份**）。
  跨端对照基准见 golden vector：`code/spec/vectors/dm_envelope.json`
  （测试 `core/tests/dm_envelope_vectors.rs`）。
- `pubKey` = 根身份 ed25519 公钥原始 32 字节的 base64（与 `verify_ed25519_signature` 口径一致）；
  入站必须满足 `sha256hex(pubKey) == from`（rootId 定义），否则拒收。
- `ts` 参与签名且入站校验时效：`ts <= 0` 一律拒收；`|ts - now| > 10 min`
  （`ENVELOPE_TS_WINDOW_MS`，饱和算术比较，极端值不溢出）拒收
  （reason `stale`）——防重放（重放已撤回消息的原始 chat 信封会被窗口拦下；
  窗口内的同 id 重放再由 §19.2 chat 的按消息 id 去重兜底）。
- 入站校验顺序：字段齐全 → `to` 指向本机 → ts 时效 → pubKey 与 from 绑定 → 验签。

### 19.2 各 kind 的 body 与语义

| kind | body | 接收侧行为 |
|---|---|---|
| `chat` | `{ spaceKey, message }`（message 为完整消息记录） | 拉黑则拒（`blocked`）；组织空间校验发送方是组织成员（`not-member`）；会话 `dm:{from}` 幂等建立、消息落库、未读+1、推送 ChatReceived 事件。**安全约束**：① senderId 强制绑定信封 `from`（忽略对端自报值，防伪造渲染成「我」）；② 按消息 id 幂等去重（`msg:byid:` 索引直取，索引缺失回退扫描）——同 id 重投/重放直接回 `ok:true`，不重复落库、未读不重复 +1、不覆盖已投递/已撤回内容；③ `created_at > now + 10 min` 或 `created_at <= 0` 拒收（`invalid-message`，远未来消息把会话钉在列表顶部、负值破坏存储键序）；④ 文本正文超 16 KiB（`MAX_TEXT_BYTES`，UTF-8 字节，与 1 MiB 帧上限配套）拒收（`invalid-message`）；⑤ `message.link`（链接预览，对端自报字段）入站与出站同口径收敛：五字段 trim 后按字符限长截断（url 2048 / title 256 / description 512 / siteName 64 / domain 253），url 为空或非 http(s) scheme 整条丢弃（`javascript:`/`data:` 等 scheme 是渲染面注入向量）——接收方只展示卡片、不访问链接（抓取只在发送方壳层做，见 ui-messages.md §6）；⑥ **隐含确认**：个人空间收到非朋友消息且我有指向 from 的 pending 出站申请 → outbox 置 accepted + `merge_friend_record` 合并式建朋友 + FriendRequestAccepted 事件，消息照常落库（friend-accept 回执丢失时由真实聊天行为兜底确认） |
| `read` | `{ spaceKey }` | 拉黑则拒；组织空间校验发送方是组织成员（`not-member`）；把该会话中自己发出的 sent/delivered 消息置 read，推送 ChatStatus(peerRead)；无实际改动（会话不存在/无可回执消息）时静默 `ok:true` 不发事件 |
| `recall` | `{ spaceKey, messageId }` | 拉黑则拒；组织空间校验发送方是组织成员（`not-member`）；仅当存储消息的 senderId == 信封 `from` 才置 recalled（归属校验，防对端撤回我方消息）；归属不匹配/消息不存在按幂等处理（`ok:true`，不发事件）。入站不判 2 分钟窗口，窗口由发送方本地约束 |
| `friend-request` | `{ requestId, nickname, message, source, avatar?, nodeInfo?{peerId,addresses} }` | 拉黑则拒；同 rootId pending 幂等更新（nickname/message/source 非空才覆盖、**peer 为 None 时保留原值**——对端重试不带 nodeInfo 不抹寻址信息）；落 `ct:req:in:`，推送 FriendRequestReceived；应答携 `nickname`。**申请 id 为复合形式 `{from}:{requestId}`**（存储键带发送者命名空间，两个发送者同毫秒撞 id 不再互相覆盖）；事件与 overview 暴露给前端的即复合 id；幂等更新只刷 `updatedAt`、保留首次到达的 `createdAt`。**from 已是朋友时不产生申请**：直接回发 friend-accept 重确认（防 accept 回执丢失卡 pending），对端自报的 avatar 过 `validate_avatar` 才采纳进朋友记录 |
| `friend-accept` | `{ requestId, nickname, avatar?, nodeInfo? }` | **先校验**：已拉黑回 `blocked`；出站申请存在 && 仍为 pending/replied（对方已回复询问的 replied 态同样可接受）&& `record.rootId == from`，三者任一不满足回 `invalid-body`、不改状态不建朋友。**requestId 复合 id 归一化**：接受方回发前先 strip 本地 inbox 复合 id 的 `{from}:` 前缀还原原始 id；接收侧同样 strip 一次以兼容旧对端直接回传复合 id。通过后 outbox 置 accepted、**合并式**建朋友（`merge_friend_record`）：已有 FriendRecord 保留本地资料（备注/标签/分组/照片/addedAt/permission），仅刷新非空 nickname、过 `validate_avatar` 的 avatar 与 Some 的 peer；推送 FriendRequestAccepted |
| `friend-reply` | `{ requestId, text }` | 好友申请的来回回复（接收方询问/申请方回答同 kind；text trim 后为空或超 16 KiB 回 `invalid-body`）；拉黑回 `blocked`；接收侧按本端记录匹配方向：outbox 命中（`rootId == from` 且 pending/replied → thread 追加 + 置 replied + 事件 FriendRequestSent）或 inbox 复合 id `{from}:{requestId}` 命中（pending → thread 追加、status 不变 + 事件 FriendRequestReceived），皆不命中回 `invalid-body`；计入限流（内容型，与 friend-request 同档）。**已知边界**：① body 无消息 id，窗口内重放会产生重复 thread 条目（status 流转本身幂等）；② thread 条数上限 100 条（超出丢弃最旧——thread 是跨消息累积的对端可控存储面，按 peer 限流只能减速不能封顶）。**出站命令**：接收方主动发起询问 `contact_ask_request`（inbox 复合 id 查记录、要求 pending、thread 追加 from=me 后 status 保持 pending、信封 requestId 去 `{from}:` 前缀还原原始 id）、申请方答复 `contact_reply_request`（outbox、要求 replied、thread 追加 from=me 后 status 回 pending），投递均带退避重试（`DM_RETRY_DELAYS`） |
| `profile-sync` | `{ nickname, avatar? }` | 资料变更广播：资料写路径触发向全部朋友广播 + 朋友建连时主动推送。接收侧：非朋友静默 `ok:true`；nickname 非空才覆盖、avatar 过 `validate_avatar` 才采纳；无变化静默不发事件；有变化 upsert 朋友记录 + 推送 FriendProfileUpdated（`{rootId, nickname, avatar?}`）；计入限流 |
| `org-invite` | `{ inviteId, inviteCode, orgId, orgName, orgDescription?, orgAvatar?, inviterNickname, inviterAvatar? }` | 组织邀请（流程见 [org](org) §6）：自邀请（from==本机）回 `invalid-body`；拉黑回 `blocked`；inviteId/inviteCode/orgId/orgName/inviterNickname 任一缺失回 `invalid-body`；幂等 upsert 入站邀请记录 `org:inv:in:{orgId}:{peerRootId}`（终态不重置）→ personal 系统会话 `sys:notice` 追加链接卡片（url `spark-org-invite://{inviteId}`，按消息 id 去重）→ 未读+1 + ChatReceived + OrgInviteReceived 事件；展示字段均为对端自报，成员资格校验在 accept 拉取侧完成；计入限流 |
| `org-invite-reply` | `{ inviteId, orgId, accept, nickname, avatar? }` | 邀请应答：拉黑回 `blocked`；orgId 缺失或 accept 非 bool 回 `invalid-body`；出站邀请记录存在且 pending → 置终态（accepted|declined，**终态不可逆**）→ OrgInviteUpdated（完整 `OrgInviteRecord`）事件；记录不存在或已终态静默 `ok:true`；计入限流 |

`spaceKey`：白名单校验，仅接受 `'personal'` 或 `'org:org_<16hex>'`（小写十六进制
orgId）；非法值回 `invalid-body`——冒号注入的 `"personal:x"` 之类值既不能绕过
成员/拉黑校验，也不会落进 personal 会话前缀扫描范围。

拉黑与 FriendRecord 解耦：个人空间用独立拉黑集合（`ct:blocked:{rootId}`，
陌生人也可拉黑，删除朋友不解除拉黑）；组织空间拉黑记在成员附加资料的
`blocked` 字段。

### 19.3 应答线形

成功 `{"ok":true}`（friend-request 附 `"nickname"`）；失败
`{"ok":false,"reason":"<reason>"}`，reason 枚举：
`invalid-envelope / not-for-me / bad-pubkey / bad-signature / stale / blocked / not-member / invalid-body / invalid-message / unknown-kind / rate-limited / invalid-request / internal-error / dm not supported`（宿主未实现）。
其中 `invalid-request`（请求非合法 JSON）、`rate-limited`（限流命中）、
`internal-error`（宿主内部错误的统一掩码——含「无已解锁身份」等，原始错误
仅本地日志不外泄）由 p2p 传输层产生，不进入应用层。

发送侧状态机对齐 ui-messages §3.3：落库 `sending` 后 `message_send_text`
**立即返回**（投递 spawn 到后台任务，不阻塞命令与 kernel 锁）→ 应答 `ok:true`
置 `delivered`；`ok:false`/超时/不可达置 `failed`；`read` 回执置 `read`。
终态回写是 **compare-and-set**（仅当当前仍为 `sending` 才写），重发后旧投递
任务的迟到回写不会覆写新终态；`message_resend` 对 `failed`/`sending` 放行
（恢复崩溃卡死的消息），**拒绝已撤回消息**（防对端「复活」已撤回内容）。
终态经 `P2pEvent::ChatStatus`（`{spaceKey, convId, messageId, status}`）回写，
前端按事件更新。本期无离线暂存：对端不可达即 `failed`，不做网关转发与自动
重发（§8.4 网关层为后续专项）。

好友申请同样异步化：`contact_send_request` 落库 pending 后**立即返回**，投递
spawn 后台任务——送达（应答 ok）回填对方 nickname，失败/不可达置 `failed`；
终态经 `P2pEvent::FriendRequestSent`（`{request}`）回传，前端按 id upsert。
重试用同一 requestId 再调 sendRequest 即可：内核识别 outbox 已有记录走重试
路径，**复用已存的 peer 寻址**（名片来源的申请重试不丢地址）、重置 pending。
申请记录带 `updatedAt`（内容更新/状态流转刷新，前端按它倒序）。

### 19.4 自己作为联系人（个人空间多端同步）

- 个人空间通讯录恒含 `rootId == 自己` 的联系人条目；给自己发消息即「同步到用户所有节点」。
- 设备配对：A 设备扫 B 设备的节点名片发送 `friend-request`（from==to==同一 rootId）；
  接收侧校验 `from == 自己` 后**自动接受**——直接落设备联系人记录（不产生申请），
  并向 `body.nodeInfo` 回发 `friend-accept`，双方互得设备记录（rootId==自己，peer=对端设备）。
- 自消息：本地落库即 `delivered`（本机副本天然送达），随后向全部设备记录逐个直发
  `chat`（from==to==自己）；接收侧正常验签落库到会话 `dm:{自己rootId}`，**不计未读**。
  线上信封的 `message.senderId` 恒为真实 rootId；`'me'`/`'我'` 只是内核事件与
  DTO 视图层的映射（ChatReceived 事件与水合列表同口径），不入线形。
- 设备离线时该设备投递失败不排队；离线设备恢复后的历史同步依赖后续个人空间同步机制。
- 存储模型当前每 rootId 一条联系人记录，即至多配对一台设备；多设备需将设备记录
  从 FriendRecord 拆为设备清单模型（后续专项）。

## 20. 应用消息（服务号模型，本地协议）

> 语义来源 [plugin_system](../design/plugin_system)「应用会话（服务号模型）」节。
> 应用消息**不走网络**：由本机插件实例从本机数据算出并写入本机会话，本地生成、
> 本地消费，零投递、零网络开销。本节是内核 message 模块应用消息扩展的权威规格。
> Rust 实现：`code/core/src/message/`（types / app 服务与限流器）、
> `code/core/src/kernel/message_ops.rs`（`message_app_*` 门面）。

### 20.1 应用会话

- 会话 id = `app:{pluginId}`（`APP_CONV_PREFIX`，确定性，由内核 `app_conversation_id`
  派生；与人际会话 `dm:{peerRootId}` 同一约定风格）。`pluginId` 为插件清单 id，
  字符集 `^[a-z0-9][a-z0-9-]{0,63}$`——不含 `:`，保证存储键分段无歧义；
  桥层持有的域形式 `plugin:{id}` 须先 strip `plugin:` 前缀再传入。
- 空间隔离：与人际会话同一 `space` 维度——`'personal'` 或 `'org:<orgId>'`
  （orgId = `org_<16hex>`），同一插件在不同空间各有独立会话与消息序列。
- 会话记录复用 §19 的 `msg:conv:{space}:{convId}` 键与 ConversationRecord 线形，
  `kind` 枚举新增 `'app'`；`peerRootId` 字段填插件 id（无对端语义，仅占位）；
  未读数与人际会话同一 `unreadCount` 字段，壳层角标正常聚合。
- 「不启用就没有会话」：会话由首次 `message_app_send` 惰性创建（标题缺省取
  pluginId，壳层/SDK 波次可据清单刷新）；删除应用会话连带清空该插件在本空间的
  全部应用消息。

### 20.2 应用消息结构

存储键 `msg:app:{spaceId}:{pluginId}:{createdAt:013}:{msgId}`（13 位零填充
时间戳段，scan 字典序 = 时间序，同 §19 `msg:item:` 口径），值为 JSON
（serde camelCase）：

```
{ id:        string,                    // 内核生成 m{now_ms}-{seq}（同 generate_message_id）
  pluginId:  string,                    // 冗余落盘，恒等于键内 pluginId
  summary:   string,                    // 纯文本摘要 = trim 后的 payload.summary（冗余提升）
  payload:   object,                    // 插件自描述 JSON，**必须含非空字符串 summary 字段**
  card?:     { viewId: string, data: any },  // 可省；message-card 富渲染视图
  createdAt: number,                    // epoch 毫秒（本地生成时刻）
  status:    "local",                   // 本地状态集，见 §20.3
  read:      boolean }                  // false 时序列化省略（同 §19 read 口径）
```

- **summary 不变量（写入校验，按序）**：`payload.summary` 缺失 / 非字符串 /
  trim 后为空 → **拒绝写入**（`missing-summary`）；trim 后超 200 字符
  （`APP_SUMMARY_MAX_CHARS`，建议值即强制值）→ 拒绝（`summary-too-long`）。
  记录内 `summary` = trim 后的 `payload.summary`，壳层未装插件时原生渲染该字段 +
  「安装插件查看完整内容」，可达性不依赖插件代码（组织公告全员可达的协议根基）。
- `card` 可省：`viewId` 为插件清单声明的 message-card 视图 id，`data` 为视图数据；
  内核只透传不校验 viewId 指向（渲染期由壳层解析；装了插件走 iframe 富渲染）。
- msgId 由内核生成，插件不得自报；同 id 语义 = 同一条消息（无重投路径，本地写入
  即唯一）。

### 20.3 状态与已读语义

- 状态集 = `{ local }`：本地消息无投递语义，落库即终态——不存在
  sending/delivered/failed，也没有 read 回执（§19.3 的人际状态机不适用于应用消息）。
- 未读/已读语义与人际会话一致：写入时所属会话 `unreadCount + 1`、消息 `read=false`；
  `appMarkRead` 清零会话未读并把会话内全部未读消息批量置 `read=true`；
  删除会话连带删除全部消息键。

### 20.4 不变量

1. summary 校验（§20.2）先于一切落库。
2. **归属**：应用会话 id 由 pluginId 确定性派生，写入 API 只接受 pluginId、不接受
   调用方自报会话 id——插件经桥调用时 pluginId 由桥按已认证插件域注入，因此插件
   只能写自己 pluginId 的会话；应用会话（`app:`）与人际会话（`dm:`/`sys:`）键
   空间互不相交。
3. **不参与 dm 同步**：应用消息不产生 dm 信封、不走 `/spark/dm/1.0.0`（§19）、
   不进入 append-only 存证链（evidence）、不出现在 `spark-sync` pubsub。组织空间的
   「全员可达」由 org 同步的业务数据 + 各成员本机插件实例各自本地生成保证——
   同步的是数据，不是消息。
4. **隐私红线**：插件不可读人际会话——桥协议层面不提供该接口（本波只落内核与
   命令域，`message:app` 权限与桥接随 SDK 波次落地）。

### 20.5 限流（壳层骚扰治理的内核兜底）

- 每 `(spaceId, pluginId)` 固定窗口 60 s 内最多写入 **10 条**
  （`APP_MSG_RATE_LIMIT = 10`，`APP_MSG_RATE_WINDOW_MS = 60_000`）；超限**拒绝写入**
  （错误 `rate-limited`：消息不落库、未读不变、限流窗口不前进），并按会话累计
  拒绝计数（熔断观测面，`rejectedCount` 单调递增、不落盘）。
- 校验顺序：summary/pluginId 校验先于限流判定——非法消息不消耗配额。
- 限流器为内核内存态：键 = `{space}:{pluginId}`，容量上限 1024 条（满时先回收
  过期窗口条目，仍满则整体清空，同 §19 dm 入站限流器口径），进程重启清零。

### 20.6 存储键与 data-mgmt 兼容

| 键 | 值 |
|---|---|
| `msg:conv:{spaceId}:app:{pluginId}` | ConversationRecord（`kind='app'`） |
| `msg:app:{spaceId}:{pluginId}:{createdAt:013}:{msgId}` | AppMessageRecord（§20.2） |

两类键均以 `msg:` 开头，data-mgmt `classifyKey` 归入 `messages` 类
（见 [data-mgmt](data-mgmt) 数据分级表），用量统计、L1 过期清理与 L2 purge 口径
与人际消息一致，不新增分类、不需要 data-mgmt 变更。

### 20.7 命令域（src-tauri）

| 命令 | 通道 | 语义 |
|---|---|---|
| `message_app_send` | `message-app-send` | `(spaceKey, pluginId, payload, card?) → AppMessageView`；校验 + 限流 + 落库 + 未读 +1 |
| `message_app_list` | `message-app-list` | `(spaceKey, pluginId) → AppMessageView[]`（时间升序） |
| `message_app_mark_read` | `message-app-mark-read` | `(spaceKey, pluginId) → { success }` |
| `message_app_delete_conversation` | `message-app-delete-conversation` | `(spaceKey, pluginId) → { success }`（会话与消息一并删除） |

AppMessageView 线形 = §20.2 记录线形原样（camelCase）。SDK messages 域
（下一波）经桥注入已认证 pluginId 后调用同组命令；`message:app` 权限校验在桥层。

§17 常量速查增补：

| 参数 | 值 | 位置 |
|---|---|---|
| 应用会话 id 前缀 / pluginId 字符集 | `app:` / `^[a-z0-9][a-z0-9-]{0,63}$` | §20.1 |
| 应用消息键前缀 | `msg:app:` | §20.6 |
| summary 上限（APP_SUMMARY_MAX_CHARS） | 200 字符（trim 后） | §20.2 |
| 应用消息限流（APP_MSG_RATE_LIMIT / 窗口） | 10 条 / 60 s（固定窗口，超限拒绝并计数） | §20.5 |
