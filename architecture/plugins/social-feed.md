# 社交投递层（sdk.feed）与统一 DM 基础设施设计

> 本文档是社交类投递能力（`sdk.feed`）与统一 DM 基础设施（E2E 加密 + 离线投递 + 多设备寻址 + 出站过滤）的**唯一权威设计**。需求来源：[朋友圈插件产品方案](../../product/moments)；
> 协议基线：`p2p-dm`（已迁 code 仓库 docs/protocol/foundation/p2p/） §19（`/spark/dm/1.0.0`）；
> 插件基座：[插件体系](plugin_system)、[插件数据 API](plugin-data-api)；
> 路线图定位：[spaces-roadmap](spaces-roadmap) 第五阶段「个人社交插件」。
>
> **状态：设计定稿 v2（2026-08），S1–S12 全部落地，测试全绿。** S1（协议）/S2（E2E）/S3（离线投递）/S4（多设备寻址）/S5（出站过滤）/S6（内核 feed 编排 + DM 链路 E2E 接线）/S7（壳层命令）/S8（SDK 与桥）/S9（QuickJS 后台）/S10（contact:read）/S11（测试）已交付；S12（文档回写，本步）完成——实施拆分完成状态/各状态行/权限表/TODO 全部回写。**S6 关键偏差修正（2026-08）**：E2E 密钥协商由 dm-e2e 域身份派生改为 **root 密钥直接转换**（架构师裁决，见 §4.1）——`derive_session_key`/`ensure_session_key` 用 root 签名私钥 + 对端 root 公钥 X25519，`SessionKeyRecord` 增 `peerRootPub`（入站验签记录/出站读取），**chat 出站（个人 direct）与 feed 出站 E2E 生产路径启用**（同步类/feed-blob 保持明文）。相对 v1 的关键修正：E2E 加密与离线投递统一为 DM 链路通用能力（feed 天然继承，不单独做 outbox）、多设备寻址升级为设备清单模型（FriendRecord.peers 列表）、缩略图随 feed 投递、chat 出站拉黑本期启用。
> 协议行为变更（§4）按纪律**先改协议规格与 golden vectors，再改实现**。

## 1. 问题定义

### 1.1 要解决

1. **E2E 加密缺口**：DM 现状为明文签名传输（p2p-dm §19），1:1 端到端加密是开发计划待办。X25519 密钥派生基础设施已就绪（orgsync `ed_pk_to_x25519` / `ed_sk_to_x25519`），但 DM 链路未接入。
2. **离线投递缺口**：DM 现状"对端不可达即 failed"（§19.3），无离线暂存。个人空间设计为"发件人自设备暂存投递"（spaces-roadmap 决策 #1），组织空间设计为"网关账号暂存转发"（org-data-sync），均未落地。
3. **多设备寻址缺口**：`FriendRecord.peer` 为单 PeerRef（§19.4"每 rootId 至多配对一台设备"），无法发现联系人的多台在线设备。组织空间 `OrganizationMember.node_info` 已是端点集，个人空间未对齐。
4. **社交类插件缺一条定向投递通道**：朋友圈（及后续群聊、论坛）需要「把一份数据投递给指定 rootId 名单 + 接收方按 topic 路由到对应插件」的通用能力。
5. **「拉黑 / 仅聊天」需要内核级执行**：朋友圈的可见性若只靠插件自觉，任一插件可绕过；拉黑集合（`ct:blocked:`）与 `FriendRecord.permission` 是内核数据，过滤必须落在内核投递链路上。
6. **大体积内容的投递方式**：单动态 1–9 张图、单图 ≤10MB，超出 DM 单帧 1 MiB 的物理上限，需要与信封分离的 blob 取件通道 + 缩略图随信投递。

### 1.2 不解决（明确边界）

- **不做公共分发**：feed 是定向投递（枚举收件人），不接 DHT/gossipsub 公开流；
- **不做逐人送达回执**：feed 投递是尽力而为 + 最终一致（对齐朋友圈产品语义）；
- **群聊/论坛的具体业务语义**：本期只交付通用投递层，各插件的 payload 结构、互动模型自行定义；
- **1:1 E2E 的完整密钥轮换（ratchet）**：本期按 [ui/messages/notifications §3.4](../ui/messages/notifications) 已定稿口径——连接建立时协商一次，断联 24h 后重协商，不做连续 ratchet。

## 2. 现状盘点（现行为 vs 设计目标）

| 维度 | 设计目标 | 现行为 | 差距 |
| --- | --- | --- | --- |
| DM E2E 加密 | 全 kind 统一 X25519 DH + AES-256-GCM | ❌ 明文签名传输（§19.1） | 本期新建 |
| DM 离线投递 | 统一密文暂存补投（个人 pdsync / 组织 org-sync） | ❌ 对端不可达即 failed（§19.3） | 本期新建 |
| 多设备寻址 | FriendRecord.peers 列表（对齐组织端点集） | ❌ 单 PeerRef（§19.4） | 本期升级 |
| 插件定向投递 | `sdk.feed.deliver` 按 rootId 名单投递 | ❌ 不存在 | 本期新建 |
| DM 信封种类 | 新增 `feed` / `feed-blob-req` / `feed-blob-resp` | kind 枚举固定，未知 kind 回 `unknown-kind` | 协议扩展（§4） |
| 出站拉黑过滤 | chat 如实 failed；feed 静默跳过 | ❌ 出站无检查；拉黑检查只在入站 | 本期新建出站侧（§5） |
| 仅聊天消费 | `chatOnly` 联系人收不到社交投递，聊天不受影响 | ⚠️ 字段已落地但无消费方 | 本期接入（§5） |
| 跨联系人 blob 拉取 | 缩略图随信 + 完整图按需拉取 | ❌ 现有按需拉取严格限自设备 | 本期新建通道（§7） |
| `contact:read` SDK 能力 | 插件读通讯录（朋友圈「谁可以看」选择器依赖） | ⚠️ 只有权限项无能力 | 本期补齐（§9.4） |
| 投递寻址 | 按 rootId 解析在线地址 | ✅ 现成：`resolve_conv_peer` + 邻居池合并 | 升级为设备清单后复用 |
| 信封签名 | 根身份 Ed25519 签名防伪 | ✅ 现成（`dm_envelope.rs`） | 复用 |
| X25519 密钥派生 | Ed25519→X25519 标准转换 | ✅ 现成（orgsync access.rs） | 复用 |
| 应用会话通知 | 互动通知写 `app:{pluginId}` 会话 | ✅ 现成（§20 应用消息） | 复用，无改动 |

## 3. 总体形态与分层

```
┌─ 插件（朋友圈/群聊/论坛）────────────────────────────────┐
│  sdk.feed.deliver / onReceive / pull（iframe 视图）       │
│  spark.feed.deliver / onReceive / pull（QuickJS 后台）    │
└──────────────┬───────────────────────────────────────────┘
               │ postMessage 桥 / __spark_host_call（权限逐调用校验）
┌──────────────▼───────────────────────────────────────────┐
│ 壳层（src-tauri 命令层 + renderer 桥 dispatcher）          │
│  commands/feed.rs 薄壳；CALL_PERMISSIONS 加 feed:deliver  │
└──────────────┬───────────────────────────────────────────┘
               │ invoke
┌──────────────▼───────────────────────────────────────────┐
│ spark-core 内核                                           │
│  kernel/feed_ops.rs 门面：过滤 → 加密 → 寻址 → 投递/暂存   │
│  feed/ 纯逻辑模块：收件箱/离线暂存的存储语义（不碰网络）      │
│  inbound_dm/feed.rs：入站校验/幂等/解密/落收件箱/事件        │
│  dm_e2e/ 模块：X25519 密钥协商 + AES-256-GCM 加解密        │
│  dm_offline/ 模块：统一密文暂存补投（个人/组织共用）         │
└──────────────┬───────────────────────────────────────────┘
               │ 复用 /spark/dm/1.0.0（新 kind，不开新协议）
┌──────────────▼───────────────────────────────────────────┐
│ p2p 传输层（dm_direct 逐地址拨号/限流/应答）               │
└───────────────────────────────────────────────────────────┘
```

职责划分：

| 职责 | 归属 | 说明 |
| --- | --- | --- |
| E2E 加密/解密 | **内核** `dm_e2e/` | X25519 DH + AES-256-GCM，复用 orgsync 基础设施 |
| 出站过滤（拉黑 + 仅聊天） | **内核** `feed_ops` + `message_ops` | chat 如实 failed；feed 静默跳过（§5） |
| 信封构造/签名/验签 | **内核** `dm_envelope` | 复用，零改动 |
| 批量定向投递 + topic 路由 | **内核** `feed_ops` | 收件箱落库 + 在线派发 + `pull` 补读 |
| 离线暂存 + 上线补投 | **内核** `dm_offline/` | 统一密文暂存层：个人经 pdsync 自设备同步，组织经 org-sync 网关同步 |
| 多设备寻址 | **内核** `contact` 模块升级 | FriendRecord.peers 列表，对齐组织端点集 |
| 跨联系人 blob 取件 | **内核** `feed-blob-req/resp` | 缩略图随信 + 完整图按需拉取 |
| 域身份签名 | **内核**（现成） | DM 信封已带 Ed25519 签名 |
| 接收方 topic 派发 | **壳层**（bridge-dispatcher） | 收到 feed DM 后按 topic 路由到对应插件 |
| 接收方数据落业务集合 | **插件** | 内核只保证进收件箱；`moments:posts` 等业务语义插件自管 |
| 互动通知 | **插件**（经应用会话 `sdk.messages`） | 现成机制，无改动 |

## 4. 协议变更：E2E 加密 + feed 三信封（p2p-dm §19 扩展）

**纪律**：本节内容必须先落入 `p2p-dm`（已迁 code 仓库 docs/protocol/foundation/p2p/） 新增小节并在 `code/spec/vectors/dm_envelope.json` 增补 golden vectors，再改实现。以下为规格要点。

### 4.1 E2E 加密（全 kind 统一）

DM 信封 body 加密为密文，签名仍对明文 body 做（防篡改 + 防重放）：

```json
{ "kind": "chat|feed|...",
  "from": "<rootId>", "to": "<rootId>", "ts": 1720000000000,
  "body": { "encrypted": true, "ciphertext": "<base64>", "nonce": "<base64>" },
  "pubKey": "<base64>", "sig": "<base64>" }
```

- **签名顺序**：签名对线形 body（密文对象）做，接收方**先验签后解密**——验签确认信封完整性与来源，解密确认内容，顺序不可颠倒（否则循环依赖）；
- **密钥协商**：X25519 DH——发送方用接收方 **root 公钥**（信封 `pubKey` 字段，Ed25519→X25519 转换）+ 自己 **root 私钥**派生共享密钥。**不使用域身份派生**（2026-08-11 架构师裁决：dm-e2e 域身份派生导致对端公钥不可推导——全强化 SLIP-10 无法从 root 公钥推导子公钥，且 DM 无 orgsync 的 accessKey 分发等价物；root 直接转换零协议变更、存量好友立即可用，ephPub 临时密钥已提供前向保密）。对端 root 公钥来源：入站验签时信封 `pubKey` 顺手记入密钥表；好友关系建立必经 friend-request/friend-accept 信封交换，公钥已可得；
- **密钥派生**：共享密钥经 HKDF 派生，info 绑定 `"spark-dm-e2e-v1:{min}:{max}"`——from/to 按**字典序排序小在前**（**方向无关**，见「密钥方向性」），防跨对端密钥混淆；
- **加密**：AES-256-GCM，nonce 12 字节（96 bit，GCM 原生长度），AAD 绑定 `kind + from + to + ts`——防跨 kind/跨对端/跨时间窗口的密文搬迁；
- **临时交换（static-ephemeral DH，2026-08-11 架构师裁决）**：纯 root DH 是确定性的，长期会话密钥**恒等不轮换**；**前向保密由 per-message 临时密钥承担**——每条消息发送方生成**临时 X25519 密钥对**，临时公钥随信封 `ephPub` 携带，发送方用「我方临时私钥 + 对端 **root 公钥**」、接收方用「我方 root 私钥 + 对端 `ephPub`」派生同一份**本次瞬时会话密钥**（协议面仅加一个可选外层字段 `ephPub`，参与签名）；断联 24h 重协商为簿记空转（同值密钥，已从协议移除，见 §19.1.1）。**协议规格已补齐**（§19.1.1 轮换小节），实现并入 S6 接线；
- **密钥方向性（2026-08-11 架构师裁决）**：**方向无关**——HKDF info 用排序后的 from/to（字典序小在前），A→B 与 B→A 共用同一份会话密钥，密钥表每对 peer 一条记录。S2 已实现的方向敏感版本需小改（HKDF info 构造 + 测试），并入 S3 任务；
- **个人设备间共享会话密钥**：同一用户的多个个人设备经 pdsync 共享同一份 1:1 会话密钥；
- **feed 与 chat 共用会话密钥**：同一对 rootId 之间共用一份会话密钥，不区分通道；
- **向后兼容**：第一期强制加密不降级（防中间人降级攻击），旧版本对端收到加密信封回 `unknown-kind`。

**存量好友 E2E 引导缝隙（B1 补注）**：root 直接转换要求密钥表已有对端 root 公钥，而公钥只在本期新代码入站验签时积累。存量好友（新代码上线前已建好友、尚未收到过对方加密信封）**首发**会因缺对端 root 公钥加密失败。引导靠首次互连（profile-sync 交换信封，`pubKey` 入站积累）补齐。**首发失败口径**（B1 修复，2026-08）：
- **chat**：E2E 加密失败（NoSessionKey 等）消息置 `failed` + 用户可懂文案「加密会话尚未建立，请稍后重发」+ `ChatStatus` 事件，不卡 `sending`；待首次互连后重发；
- **feed**：逐 recipient 隔离——单收件人加密失败跳过该人（warn log）、不计 `accepted`、不影响其余收件人。

### 4.2 新增 kind 与线形

复用 `/spark/dm/1.0.0` 信封外壳。新增三个 kind：

| kind | body（加密前） | 语义 |
| --- | --- | --- |
| `feed` | `{ topic, feedId, payload, replyTo? }` | 社交定向投递：把 payload 投递给 `to` |
| `feed-blob-req` | `{ hash, offset }` | 跨联系人 blob 拉取请求（向 feed 原作者取件） |
| `feed-blob-resp` | `{ hash, offset, data, totalBytes, missing? }` | 分块应答（线形对齐 pdsync-attachment-resp） |

`feed` body 约束（入站校验，违反回 `invalid-body`）：

- `topic`：字符串，`{pluginId}:{sub}` 形态，总长 ≤ 128，字符集 `[a-z0-9:._-]`；
- `feedId`：字符串，1–64 字符，发送方生成的全局唯一 id；
- `payload`：任意 JSON 值，紧凑序列化后 ≤ 32 KiB；
- `replyTo`：可省字符串——回执语义。

应答复用 §19.3 线形。

### 4.3 幂等与防重放

- 信封级：`ts` ±10 min 窗口沿用；
- 应用级：接收方按 `(from, feedId)` 在收件箱内查重；
- 插件侧幂等兜底：朋友圈 `moments:posts` 以 postId 为键，重复投递天然覆盖。

### 4.4 限流口径

- `feed` 计入 DM 入站按 peer 限流（1 s）；
- `feed-blob-req` / `feed-blob-resp` 豁免入站限流（多信封往返的数据传输通道）；
- 遗留修正项：现有 `pdsync-attachment-req/resp` 未在豁免表内，疑似遗漏，修正时同步更新。

### 4.5 协议规格改动清单

1. `wiki/protocol/p2p/p2p-dm.md`：§19.1 kind 枚举增补三项 + E2E 加密小节；新增 §19.6（feed 语义/幂等/限流）与 §19.7（feed-blob 拉取）；§19.3 reason 枚举不变；限流豁免清单更新；（注：合并后 §19.5 为 DeviceRecord 设备记录/撤销字段，feed 顺延为 §19.6/§19.7）
2. `code/spec/vectors/dm_envelope.json`：增补 E2E 加密信封 + feed 信封 golden vectors；
3. `code/core/tests/dm_envelope_vectors.rs`：消费新 vectors。

## 5. 内核 DM 出站过滤层（拉黑 + 仅聊天）

### 5.1 语义定界

过滤是**发送方本地意愿的执行**——「我拉黑了 X」「我标 X 仅聊天」都是本机数据。

| 通道 | 拉黑（`ct:blocked:`） | 仅聊天（`permission == "chatOnly"`） | 命中时的返回语义 |
| --- | --- | --- | --- |
| `message_send_*`（聊天） | **过滤**（本期启用） | 不过滤 | **如实 failed** + UI 文案（"你已拉黑对方"类） |
| `feed_deliver`（社交投递） | 过滤 | **过滤** | **静默跳过**：不计错误、不逐人暴露原因，返回值只给聚合数 |
| DM 入站（feed/chat 等） | 拒收 `blocked`（现状保留） | 不检查 | reason 只对发送方内核可见 |

**chat 出站拉黑启用理由**：用户拉黑某人后，继续向对方发消息是矛盾行为；如实告知比静默丢失更符合用户预期。UI 需提供清晰的失败提示。

### 5.2 实现落点

- 过滤函数放纯逻辑层：`contact` 模块提供 `filter_dm_recipients<S: StorageBackend>(storage, recipients, channel) -> {accepted, skipped}`——channel 区分 chat/feed，仅聊天只在 feed 通道检查；
- 编排层在构造信封前调用该函数，chat 通道 skipped 如实置 failed，feed 通道 skipped 静默丢弃；
- feed 信封入站 handler 在分发前做入站拉黑检查（`is_blocked`），命中回 `blocked`。

## 6. 内核离线投递层（统一密文暂存补投）

### 6.1 统一模型

**消息一旦发出就是密文**，暂存方只负责持有 + 投递，解密能力是本地属性：

| 场景 | 暂存方 | 同步机制 | 补投触发 |
| --- | --- | --- | --- |
| 个人空间 1:1 | 发件人自设备 | pdsync | 任一台在线设备上线 |
| 组织内 1:1 | 组织网关账号 | org-sync | 接收方上线 |
| 朋友圈 feed | 发件人自设备 | pdsync | 接收方上线 |

### 6.2 存储键

- 个人空间：`dm:pending:{toRootId}:{messageId}` → 密文消息记录（经 pdsync 同步到自设备）；
- 组织空间：`org:dm:pending:{orgId}:{toRootId}:{messageId}` → 密文消息记录（经 org-sync 同步到网关账号）；
- feed 复用个人空间键（feed 是个人空间功能）。

### 6.3 补投机制

- **PeerConnected 事件钩子**：连接建立时按 peerId 反查 rootId，flush 该 rootId 的 pending 队列；
- **下次发送触发**：任何一次对外数据发送都是补投时机——连接建立（`on_peer_connected`）或发送时懒拨号拨通后，flush 该 recipient 的 pending 队列（connection-policy M6 后原「60s tick 周期兜底」已删，补投纯事件驱动，失败留队等下次连接）；
- **TTL**：7 天（过期丢弃）；
- **容量**：单 recipient 上限 100 条、全局上限 1000 条（超限淘汰最旧）。

### 6.4 feed 与 chat 统一复用（2026-08-11 架构师裁决）

feed 作为 DM 新 kind，天然继承离线投递能力——`feed_deliver` 投递失败时密文落入 `dm:pending:` 队列，经 pdsync 同步到发件人自设备，任一台在线设备上线后补投。不单独做 feed outbox。

**chat 同口径**：chat 投递失败（对端离线）不再置 `failed` 等手动重发，统一入 `dm:pending:` 自动补投——消息保持 `sending`，前端显示「对方离线，将在其上线后送达」（提示条 UI 已实现），补投成功置 `delivered`；`message_resend` 保留为手动兜底。这是「离线消息」产品承诺（messages §8.4）的正式落地，`dm:pending:` 队列服务 chat + feed + friend-request 等全 kind。

## 7. 图片投递：缩略图随信 + 完整图按需拉取

### 7.1 决策

- **缩略图**：发送方生成 ~256×256 缩略图（JPEG 质量 70%，~20–50KB），随 feed 信封 payload 携带 hash 引用；
- **完整图**：接收方点开时 `readBlob(fullHash)` 按需拉取；
- **否决"随 DM 携带二进制"**：DM 单帧上限 1 MiB，10MB 图片物理不可行。

### 7.2 通道设计（`feed-blob-req/resp`）

- 请求方：`readBlob(hash)` 本地未命中且该 hash 有 feed 来源记录 → 内核向来源 rootId 发 `feed-blob-req {hash, offset}`，逐块拉取；
- 来源登记：feed 入站落收件箱时，内核扫描 payload 中的 `{$blob: hash}` 引用，写 `feed:blob-src:{hash} → fromRootId`（TTL 30 天）；
- 服务方：入站 `feed-blob-req` → 校验 from 是本机朋友且本地确有该 hash → 分块应答；缺本体回 `missing:true`；
- 单 hash 体积上限 32 MiB。

### 7.3 鉴权取舍

- hash 即能力：256 bit 内容寻址不可枚举；
- 请求方必须是本机朋友；
- 逐 hash 节流 + 入站限流豁免仅限于本 kind。

## 8. topic 路由与接收派发

- **topic 前缀即插件归属**：`{pluginId}:{sub}`，出站侧校验前缀 == 调用方插件 id；
- **入站派发双通路**：QuickJS 后台运行时（主路径）+ iframe 视图（实时刷新，经 `P2pEvent::FeedReceived` 广播）；
- **可靠性语义**：收件箱是缓冲不是队列，插件重启/崩溃恢复经 `pull(cursor)` 补读。

## 9. SDK API 契约

### 9.1 接口形态

```ts
// iframe 视图（sdk.feed.*）与 QuickJS 后台（spark.feed.*）同形

// 1. 定向投递（含回执：replyTo 指向原 feedId）
deliver(input: {
  topic: string;            // "{pluginId}:{sub}"，前缀须等于本插件 id
  payload: unknown;         // 紧凑 JSON ≤ 32 KiB（加密前）
  recipients: string[];     // rootId 名单，≤ 500，须为本机朋友（否则静默跳过）
  replyTo?: string;         // 回执语义：原数据 feedId
  feedId?: string;          // 可省，缺省壳层生成
}): Promise<{ requested: number; accepted: number }>

// 2. 订阅收件（在线推送；topic 前缀匹配）
onReceive(topic: string,
  handler: (msg: { feedId: string; from: string; topic: string;
                   payload: unknown; replyTo?: string; ts: number }) => void
): Promise<void>

// 3. 补读收件箱（启动/恢复路径）
pull(input: { topic: string; cursor?: string; limit?: number }
): Promise<{ items: FeedMessage[]; nextCursor?: string }>
```

### 9.2 错误语义

| 错误 | 触发 |
| --- | --- |
| `Access denied: permission "feed:deliver"` | 未授权 |
| `InvalidTopic` | 前缀非本插件 id / 字符集或长度越限 |
| `PayloadTooLarge` | payload 紧凑序列化 > 32 KiB |
| `TooManyRecipients` | recipients > 500 |
| `RateLimited` | 调用级限流 |
| `Locked` | 身份未解锁 |

### 9.3 权限与限流

- **新增权限项 `feed:deliver`**（高级 + 内核限流）；
- 接收侧（`onReceive`/`pull`）免权限；
- 限流：`deliver` 每 (space, pluginId) 60 s 内 10 次调用，单次 recipients ≤ 500；
- view 裁剪：`message-card` 视图无 feed 域。

### 9.4 附带补齐：`contact:read` 落地

- SDK 新增 `contacts` 模块：`listFriends() / listGroups() / listTags()`；
- 权限映射 `contacts.* → contact:read`（高级 + 使用时询问）；
- 内核侧为 `ContactService` 既有查询包一层只读门面。

## 10. 与产品方案的偏差（如实清单）

| # | 产品方案 | 本设计 | 理由 |
| --- | --- | --- | --- |
| 1 | §6.3 三个集合 `scope: "local"` | 集合必须 `scope: "sync"` | `local` 语义即不同步，与多设备验收矛盾 |
| 2 | §7.3「离线暂存复用 DM 离线机制」 | DM 无离线机制，本期新建统一密文暂存层 | 现行为缺口，无法「复用」 |
| 3 | §7.2 独立 `reply` API | 合并为 `deliver({replyTo})` | 同一链路同一语义，少一个 API 面 |
| 4 | §7.2 仅 `onReceive` 推送回调 | 增补 `pull` 补读 | 纯推送在插件未运行/崩溃时丢数据 |
| 5 | §6.4 图片「随 DM 携带二进制」为备选 | 否决，定缩略图随信 + 完整图按需拉取 | 1 MiB 帧上限物理不可行 |
| 6 | §5.1/§13.2 拉黑过滤对 `message_send_*` 也「透明返回成功」 | chat 如实 failed + UI 文案；feed 静默 | 聊天消息静默丢失不可接受 |
| 7 | §8「`sdk.feed` 复用 DM 既有权限」 | 新增 `feed:deliver` 权限项 | 插件从无 DM 能力，无既有权限可复用 |
| 8 | §7.3「批量投递/离线暂存放壳层」 | 放内核 | 壳层命令层是无状态薄壳 |
| 9 | §7.3「feed 专用 outbox」 | feed 不单独做 outbox，统一走 DM 离线投递层 | 统一模型下 feed 天然继承 |
| 10 | 无 | 多设备寻址升级为 FriendRecord.peers 列表 | 对齐组织端点集模式 |

## 11. 开放问题（需拍板）

1. ~~**E2E 加密的向后兼容**~~：已决——第一期强制加密不降级（防中间人降级攻击），旧版本对端收到加密信封回 `unknown-kind`。
2. ~~**feed 与 1:1 E2E 的会话密钥复用**~~：已决——feed 与 chat 共用同一份会话密钥（同一对 rootId 之间），减少密钥管理面。
3. **blob 服务的内容级鉴权**：是否升级为「按投递名单服务」？暂取 hash 即能力。
4. **群聊复用时的扇出模型**：群聊若 members 众多，逐人 deliver 的扇出成本需按实际群规模评估；本期 recipients ≤ 500 为上界。
5. **pdsync-attachment 豁免遗漏**：协议守护确认 `pdsync-attachment-req/resp` 未在 `dm_kind_is_rate_limit_exempt` 豁免表内，规格已补登，实现更新留给执行开发。

## 12. 实施拆分

> 每步可独立提交/立项；顺序即依赖序。协议先行是硬约束。

| # | 步骤 | 涉及层 | 前置 |
| --- | --- | --- | --- |
| S1 | 协议规格：p2p-dm 新增 E2E 加密小节 + §19.6/§19.7 + kind 枚举 + golden vectors | wiki/protocol + code/spec | —。**已交付**（2026）：p2p-dm §19.1.1（E2E 加密 + 密钥轮换）、§19.6（feed 语义）、§19.7（feed-blob 拉取）均已落稿；`dm_envelope.json` 增补 E2E + feed + ephPub golden vectors |
| S2 | 内核 E2E 模块：`core/src/dm_e2e/`（X25519 密钥协商 + AES-256-GCM 加解密 + 密钥轮换） | core 纯逻辑层 | S1。**已交付**：原语 + 密钥表 + pdsync 扩散（`dm:e2e:key:` category）+ golden（dm_e2e.json）。链路接线（出站加密/入站解密/先验签后解密）属 S6 前独立接线步骤，不在本步骤 |
| S3 | 内核离线投递层：`core/src/dm_offline/`（统一密文暂存补投，个人/组织共用） | core 纯逻辑层 | S2。**已交付**（2026）：`dm_offline/`（`dm:pending:`/`org:dm:pending:` 键、TTL 7d、单 recipient 100/全局 1000、pdsync `dm:pending` category 扩散）；补投接线（on_peer_connected flush / 周期 flush / chat+feed 失败入队）随 S6 一并接入（§6.4） |
| S4 | 内核多设备寻址：`FriendRecord.peers` 升级 + 设备清单模型 | core contact 模块 | S2（可与 S3 并行）。**已交付**（2026）：`FriendRecord.peer: Option<PeerRef>` 升级为 `peers: Vec<PeerRef>`，旧数据反序列化自动升级为单元素列表（`#[serde(from)]` 兼容，幂等）；握手（friend-request/accept nodeInfo）写入首台、自设备经 DeviceRecord 聚合；`resolve_conv_peer` / `self_device_peers` / 全部 `.peer` 使用点遍历 `peers` 择优（对齐组织端点集）；nodeInfo **未扩列表**（评估结论：握手时发起方仅一台设备，单 peer 已足，多设备由 DeviceRecord 积累，非协议变更） |
| S5 | 内核出站过滤：chat 如实 failed + feed 静默跳过 | core kernel 门面 | S2。**已交付**（2026）：contact 模块 `filter_dm_recipients`（channel 区分 chat/feed）+ 编排层构造信封前调用（chat skipped 如实 failed、feed 静默丢弃） |
| S6 | 内核 feed 编排：`kernel/feed_ops.rs` + `inbound_dm/feed.rs` + `P2pEvent::FeedReceived` | core kernel 门面 + p2p | S3 + S4。**已交付**（2026）：`feed_ops.rs`（feed_deliver 过滤/信封/spawn+`dm:pending` 补投、feed_pull 游标）、`kernel/feed/`（body 校验/收件箱/查重/blob 来源登记）、`inbound_dm/feed.rs` + `feed_blob.rs`、`P2pEvent::FeedReceived`、`dm_envelope` KIND_FEED 三常量、`direct/dm.rs` 限流豁免（feed-blob + 补登 pdsync-attachment）、E2E `encrypt_body_with_key`/`decrypt_body_with_key` + 入站统一解密（`handle_inbound_dm_with_e2e`）。**S6 尾修正（2026-08）**：密钥协商改 root 直接转换（架构师裁决，§4.1）——`derive_session_key`/`ensure_session_key` 用 root 签名私钥 + 对端 root 公钥 X25519，`SessionKeyRecord.peerRootPub`（入站验签记录/出站读取），`encrypt_outbound_body` 一条龙出站加密；**chat 出站（个人 direct）与 feed 出站 E2E 生产路径启用**（同步类/feed-blob 保持明文） |
| S7 | 壳层命令：`commands/feed.rs` + `api/types.ts` + `command-map.ts` | src-tauri + renderer | S6。**已交付**（2026）：`commands/feed.rs` + 注册；`api/types.ts` feed 域 DTO + `command-map.ts` 通道映射 |
| S8 | SDK 与桥：plugin-sdk feed 域 + bridge-dispatcher 注册 | packages/plugin-sdk + app/src/plugin | S7。**已交付**（2026）：`plugin-sdk` `PluginFeedAPI`/`FeedMessage`/`sdk.feed?` + bridge client feed 域封装（onReceive 经 subscribe 通道 + topic 过滤）；`sdk-browser.ts` backend.feed + `bridge-dispatcher.ts` feed 模块注册/`CALL_PERMISSIONS`/`VIEW_ALLOWED_CALLS` 裁剪。**遗留补齐**：deliver 调用级限流落内核单点（`FeedDeliverRateLimiter`）见 S9 已并入 |
| S9 | QuickJS 后台：PRELUDE `spark.feed.*` + host capability + registry dispatch | core plugin 模块 | S6。**已交付**（2026）：`spark.feed.deliver/pull/onReceive`（PRELUDE，与 iframe 侧 sdk.feed 同构；onReceive 经 FeedReceived → kind='feed-received' 按 topic 前缀过滤派发）、host_env `feed.deliver`/`feed.pull` capability（权限映射 `feed.deliver→feed:deliver`、出站 topic 前缀校验、运行时绑定 plugin_id 不信 JS 自报）、registry `dispatch_feed` 路由（topic 前缀即插件归属）+ `spawn_plugin_router` 接线。**S8 遗留补齐**：feed.deliver 调用级限流落内核单点（`FeedDeliverRateLimiter`，每 (space,pluginId) 60s 内 10 次），Kernel 门面（iframe 桥经命令层）与 QuickJS 后台 capability 共享同一实例——桥侧不重复做限流 |
| S10 | `contact:read` 最小只读面：contacts SDK 模块 | 全链 | 独立于 S2–S9，可并行。**已交付**（2026）：`sdk.contacts`（listFriends/listGroups/listTags）+ `contacts.* → contact:read` 权限映射（使用时询问）+ `ContactService` 只读门面 |
| S11 | 测试：core 单测 + 双节点集成 + 壳层真内核测试 + 桥 vitest | 各层 | S2–S10。**已交付**（2026）：E2E 双端种子集成测试、feed 编排/入站/feed-blob 单测、壳层真内核测试、桥 vitest 全绿 |
| S12 | 文档回写：p2p-dm 状态行、plugin_system SDK 模块表/权限表 | wiki | S2–S10。**已交付**（2026-08，本步）：§12 完成状态标注、p2p-dm 状态行回写已落地口径、plugin_system 模块表/权限表/PRELUDE 增补、connection-policy 状态行（M1–M5 已落地）、app/TODO 核销 |

## 13. 落地改动清单（文件级）

**协议与规格**

- `wiki/protocol/p2p/p2p-dm.md`（E2E 加密小节 + §19.1 kind 枚举 + §19.6/§19.7 + 限流豁免清单）
- `code/spec/vectors/dm_envelope.json`、`code/core/tests/dm_envelope_vectors.rs`

**内核（core）**

- 新增 `core/src/dm_e2e/mod.rs` + `types.rs` + `service.rs`（X25519 密钥协商 + AES-256-GCM 加解密 + 密钥轮换；泛型 `<S: StorageBackend>`，时间注入）
- 新增 `core/src/dm_offline/mod.rs` + `types.rs` + `service.rs`（统一密文暂存补投：`dm:pending:` / `org:dm:pending:` 键构造与 CRUD、容量/TTL、PeerConnected flush 钩子）
- `core/src/contact/mod.rs`（FriendRecord.peer → peers 列表升级 + 设备清单模型）**已交付**：`peers: Vec<PeerRef>` + `#[serde(from)]` 旧数据兼容 + 全部使用点遍历（resolve_conv_peer / self_device_peers / 握手写入 / 广播多播）
- `core/src/kernel/feed_ops.rs`（新门面：`feed_deliver` / `feed_pull` / 投递 spawn）
- `core/src/kernel/inbound_dm/feed.rs`（新）+ `inbound_dm.rs` 分发注册
- `core/src/kernel/dm_envelope.rs`（`KIND_FEED` / `KIND_FEED_BLOB_REQ` / `KIND_FEED_BLOB_RESP` 常量 + E2E 加密字段）
- `core/src/p2p/direct/dm.rs`（豁免表加 feed-blob 两项；核对补登 pdsync-attachment-req/resp）
- `core/src/p2p/node/mod.rs`（`P2pEvent::FeedReceived` 变体）
- `core/src/plugin/host_env.rs`（`feed.deliver`/`feed.pull` capability + 权限映射 + `feed_limiter` 共享格）
- `core/src/kernel/feed/mod.rs`（`FeedDeliverRateLimiter`：deliver 调用级限流，每 (space,pluginId) 60s 内 10 次，内核单点）
- `core/src/kernel/feed_ops.rs`（`feed_deliver_shared`/`feed_pull_shared` 共享门面 + `spawn_feed_deliveries_impl` 提取 + Kernel 门面限流接线）
- `core/src/plugin/registry.rs` + `kernel/plugin_ops.rs`（`dispatch_feed` 路由 + `spawn_plugin_router` 接 FeedReceived）
- `core/src/data-mgmt/usage.rs`（`classifyKey` 增补 `feed:` / `dm:pending:` 前缀归类）
- blob 复用：`core/src/plugindata/blob.rs` 零改动

**壳层（app）**

- 新增 `app/src-tauri/src/commands/feed.rs` + `commands/mod.rs` / `lib.rs` 注册
- `app/src/api/types.ts`（`electronAPI.feed` 域 DTO）+ `command-map.ts`（通道映射）
- `app/src/plugin/sdk-browser.ts`（backend.feed）、`bridge-dispatcher.ts`（feed 模块注册 + `CALL_PERMISSIONS` + `VIEW_ALLOWED_CALLS` 裁剪）

**SDK 包**

- `code/packages/plugin-sdk/src/index.ts`（`PluginFeedAPI`、`PluginSDK.feed?`、`FeedMessage` 类型）
- `code/packages/plugin-sdk/src/bridge/client.ts`（feed 域 call 封装；onReceive 经既有 subscribe 通道 + topic 过滤）

**文档同步**

- `wiki/_Sidebar.md`（本文件入索引）、`wiki/architecture/plugins/README.md`
- `plugin_system.md`（SDK 模块表 + 权限表增补）、实施完成后回写 p2p-dm 状态行
