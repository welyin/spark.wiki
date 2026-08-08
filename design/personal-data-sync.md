# 个人数据同步设计（数据库层向量时钟）

> 状态：设计已定稿（未实现）。
> 相关文档：[同步与存证](sync-and-evidence)（组织域集合策略与存证体系）、[data-mgmt](data-mgmt)（存储 key 布局）、[p2p-messages](p2p-messages)（dm 信封线形）。

## 1. 背景与动机

### 1.1 现状：功能层逐个信封

当前同账号多设备同步是在各功能层逐个开发的定制信封（均定义于 `core/src/kernel/dm_envelope.rs`）：

| 信封 kind | 同步内容 | 裁决方式 |
| --- | --- | --- |
| `device-sync` | 设备清单（`device:{peerId}`） | 记录级 LWW |
| `profile-sync` | 个人资料（身份文件中的 nickname/avatar 等） | 记录级 LWW + 握手回发 |
| `contact-sync` | 朋友/好友申请 + 标签/分组/拉黑 | 记录级 LWW + 整域版本 LWW（`ct:sync-meta`） |
| `conv-sync` | 会话外壳与元数据（置顶/免打扰/草稿） | `metaUpdatedAt` LWW |
| org-pull / org-share | 组织数据（`org:meta:*`） | 四版本号反熵对账 |

### 1.2 问题

1. **重复造轮子**：每类数据都要单独定义快照格式、裁决规则、握手/回发状态机、断线重发逻辑，新增一类个人数据就要再写一遍。
2. **口径漂移**：各信封的裁决规则不一致（记录级 LWW / 整域版本 LWW / 版本号对账），删除传播能力参差不齐（标签整域替换可传播删除，朋友记录删除则没有 tombstone）。
3. **删除既不传播、又会复活**：`remove_friend` 是硬删除（无 tombstone），对端设备的现存记录会在下次快照推送时被本机当作"新记录"重新应用——已删除的联系人悄然回归。会话、组织数据同样没有删除传播能力。
4. **概念错位**：组织数据本质也是个人数据——组织记录存储在本机 sled（`org:meta:*`），同账号的另一台设备同样需要它。"个人空间"与"组织空间"是 UI 视图划分，不是数据归属划分。

### 1.3 决策

- **个人数据 = 同一 rootId 名下的全量本地数据**（含个人空间数据与组织数据）。同账号多设备构成一个**完全信任的副本组**，应做全量备份式同步。
- **同步下沉到数据库层**：所有个人域记录统一携带版本向量元数据，用一套统一的反熵协议做 diff 与拉取，功能层只负责"写本地"，不再各自实现同步信封。
- **例外：消息历史只同步最近窗口**（见 §6），不做全量回溯。

## 2. 核心概念

### 2.1 个人域（personal domain）

- 个人域由 **rootId** 唯一标识；域成员 = 该 rootId 下已配对的全部设备。
- 域内设备**完全互信**：信封验签通过（from == 自己 rootId）即视为合法写入来源，无权限分级。
- **隐私边界**：个人域同步流量只在配对设备之间直连（dm 协议），不经过、不停留在任何组织成员或其他节点上。这与组织域同步（org-pull，面向组织成员）是两条正交通道。

### 2.2 设备身份与 nodeId

- 版本向量的 nodeId 使用**设备 p2p peerId**（每设备唯一、稳定，已存于 `p2p:identity:privateKey`）。
- 设备清单本身（`device:*`）也纳入个人域同步，使新设备能被其他设备发现——这是副本组的"成员列表"。

## 3. 同步范围

### 3.1 纳入个人域同步的数据

| 数据类别 | key 前缀 / 位置 | 裁决粒度 | 说明 |
| --- | --- | --- | --- |
| 个人资料 | 身份文件（`IdentityPayload`） | 整记录向量时钟 | profile-sync 被取代；身份文件其余字段（密钥等）永不同步 |
| 设备清单 | `device:{peerId}` | 记录级 | 副本组成员列表 |
| 朋友 / 好友申请 | `ct:friend:*`、`ct:req:in:*`、`ct:req:out:*` | 记录级（含 tombstone） | 取代 contact-sync 记录级部分 |
| 标签 / 分组 / 拉黑 | `ct:tags`、`ct:groups`、`ct:blocked:*` | 记录级（拆分存储，见 §5.3） | 整域版本 LWW 废弃，删除可传播 |
| 组织空间联系人 | `ct:org:{orgId}:*` | 记录级 | 组织视图的个人侧数据 |
| 会话元数据 | `msg:conv:{space}:*` | 记录级 | 取代 conv-sync；**`unread_count` 不同步**（每设备独立） |
| 消息历史 | `msg:item:*` / `msg:byid:*` | append-only + 撤回标记 | **仅最近窗口**，见 §6 |
| 组织数据 | `org:meta:*`、`org:inv:in:*`、`org:inv:out:*` | 记录级 | 自设备间通道并入个人域；org-pull 仍保留用于组织成员间 |
| 应用消息 | `msg:app:*` | append-only | 随消息窗口规则 |
| 个人插件文档 | `doc:personal:*`（未来） | 集合级（复用 syncStrategy） | 存储层统一后自然获得 |

### 3.2 明确排除的数据

| 数据 | 原因 |
| --- | --- |
| `p2p:*`（节点密钥、peer 活跃记录、同步记账） | 设备本地状态，跨设备无意义甚至有害（密钥泄露） |
| `org:tx:*` | 纯本地审计日志，现有口径即不传播 |
| `doc:system:*`、`doc:evidence:*` | 组织域系统数据，走组织域通道 |
| `meta:*`（组织域文档同步元数据） | 随 `doc:plugin:*` 走组织域通道 |
| 代理/市场等 `*.json` 配置文件 | 设备本地偏好，一期不同步（如需可后续以单记录形式纳入） |
| 会话 `unread_count` | 已读状态是设备本地语义（已读回执走 `read` 信封，正交） |

## 4. 存储层改造

### 4.1 统一元数据

复用现有 `core/src/sync/meta.rs` 的 `VersionVector` / `DocMeta` / `compare_version_vectors` / `merge_version_vectors`，为个人域每类记录定义 meta key：

```
pmeta:{category}:{recordKey}  →  DocMeta { vv, ts, nodeId, tombstone? }
```

- `pmeta:` 与组织域的 `meta:` 前缀区分开，避免与组织域 purge/水位线逻辑互相干扰。
- 个人资料（存在身份文件而非 sled）的 meta 单独存于 `pmeta:profile:self`。

### 4.2 写入路径收敛

- 内核所有个人域写入入口（contact_ops / message_ops / org service / profile / device）统一改走 `put_personal(record_key, value)`：自动 bump 本设备 nodeId 的向量计数、写 meta、落记录，同一 batch 提交。
- **远端应用入口** `apply_personal_remote(record_key, value, RemoteMeta)`：向量比较（Local / Remote / Concurrent / Equal）→ Concurrent 按 ts 的 LWW 裁决 → 胜出才落地；tombstone 落地为 meta 删除标记。**这与组织域 `apply_remote_update` 的 LWW 路径是同一套语义**，只是作用域不同。

### 4.3 nodeId 计数器

- 每设备对自身 nodeId 的计数器单调递增（可在 meta 内现取现加，无需单独持久化——`vv[self] + 1` 即可，因为本设备写的记录 meta 里已含最新值）。

## 5. 同步协议（pdsync）

复用 org-pull 的反熵模式，信封走 dm 直连（`from == to == 自己 rootId`，验签与新鲜度窗口沿用现有规则）。三个 kind：

### 5.1 `pdsync-hello`（摘要交换）

连接建立 / 保活跳变时互发：

```json
{
  "categories": {
    "ct:friend": { "vv": {"<peerIdA>": 12, "<peerIdB>": 3} },
    "msg:conv":  { "vv": {"<peerIdA>": 40} },
    "org:meta":  { "vv": {"<peerIdA>": 7} }
  },
  "msgWindow": { "maxAgeMs": 2592000000, "maxPerConv": 500 },
  "attachmentPolicy": "eager"
}
```

- 每个 category 携带本机该域版本向量的**合并上界**（逐 nodeId 取 max 折叠成一个 vv 摘要，无需逐记录交换）。
- `msgWindow` 声明本机的消息窗口参数（接收能力），**每设备可配**（见 §6）。
- `attachmentPolicy` 声明本机的附件接收策略：`eager`（随同步全量拉取，PC 默认）/ `lazy`（只收消息元数据，附件用户点击时才拉取，手机端默认），见 §6.1。

### 5.2 `pdsync-need`（diff 请求）

收到 hello 后逐 category 比对：

- 对端摘要中 `vv[x] > 本地折叠vv[x]` 的类别 → 本地落后，发 `pdsync-need { category, knownVv }`；
- 对端落后 → 主动推 `pdsync-data`（即发即忘，与 org-share 推送同理）；
- 相等 → 不动（无 ping-pong）。

### 5.3 `pdsync-data`（数据传输）

```json
{
  "category": "ct:friend",
  "records": [
    { "key": "ct:friend:<rootId>", "value": {...}, "meta": {"vv": {...}, "ts": 1, "nodeId": "...", "tombstone": false} }
  ],
  "batchSeq": 3, "batchTotal": 5
}
```

- 逐条携带 `RemoteMeta`，接收方逐条 `apply_personal_remote`（幂等，重复推送被向量去重）。
- 大数据量分批；单批体积设上限（沿用 dm 信封体积约束）。
- **标签/分组/拉黑拆分为逐条记录**：存储层从 `ct:tags`（单 key 数组）拆为 `ct:tag:{tagId}` 等，使每条独立携带向量、删除经 tombstone 传播，废弃 `ct:sync-meta` 整域版本号。

## 6. 消息历史的窗口同步

消息历史**只同步最近窗口**，不做全量回溯（避免新设备首次同步拉取数年历史、移动端存储膨胀）。

- **窗口参数每设备可配**：默认每会话最近 **500 条**且 **30 天**；设置页提供"消息同步范围"选项（7 天 / 30 天 / 半年 / 全部）。两台设备窗口不同时，发送方按**对端在 `pdsync-hello` 中声明的窗口**裁剪——手机声明 7 天就只收 7 天，PC 声明"全部"就能逐步攒齐完整历史。
- 存储层天然支持：`msg:item:{space}:{convId}:{createdAt:013}:{msgId}` 主键字典序即时间序，窗口 = 前缀倒序扫描取前 N 条 + 下界时间过滤。
- **窗口是"发送方裁剪"而非"接收方删除"**：对端只推窗口内消息；接收方已有的窗口外旧消息**不删**（个人域同步只做合并，不做收缩）。
- 消息按 append-only 处理：以 msgId 为记录键，`msg:byid:` 索引随记录一并重建；重复消息幂等去重。
- **撤回传播**：`recalled` 标记作为该消息记录的一次普通更新（向量 bump），走统一裁决——撤回晚于原消息必然胜出。
- 新设备首次同步即获得各会话最近窗口，足以覆盖"换机续聊"场景；窗口选"全部"的设备可收齐完整历史。

### 6.1 附件（图片/文件本体）的按设备策略

消息记录（含附件元数据：文件名、大小、类型、内容哈希）在所有设备间正常同步；**附件二进制本体**按 `pdsync-hello` 声明的 `attachmentPolicy` 区别处理：

| 策略 | 适用端 | 行为 |
| --- | --- | --- |
| `eager` | PC（默认） | 同步消息后自动从对端拉取全部附件本体，**最大程度保存数据**——PC 是个人域的"全量备份点" |
| `lazy` | 手机端（默认） | 只收消息元数据，UI 正常显示"这里有一张图片/一个文件"占位；用户点击时才从在线的配对设备拉取本体并落盘 |

- 附件以**内容哈希**寻址（与消息元数据中的哈希校验一致），拉取后验证；
- 按需拉取走单独的 `pdsync-attachment` 请求/响应信封（带签名），可从任一持有该附件的在线配对设备获取；
- 手机端点击时若无任何持有设备在线 → 提示"附件暂不可用，稍后在有设备在线时重试"，不丢消息记录本身。

## 7. 与现有机制的关系

| 现有机制 | 去向 |
| --- | --- |
| `contact-sync` / `conv-sync` / `profile-sync`（自设备方向） | **废弃**，由 pdsync 统一承载 |
| `profile-sync`（朋友互推方向） | **保留**——朋友间资料推送是社交协议，不属于个人域 |
| `device-sync` | 废弃，设备清单并入 pdsync（且成为发现副本组成员的手段） |
| org-pull / org-share | **保留**，但自设备候选逻辑可简化：组织数据在自设备间由 pdsync 兜底，org-pull 聚焦组织成员间 |
| `ct:sync-meta` 整域版本号 | 废弃（标签等拆记录后由逐条向量取代） |
| 自设备保活（`maintain_self_device_link`） | 保留并简化：断→连跳变时改发 `pdsync-hello`，不再逐个发四路快照 |

## 8. 安全与隐私红线

1. pdsync 信封只接受 `from == 自己 rootId` 且验签通过（现有自设备 claim 规则），其他任何来源直接丢弃；
2. 配对设备完全信任是**前提假设**：设备配对（二维码/助记词恢复）即授予全部个人数据访问权；撤销设备 = 从 `device:` 清单删除（tombstone 传播），被撤销设备持有的历史数据不追回（物理不可行，与换机备份语义一致）；
3. 个人域数据永不进入组织域同步流量，反之亦然；
4. 密钥材料（身份文件私钥、`p2p:identity:privateKey`）永不同步。

## 9. 分期计划

| 阶段 | 内容 |
| --- | --- |
| P1 | 存储层：`pmeta:` 元数据 + `put_personal` / `apply_personal_remote`；联系人四域（朋友/申请/标签/分组/拉黑）迁入，废弃 contact-sync |
| P2 | 会话元数据 + 个人资料迁入，废弃 conv-sync / profile-sync（自设备方向） |
| P3 | pdsync 三信封协议 + 摘要反熵；保活改发 hello |
| P4 | 消息窗口同步（append-only + 撤回传播 + byid 索引重建） |
| P5 | 组织数据（`org:meta:*`、邀请记录）迁入；org-pull 自设备候选简化 |
| P6 | （未来）`doc:personal:*` 个人插件文档，复用集合级 syncStrategy |

每阶段保持新旧通道**并存一个版本**，对端不支持 pdsync 时回退旧信封，灰度完成后移除旧通道。

## 10. 已定决策与未决问题

已定：

- ~~窗口参数是否每设备可配~~ → **可配**，设置页提供选项，握手经 `msgWindow` 声明（§6）；
- ~~附件本体如何同步~~ → **按设备策略**：PC `eager` 全量拉取做备份点，手机 `lazy` 点击时才下载（§6.1）。

未决：无。以下两项按建议口径定案：

- ~~tombstone 保留期~~ → **沿用组织域 90 天口径**（假设设备最长离线窗口为 90 天）；`data-mgmt` 的每日 cleanup 扩展扫描 `pmeta:` 前缀，tombstone 到期即清。风险已知：离线超 90 天的设备重推旧记录可能使已删数据复活，接受此取舍；
- ~~大组织记录是否流式化~~ → **P5 只做按条分批**；`pdsync-data` 预留 `chunk/totalChunks` 分片字段但不实现，待实际出现超 dm 信封体积上限的单条组织记录时再补充分片机制，避免过度设计。
