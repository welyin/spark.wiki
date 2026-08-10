# 个人数据同步设计（数据库层向量时钟）

> 状态：P1–P5 已实现并联调通过（2026-08）。删除传播后经联调实证改为**删除日志**驱动（§5.6），原文档的墓碑推送/GC 口径已被取代处均已标注。
> 相关文档：[同步与存证](sync-and-evidence)（组织域集合策略与存证体系）、[组织数据同步](org-data-sync)（账号角色模型，org scope 驻留语义）、[data-mgmt](data-mgmt)（存储 key 布局）、[p2p-messages](p2p-messages)（dm 信封线形）。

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
| 个人资料 | `profile:self`（sled 明文） | 整记录向量时钟 | profile-sync 被取代；昵称/头像/性别/地区/签名等可展示字段走 pdsync；密钥材料留在加密身份文件中，永不同步 |
| 设备清单 | `device:{peerId}` | 记录级 | 副本组成员列表 |
| 朋友 / 好友申请 | `ct:friend:*`、`ct:req:in:*`、`ct:req:out:*` | 记录级（含 tombstone） | 取代 contact-sync 记录级部分 |
| 标签 / 分组 / 拉黑 | `ct:tag:{tagId}`、`ct:group:{tagId}`、`ct:blocked:{rootId}` | 记录级（拆分存储，见 §5.3） | 整域版本 LWW 废弃，删除可传播 |
| 组织空间联系人 | `ct:org:{orgId}:*` | 记录级 | 组织视图的个人侧数据 |
| 会话元数据 | `msg:conv:{space}:*` | 记录级 | 取代 conv-sync；**`unread_count` 不同步**（每设备独立） |
| 消息历史 | `msg:item:*` / `msg:byid:*` | append-only + 撤回标记 | **仅最近窗口**，见 §6 |
| 组织数据 | `org:meta:*`、`org:inv:in:*`、`org:inv:out:*` | 记录级 | 自设备间通道并入个人域；org-pull 仍保留用于组织成员间 |
| 应用消息 | `msg:app:*` | append-only | 随消息窗口规则 |
| 个人插件文档 | `doc:personal:*`（P6） | 声明式（§11：scope/accounts/devices/merge） | 存储层统一后自然获得 |

### 3.1.1 个人资料与身份文件的物理分离

当前个人资料（昵称/头像/性别/地区/签名）混在加密身份文件中，与私钥、共享密钥等凭据材料绑死，导致 Kernel 锁定时无法 diff 和同步。

**决策**：将个人资料从 `IdentityPayload` 中拆出，作为 sled 明文 `profile:self` 独立存储，走 pdsync 协议与其他个人数据统一同步。理由：

| 层面 | 说明 |
| --- | --- |
| **安全性** | 昵称/头像/签名本来就是对外展示的公开信息，无需加密保护；凭据（私钥/密钥）仍由身份文件 AES 加密，物理隔离 |
| **可同步性** | 资料在 sled 明文 → Kernel 锁定时也能读写 meta、做 diff → 后台自动同步 |
| **一致性** | 资料走同一套向量时钟裁决，多设备编辑冲突自动解决 |

身份文件职责缩窄为**凭据容器 + 换机备份载体**：日常运行时身份文件只管密钥；导出/恢复备份时才携带 profile 属性，保证换机不丢资料。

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

复用现有 `core/src/sync/meta.rs` 的 `VersionVector` / `DocMeta` / `compare_version_vectors` / `merge_version_vectors`，为个人域每条记录定义 meta key：

```
pmeta:{recordKey}  →  DocMeta { vv, ts, nodeId, tombstone? }
```

- key 直接由记录 key 加 `pmeta:` 前缀得到（**不含 category**——category 通过前缀匹配推断，见 §5.3）。例如 `ct:friend:<rootId>` 的 pmeta 是 `pmeta:ct:friend:<rootId>`。
- `pmeta:` 与组织域的 `meta:` 前缀区分开，避免与组织域 purge/水位线逻辑互相干扰。
- P1 已实现于 `core/src/sync/personal.rs`：`put_personal` / `apply_personal_remote` / `delete_personal` / `get_personal_meta`。

### 4.2 写入路径收敛

- 内核所有个人域写入入口（contact_ops / message_ops / org service / profile / device）统一改走 `put_personal(record_key, value)`：自动 bump 本设备 nodeId 的向量计数、写 meta、落记录，同一 batch 提交。
- **远端应用入口** `apply_personal_remote(record_key, value, RemoteMeta)`：向量比较（Local / Remote / Concurrent / Equal）→ Concurrent 按 ts 的 LWW 裁决 → ts 相等时按 **nodeId 字典序** 兜底（确保所有设备收敛到同一结果）；tombstone 落地为 meta 删除标记。**这与组织域 `apply_remote_update` 的 LWW 路径是同一套语义**，只是作用域不同，额外增加了 nodeId tiebreaker。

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
  "attachmentPolicy": "eager",
  "dlogAck": 42
}
```

- 每个 category 携带本机该域版本向量的**合并上界**（逐 nodeId 取 max 折叠成一个 vv 摘要，无需逐记录交换）。
- `msgWindow` 声明本机的消息窗口参数（接收能力），**每设备可配**（见 §6）。
- `attachmentPolicy` 声明本机的附件接收策略：`eager`（随同步全量拉取，PC 默认）/ `lazy`（只收消息元数据，附件用户点击时才拉取，手机端默认），见 §6.1。
- `dlogAck` 声明本机已收讫**对端**删除日志的最大序号（§5.6），对端据此停推已确认墓碑并推进 GC 水位；缺省视为 0（旧版本对端自然兼容，全量推墓碑，落库幂等无害）。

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
    { "key": "ct:friend:<rootId>", "value": {...}, "meta": {"vv": {...}, "ts": 1, "nodeId": "...", "tombstone": false} },
    { "key": "ct:friend:<rootId2>", "value": null, "meta": {"vv": {...}, "ts": 2, "nodeId": "...", "tombstone": true}, "dseq": 42 }
  ],
  "batchSeq": 3, "batchTotal": 5
}
```

- 逐条携带 `RemoteMeta`，接收方逐条 `apply_personal_remote`（幂等，重复推送被向量去重）。
- 大数据量分批；单批体积设上限（沿用 dm 信封体积约束）。
- **标签/分组/拉黑拆分为逐条记录**：存储层从 `ct:tags`（单 key 数组）拆为 `ct:tag:{tagId}` 等，使每条独立携带向量、删除经 tombstone 传播，废弃 `ct:sync-meta` 整域版本号。
- 墓碑记录（`value: null` + `meta.tombstone: true`）额外携带 `dseq`（发送方删除日志序号，§5.6），接收方据以回执 `dlogAck`。

### 5.6 删除日志（delete journal）——墓碑的推送与回收

> 联调实证后新增，**取代**原"墓碑随 need→data 的 vv 比大小增量采集"（§5.4 对应段）与 §10 的"tombstone 90 天保留"决策。

**原方案缺陷**：墓碑沿用普通记录的 vv 比较判定（`compare(墓碑vv, 对端knownVv)`），而折叠 vv 只保留 `nodeId → 最大序号` 一个维度——对端折叠摘要声明"见过本 nodeId 第 N 次写"推不出"知道 key K 被删"，墓碑 vv 必然 ≤ 该 nodeId 的折叠峰值，被判"已覆盖"而永不推送（删除不同步的实证根因）。

**现方案**：删除作为独立事实显式传播，与折叠 vv 解耦。

- **日志**：每条删除（本地 `delete_personal` / 远端墓碑合入接力）追加 `dlog:entry:{seq:016} → recordKey`，`dlog:seq` 持本机单调序号，与删除同 batch 提交；
- **回执**：接收方在 data 中按 `dseq` 记录 `dlog:seen:{peerId}`，收到墓碑后**立即回发 need 携带 `dlogAck`**；hello/need 均携带 `dlogAck`；
- **推送**：`seq > 对端 dlogAck` 的日志条目（且当前 pmeta 仍确为墓碑——删除后重建的记录不误推）随 data 推送，**不参与 vv 比大小**；折叠 vv Equal 时也按 ACK 游标补推未确认墓碑（Equal 可能由同 nodeId 其他记录撑起，不代表墓碑已送达）；
- **重发**：发送方推过墓碑后等回执，5s/15s 水位（`dlog:wm:{peerId}`）未覆盖则整批重发（落库 vv 幂等）；两轮仍无回执交反熵兜底——修复 data 帧落在对端重启窗口丢失后退化到分钟级的问题；
- **即时触发**：本地删除完成后立即向已连接自设备补发 hello（1s 防抖 + 尾随补发），不等 keepalive tick——删除传播从分钟级降到秒级；
- **严格 GC**：日志条目 `seq ≤ min(设备清单中除本机外各设备的水位)` 才可清理（**全员确认**）；设备被解绑（清单删除）即离开等待集合；无其他设备时全部可清（新设备从未拥有被删记录，不需要历史墓碑）。**墓碑 pmeta 本身永久保留**（防旧版本数据复活），GC 只清投递队列条目；
- **升级迁移**：journal 引入前的既有墓碑 pmeta 在存储打开时一次性补登（`dlog:migrated` 门控，幂等）；
- **设备绑定**：`DeviceRecord.deviceUid`（随机 128bit，本地持久化）标识物理设备；同 deviceUid 不同 peerId（重装/keypair 丢失）时旧 peerId 记录墓碑化替换——设备清单始终反映真实设备集合，GC 等待集合因此可靠。

实现：`core/src/sync/dlog.rs`（日志/回执/水位/GC）、`core/src/sync/pdsync.rs`（`collect_tombstones_after`）、`core/src/kernel/inbound_dm/pdsync.rs`（回执/水位推进）、`core/src/kernel/host/dm_handler/replies.rs`（ACK 重发）、`core/src/kernel/org_sync/tick.rs`（即时 hello）。

### 5.4 P3 实现决策（落地前补充）

**category 注册表**（静态常量，前缀 → 折叠语义）：
| category | key 前缀 | 说明 |
| --- | --- | --- |
| `ct:friend` | `ct:friend:` | 朋友记录 |
| `ct:req` | `ct:req:in:` / `ct:req:out:` | 好友申请（同一 category 折叠，键含 rootId 区分） |
| `ct:tag` | `ct:tag:` | 标签（独立记录，P1 已拆分） |
| `ct:group` | `ct:group:` | 分组（独立记录，P1 已拆分） |
| `ct:blocked` | `ct:blocked:` | 拉黑集合 |
| `device` | `device:` | 设备清单 |
| `profile:self` | `profile:self` | 本机个人资料（P2 迁入：昵称/头像/性别/地区/签名，单条记录） |
| `msg:conv` | `msg:conv:` | 会话元数据（P2 迁入后启用） |
| `msg:item` | `msg:item:` | 消息（P4 启用，走 §6 窗口；**不参与折叠**，见 §6.2） |
| `msg:app` | `msg:app:` | 应用消息（P4 启用，走 §6 窗口；**不参与折叠**，见 §6.2） |
| `org:meta` | `org:meta:` | 组织记录（P5，记录型逐条同步，见 §6.3） |
| `ct:org` | `ct:org:` | 组织空间数据（P5：成员 extra / req:out / tags / tree，见 §6.3） |
| `org:inv` | `org:inv:in:` / `org:inv:out:` | 组织邀请记录（P5，记录型，见 §6.3） |

- **hello 摘要折叠**：`collect_category_vv(storage, prefix)` 用 `merge_version_vectors` 对该前缀下所有 `pmeta:{key}` 逐条取 max，得到该 category 的合并上界 vv。O(记录数) 扫描，自设备记录量级小（朋友/标签/分组/设备百级），可接受。
- **diff 判定**（收 hello 后）：对每个 category，比较 `本地折叠vv` 与 `对端折叠vv`：
  - `remote > local` → 本地落后，回 `pdsync-need { category, knownVv }`，knownVv 填本地折叠 vv（对端据此只推本地缺失的增量，见下）；
  - `remote < local` → 本地领先，主动发 `pdsync-data` 推增量（即发即忘）；
  - 相等 → 不动。
- **need → data 的增量采集**：收到 `pdsync-need { category, knownVv }` 后，扫描该 category 前缀下所有记录，对每条 `pmeta` 做 `compare_version_vectors(pmeta.vv, knownVv)`，凡不是 `Local`/`Equal`（即 `Remote`/`Concurrent`，或本地有而 knownVv 无的 key）→ 纳入推送。**这天然把"对端缺的"筛出来**，不必逐条比较两侧集合。
- **`pdsync-data` 采集**：按 category 前缀 `scan`，逐条装 `{ key, value, meta }`，按 §6 dm 信封体积分批（`batchSeq`/`batchTotal`）。
- **灰度过与回退**：P3 上线时新旧通道**并存**。保活重连成功后，若 `from==自己` 的对端在握手窗口内回应了 `pdsync-hello`（证明支持 pdsync），则本轮及后续用 pdsync 三信封；否则回退旧 contact-sync/conv-sync/device-sync 快照。判定依赖"对端收到 hello 后必回 hello"的约束（§5.2 相等也回，仅用于能力探测）。
- **保活改发 hello**：`maintain_self_device_link` 断→连跳变时，不再逐个发四路快照，改发 `pdsync-hello`；对端回 hello 后按 diff 流程收敛。旧对端不回 hello → 回退旧快照（保持兼容）。



### 5.5 P2 实现决策（落地前补充）

**个人资料 `profile:self`（单条记录）**：
- `SyncableProfile` = 昵称/头像/性别/地区/签名（与身份文件资料字段同形，`ProfileInfo` 即可复用）。
- 写入路径：`Kernel::update_profile` / `update_profile_session` 在重封身份文件后，**额外**把资料写 `profile:self`（sled 明文）并 `put_personal`（bump pmeta）。身份文件仍是权威存储（换机备份/解锁源），sled 镜像仅为 pdsync 可读。
- 读取：`my_nickname` / 资料读取优先读 sled `profile:self`，缺失回退身份文件（保证存量）。
- 存量迁移：首次 unlock 时，若 sled 无 `profile:self` 且身份文件有资料 → 一次性写 sled。幂等。
- **入站应用**：收到 pdsync-data 携带 `profile:self`，LWW 裁决后除写 sled 外**同步回写身份文件**（`IdentityPayload` 内资料字段），保证两处一致、以 pdsync 水印为资料最新源。身份文件写入仍需密码重封 → 仅解锁态可回写；锁定态只更新 sled 镜像，下次 unlock 时以 sled 覆盖身份文件资料（`unlock` 时对比：身份文件资料 older → 用 sled 覆盖）。
- 隐私边界（§3.1.1）：`profile:self` 走 pdsync 仅自设备间；对朋友仍走既有 friend-profile 通道（不含隐私字段）。

**会话元数据 `msg:conv:{space}:{convId}`**：
- 写入路径：`MessageService` 的 conv 变更入口（`upsert_conversation`/置顶/免打扰/草稿等）统一走 `put_personal`（bump pmeta）。
- 键含 `{space}`；pdsync 仅同步 `space=="personal"` 的会话（组织/应用会话不走此通道）。category 前缀匹配 `msg:conv:personal:`。
- 消息驱动字段（`unread`/`last_message_*`/`updated_at` 由消息写入触发的字段）**不同步**——接收侧在 `apply_personal_remote` 合入时按 `merge_conv_meta` 合并，仅取同步字段（置顶/免打扰/草稿/显式 meta 字段）。
- conv-sync 旧信封保留（灰度回退），P2 后与 pdsync 并存，收敛一致。

## 6. 消息历史的窗口同步

消息历史**只同步最近窗口**，不做全量回溯（避免新设备首次同步拉取数年历史、移动端存储膨胀）。

- **窗口参数每设备可配**：默认每会话最近 **500 条**且 **30 天**；设置页提供"消息同步范围"选项（7 天 / 30 天 / 半年 / 全部）。两台设备窗口不同时，发送方按**对端在 `pdsync-hello` 中声明的窗口**裁剪——手机声明 7 天就只收 7 天，PC 声明"全部"就能逐步攒齐完整历史。
- 存储层天然支持：`msg:item:{space}:{convId}:{createdAt:013}:{msgId}` 主键字典序即时间序，窗口 = 前缀倒序扫描取前 N 条 + 下界时间过滤。
- **窗口是"发送方裁剪"而非"接收方删除"**：对端只推窗口内消息；接收方已有的窗口外旧消息**不删**（个人域同步只做合并，不做收缩）。
- 消息按 append-only 处理：以 msgId 为记录键，`msg:byid:` 索引随记录一并重建；重复消息幂等去重。
- **撤回传播**：`recalled` 标记作为该消息记录的一次普通更新（向量 bump），走统一裁决——撤回晚于原消息必然胜出。
- 新设备首次同步即获得各会话最近窗口，足以覆盖"换机续聊"场景；窗口选"全部"的设备可收齐完整历史。

### 6.2 P4 实现决策（落地前补充）

**消息与普通记录同步方式不同**：消息量大，逐条 `pmeta` 开销不可接受，故 `msg:item` 不走 `collect_incremental`（那依赖逐条 pmeta），改走**窗口快照**：

- **采集**：`collect_message_window(storage, conv_prefixes, remote_window)` 按对端 hello 声明的 `msgWindow`（默认 500 条 / 30 天）倒序扫描每会话消息，截取窗口内条目，逐条装入 `pdsync-data`（`category=msg:item`）。`msg:app` 同 window（会话前缀 `msg:app:`）。
- **幂等**：消息以 `msgId`（+ convId + createdAt）天然幂等；接收方落盘即覆盖，重复推送无害。`msg:byid:` 索引随落盘一并重建（无 pmeta 依赖）。
- **撤回传播**：窗口内已撤回消息以其最新记录（`recalled=true`）纳入窗口；接收方覆盖旧记录即完成撤回传播。撤回晚于原消息必然胜出（recalled 只增不减）。
- **不写消息 pmeta**：`msg:item`/`msg:app` 在 pdsync category 注册表中**排除**（不进 hello 折叠、不走 need→data 增量）。hello 仍携带 `msgWindow` 声明，但只作为窗口裁剪参数，不参与 vv 折叠。
- **窗口是发送方裁剪而非接收方删除**：接收方已有的窗口外旧消息不删（个人域同步只合并不收缩）。
- **需要时再迁**：消息从 sled 直接读，无需存量迁移（P4 上线后新窗口自然覆盖，开发期不考虑回填）。

### 6.3 P5 实现决策（落地前补充）

**组织数据迁入 pdsync**，分两类数据、两种处理：

| 数据 | key | 处理 |
| --- | --- | --- |
| 组织记录 | `org:meta:{orgId}` | 记录型，`put_personal` 逐条同步；删除走 tombstone |
| 组织成员附加资料 | `ct:org:{orgId}:extra:{rootId}` | 记录型（每成员一 key），`put_personal` 逐条同步 |
| 组织邀请（邀约） | `org:inv:in/out:{orgId}:{peer}` | 记录型，带 `updated_at`，`put_personal` 逐条同步 |
| 组织空间我发出的邀请 outbox | `ct:org:{orgId}:req:out:{id}` | 记录型，`put_personal` 逐条同步 |
| 组织标签 | `ct:org:{orgId}:tags`（数组） | **整域单 key**，作为单记录同步（整域替换，失去并发合并——组织标签变更频率低，可接受） |
| 组织分组树 | `ct:org:{orgId}:tree`（树） | **整域单 key**，作为单记录同步（整树替换，同标签） |

- **category 命名**：组织数据 category 带 org 维度，`hello` 摘要需按 org 折叠。新增动态 category 前缀匹配（不枚举 orgId，按 `org:meta:` / `ct:org:` 前缀）。
- **集合型（tags/tree）取舍**：整域单记录同步，不做个人空间式的拆记录迁移——组织成员由 org-pull 权威同步，tags/tree 仅自设备间弱一致即可；并发合并丢失风险接受（整域 LWW）。
- **org-pull 与 pdsync 分工**：org-pull 聚焦组织成员间（组织权威数据），pdsync 兜底自设备间（组织记录/成员资料/邀请/标签/树的个人视图）。两者数据重叠（如 `org:meta` 组织记录）时，pdsync 只做自设备间合并，不反向推给 org-pull。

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

### 7.1 收尾（灰度清理）决策

P1–P5 全部落地后，旧通道按"**能力探测驱动**"清理：

- **出站简化**：`send_self_snapshots` 只发 `pdsync-hello`，不再逐个发 device/profile/contact/conv 四路旧快照。
- **能力探测**：保活维护"对端是否支持 pdsync"标记。收到对端回发的 `pdsync-need`/`pdsync-data`（证明其解析了 hello）即置为 `支持`，此后只走 pdsync；若某自设备在握手窗口内从未回应 pdsync（判定为旧版本），回退为其发旧快照。
- **入站保留旧 kind 处理**：`pdsync-*` 与 `contact-sync`/`conv-sync`/`device-sync`/`profile-sync`（自设备方向）入站分支**全部保留**——跨版本安全：旧设备发来的旧信封仍可正常合入，新设备收到旧设备回退发的旧快照也能接受。清理只针对**出站主动推送**，入站兼容不动。
- **`profile-sync`（朋友互推方向）与 org-pull/org-share 不受影响**，属独立协议。

## 8. 安全与隐私红线

1. pdsync 信封只接受 `from == 自己 rootId` 且验签通过（现有自设备 claim 规则），其他任何来源直接丢弃；
2. 配对设备完全信任是**前提假设**：设备配对（二维码/助记词恢复）即授予全部个人数据访问权；撤销设备 = 从 `device:` 清单删除（tombstone 传播），被撤销设备持有的历史数据不追回（物理不可行，与换机备份语义一致）；
3. 个人域数据永不进入组织域同步流量，反之亦然；
4. 密钥材料（身份文件私钥、`p2p:identity:privateKey`）永不在设备间同步，且永不离开加密身份文件；可展示的个人资料（昵称/头像/性别/地区/签名）与密钥材料**物理分离**，资料存 sled 明文走 pdsync，凭据存加密身份文件。

## 9. 分期计划

| 阶段 | 内容 |
| --- | --- |
| P1 | 存储层：`pmeta:` 元数据 + `put_personal` / `apply_personal_remote`；联系人四域（朋友/申请/标签/分组/拉黑）+ 设备清单 `device:{peerId}` 迁入，废弃 contact-sync / device-sync |
| P2 | 个人资料 `profile:self` + 会话元数据 `msg:conv` 迁入 pdsync；前提：定义 `SyncableProfile`、改 `update_profile` 写 sled + 存量迁移（首次 unlock）、conv 写入走 `put_personal`、入站合入回写身份文件/`merge_conv_meta`；废弃 conv-sync / profile-sync（自设备方向，保留灰度回退） |
| P3 | pdsync 三信封协议 + 摘要反熵（category 注册表 / hello 折叠 / need→data 增量 / 灰度回退）；保活改发 hello；范围 = 已迁入的类别（联系人四域 + 设备），会话元数据待 P2 迁入后加入 |
| P4 | 消息窗口同步（append-only + 撤回传播 + byid 索引重建），含 `msg:item:*` 和 `msg:app:*`；消息走窗口快照（§6.2），排除于折叠 |
| P5 | 组织数据迁入 pdsync：记录型（`org:meta` / 成员 `ct:org:*:extra` / `org:inv` / `ct:org:*:req:out`）逐条 `put_personal` 同步；集合型（`ct:org:*:tags` / `ct:org:*:tree`）整域单记录同步（§6.3）；org-pull 自设备候选简化 |
| P6 | 插件数据声明式 API：`declareCollection`（scope/accounts/devices/merge）+ `save`/`delete` 统一入口 + 内建 blob（内容哈希寻址，全内核单一大文件策略），声明作为系统数据先行同步（见 §11） |

每阶段保持新旧通道**并存一个版本**，对端不支持 pdsync 时回退旧信封，灰度完成后移除旧通道（见 §7.1 收尾决策：出站只发 hello + 能力探测回退；入站保留旧 kind 兼容）。

## 10. 已定决策与未决问题

已定：

- ~~窗口参数是否每设备可配~~ → **可配**，设置页提供选项，握手经 `msgWindow` 声明（§6）；
- ~~附件本体如何同步~~ → **按设备策略**：PC `eager` 全量拉取做备份点，手机 `lazy` 点击时才下载（§6.1）。

未决：无。以下两项按建议口径定案：

- ~~tombstone 保留期~~ → ~~沿用组织域 90 天口径~~ **已被 §5.6 取代**：墓碑 pmeta **永久保留**（防复活，体积可忽略）；清理对象是删除日志条目，规则为"全员确认"严格 GC（设备清单以 deviceUid 绑定保持准确，解绑即离开等待集合）。无 90 天过期语义——长离线设备重连后仍能通过日志收到删除，不再存在"离线超期导致复活"的已知风险窗口；
- ~~大组织记录是否流式化~~ → **P5 只做按条分批**；`pdsync-data` 预留 `chunk/totalChunks` 分片字段但不实现，待实际出现超 dm 信封体积上限的单条组织记录时再补充分片机制，避免过度设计。

---

## 11. 插件数据的声明式存储与同步（P6 定稿）

> 动机：插件数据的两个天然维度（个人/组织 × PC/手机）基本决定其同步策略，
> 但让插件作者逐条理解两条同步通道是不可接受的。P6 将存储与同步封装为
> 声明式 API——**插件只声明一次数据集策略，之后只关心数据本身**。
> 面向插件开发者的接口权威说明（参数表/读写/权限/错误语义/迁移映射）见
> [插件数据 API](plugin-data-api)。

### 11.1 模型：策略是声明，不是调用参数

```ts
// 插件初始化时声明一次（不可变更）
declareCollection({
  name: "ai-chat:conversations",
  scope: "sync",              // sync（缺省）/ local；同步到自设备间还是组织内
                              // 由内核按运行空间处理，插件不感知 personal/org
  devices: "all",             // 通用：all（缺省）/ pc-backup / pc-only / mobile-only
  merge: "lww-record",        // lww-record / append-only / whole
  version: "1.0.0",           // 集合代际标签（字符串，建议 semver；见 11.4），缺省 "1"
  // org 专有轴：accounts（缺省 data-accounts，all-members 须显式）、
  // confidentiality（缺省 filtered；encrypted 见 org-data-sync §5——
  // 内核管加解密与密钥，插件只管授权名单）
});

// 之后所有读写不携带任何同步参数
save(collection, key, value);      // 版本化/墓碑/删除日志/触发全自动
del(collection, key);
const hash = saveBlob(bytes);      // 大文件内建处理（11.3）
readBlob(hash);                    // 懒拉取/校验由框架完成
```

同步参数不进 `save` 的原因：同一份数据的两个写入点传了不同策略，收敛即
损坏——策略必须跟着数据集走，不能跟着调用点走。

### 11.2 策略轴定义

- **scope**：`sync`（缺省）/ `local`——插件只表达同步/不同步；同步语义
  （自设备间 personal 还是组织内 org）由**内核按运行空间处理**，插件不感知：
  - 个人空间实例 + sync——自设备间（pdsync 完全信任副本组，§4.1）；
  - 组织空间实例 + sync——组织内同步，驻留范围由 accounts/devices 两轴决定，
    权限钩子与角色模型见 [组织数据同步](org-data-sync)；
  - `local`——不参与同步（等价于"是否同步=false"）；
- **驻留是两个正交维度**（早期单 residency 轴的拆分）：
  - **accounts**（org scope 专有；personal scope 隐含=自有账号）——驻留到
    哪些账号（详见 [组织数据同步](org-data-sync) §3）：
    - `data-accounts`（缺省）——**仅数据账号**全量驻留；普通成员不驻留，按需经
      插件权限钩子查询。默认最小扩散面；
    - `all-members`——组织内**所有成员账号**全量驻留（组织结构、
      组织通讯录、组织名称等元数据）；插件选择此值须显式声明；
  - **devices**（两个 scope 通用；设备类按 `DeviceRecord.os` 判定，
    Windows/macOS/Linux=pc，Android/iOS=mobile）——约束每个持有账号内部
    驻留到哪类设备：
    - `all`（缺省）——所有设备全副本；
    - `pc-backup`——PC eager 全量拉取做备份点，手机 lazy 按需取（现有
      attachmentPolicy 的泛化）；
    - `pc-only`——只驻留 PC 类设备，**随 PC 的备份导出走**（"只备份到
      PC"，不是"不备份"）；
    - `mobile-only`——只驻留手机类设备，随手机备份走。**罕用**：适用于
      端侧原生数据（拍照素材缓存/传感器采集/端侧插件运行态），枚举保留；
  - **驻留 ≠ 访问**：devices 只约束持久驻留；未驻留的设备经查询通道临时取
    （优先本账号其他设备，其次数据账号），本地缓存可淘汰；
- **merge**：`lww-record`（默认，逐条 vv+ts）/ `append-only`（日志、
  消息型）/ `whole`（整域 LWW，tags/tree 型低频数据）。三档封顶，
  不开放自定义合并函数。

### 11.3 大文件：内建 blob，全局单策略

- `saveBlob(bytes) → hash`：内容哈希寻址，记录中以 `{hash, name, size,
  mime}` 引用；`readBlob(hash)` 对调用方透明；
- **全内核唯一一套 blob 同步策略**，插件不可配：PC 类设备 eager 全量拉取
  （备份点），手机 lazy——记录先到、UI 占位，点击时经 `pdsync-attachment`
  从任一在线持有设备拉取并校验哈希；无持有设备在线时返回"暂不可用"，
  记录本身不丢；
- blob 的驻留跟随所属集合的 devices 轴（`pc-only` 集合的 blob 不上手机）；
- 附件消息设计（§6.1）即本策略的既有实例，P6 将其泛化为公共能力。

### 11.4 声明的生命周期

- **声明先行**：集合声明作为系统类记录经 pdsync 同步——对端合入数据前
  必须已知其策略（鸡生蛋问题的解法）；
- **代际内不可变更，升级 = 同名新代际**：同 name 同 version 策略冻结；
  改策略时以新版本号字符串重新声明（建议 semver；框架不解析语义，按声明
  时间定新旧），框架按 `name@v{version}` 管理独立命名空间（存储键/复制组/
  名单均按代际隔离）；读写默认作用于最新代际；迁移期插件显式读旧代际
  自行搬运（框架不做自动迁移）；迁移完成 `dropVersion` 清理旧代际——
  详见 [插件数据 API](plugin-data-api) §6；
- **撤回**：插件卸载时集合声明与数据的清理策略随插件生命周期设计定。

### 11.5 与架构收敛的关系

P6 API 是同步架构收敛（§5.6 之后）的用户界面：

```
插件/功能代码：declareCollection（一次）+ save/del/saveBlob
    ↓
存储中间件：put/delete 自动版本化、墓碑、删除日志（机械层，无业务语义）
    ↓
category 注册表：按声明查 merge 规则与事件（语义层，一张表）
    ↓
pdsync（personal 账号内 / org 账号间复制组）：通道对插件不可见
```

存量 category（`ct:friend`/`msg:conv` 等）逐项改写为注册表声明项，行为
不变、路径统一；新增一类数据 = 注册一行声明。org scope 的复制组划分
（全体成员 vs 仅数据账号）与权限钩子见 [组织数据同步](org-data-sync)。
