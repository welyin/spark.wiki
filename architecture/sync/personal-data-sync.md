# 个人数据同步设计（数据库层向量时钟）—— 核心设计

> 状态：P1–P5 已实现并联调通过（2026-08）。删除传播后经联调实证改为**删除日志**驱动（§5.6），原文档的墓碑推送/GC 口径已被取代处均已标注。
> 相关：消息窗口同步见 [personal-data-sync-windows](personal-data-sync-windows)；分期与存量决策见 [personal-data-sync-phases](personal-data-sync-phases)。[同步与存证](sync-and-evidence)（组织域集合策略与存证体系）、[组织数据同步](org-data-sync)（账号角色模型）、`data-mgmt`（已迁 code 仓库 docs/protocol/foundation/）（存储 key 布局）。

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
| 消息历史 | `msg:item:*` / `msg:byid:*` | append-only + 撤回标记 | **仅最近窗口**，见消息窗口同步 |
| 组织数据 | `org:meta:*`、`org:inv:in:*`、`org:inv:out:*` | 记录级 | 自设备间通道并入个人域；org-pull 仍保留用于组织成员间 |
| dm_e2e 会话密钥表 | `dm:e2e:key:{peerRootId}`（S2，social-feed §4.1） | 记录级（含历史密钥） | 同一 rootId 的多台设备经 pdsync 共享同一份 1:1 会话密钥（离线密文换钥后仍可解）；密钥永不进组织流量 |
| 应用消息 | `msg:app:*` | append-only | 随消息窗口规则 |
| 个人插件文档 | `doc:personal:*`（P6） | 声明式（见插件数据声明式 API） | 存储层统一后自然获得 |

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
| `p2p:*`（节点密钥、peer 活跃记录、同步记账） | 设备本地状态，跨设备无意义甚至有害 |
| `org:tx:*` | 纯本地审计日志 |
| `doc:system:*`、`doc:evidence:*` | 组织域系统数据 |
| `meta:*`（组织域文档同步元数据） | 随 `doc:plugin:*` 走组织域通道 |
| 代理/市场等 `*.json` 配置文件 | 设备本地偏好 |
| 会话 `unread_count` | 已读状态是设备本地语义 |
| `ct:friend:{my_root_id}`（自 FriendRecord） | 自记录的 `peer` 是**设备相对值**（指向「对方设备」），跨设备互灌会因同键不同 nodeId 判为 Concurrent→LWW 互相覆盖，双双自指污染 |

**自 FriendRecord 对称排除不变式**：`ct:friend:{my_root_id}` 永不参与 pdsync 互灌——折叠（`collect_category_vv`/`collect_all_categories`）、增量（`collect_incremental`/`collect_tombstones_after`）、落库（`handle_pdsync_data`）三条路径对称排除，含墓碑。排除键两侧相同（同 rootId → 同键），故折叠 vv 两侧一致、无伪 diff。该键仍本地保留、仍写 pmeta（本地可寻址对端设备），仅不外发。实现：`core/src/sync/pdsync.rs`、`core/src/kernel/inbound_dm/pdsync.rs`；测试：`pdsync/tests.rs` 的 `self_friend_record_excluded_from_sync` / `self_friend_tombstone_excluded_from_incremental`。

**写侧自指断言（方案 C 固化）**：除三路径对称排除外，写自 FriendRecord 的入口统一加「写入的 peer 不得 == 本机节点 id」防护——`reject_self_pointing_peer`（`core/src/kernel/inbound_dm.rs`）在 `merge_friend_record` / `handle_self_friend_request` / QR 恢复配对 `recover_backup_pair_peer`（`core/src/kernel/identity/login.rs`）三处对即将写入的 peer 判自指：若 `peer_id == node_id`（p2p 运行中即本机 peerId）即打 `eprintln!` 日志并拒绝写入（保留原值/留空），正常「peer 指向对方设备」不受影响。`handle_friend_accept` 经 `merge_friend_record` 自动获得该防护。入站闸门 `handle_pdsync_data` 对旧版本对端仍可能推送的自键打日志丢弃（`[PDSYNC_DATA] drop peer-pushed self FriendRecord`）。配套 `kernel_pdsync_inbound.rs` 的 `pdsync_inbound_gate_drops_self_friend_record_and_tombstone`（方案 A 字节级回归锚点：普通记录 + 墓碑两形态，自记录保持原值、pmeta 不推进）；写侧防护另有 `reject_self_pointing_peer` 单测（inbound_dm.rs）与 `self_friend_request_with_self_pointing_peer_is_rejected`（自指 friend-request：记录不污染、priority 不含本机、auto_accept 不回发）。

## 4. 存储层改造

### 4.1 统一元数据

复用现有 `core/src/sync/meta.rs` 的 `VersionVector` / `DocMeta` / `compare_version_vectors` / `merge_version_vectors`，为个人域每条记录定义 meta key：

```
pmeta:{recordKey}  →  DocMeta { vv, ts, nodeId, tombstone? }
```

- key 直接由记录 key 加 `pmeta:` 前缀得到（**不含 category**——category 通过前缀匹配推断）。例如 `ct:friend:<rootId>` 的 pmeta 是 `pmeta:ct:friend:<rootId>`。
- `pmeta:` 与组织域的 `meta:` 前缀区分开，避免与组织域 purge/水位线逻辑互相干扰。
- P1 已实现于 `core/src/sync/personal.rs`：`put_personal` / `apply_personal_remote` / `delete_personal` / `get_personal_meta`。

### 4.2 写入路径收敛

- 内核所有个人域写入入口（contact_ops / message_ops / org service / profile / device）统一改走 `put_personal(record_key, value)`：自动 bump 本设备 nodeId 的向量计数、写 meta、落记录，同一 batch 提交。
- **远端应用入口** `apply_personal_remote(record_key, value, RemoteMeta)`：向量比较（Local / Remote / Concurrent / Equal）→ Concurrent 按 ts 的 LWW 裁决 → ts 相等时按 **nodeId 字典序** 兜底（确保所有设备收敛到同一结果）；tombstone 落地为 meta 删除标记。

### 4.3 nodeId 计数器

- 每设备对自身 nodeId 的计数器单调递增，由节点全局分配器 `p2p:vvseq:{nodeId}` 逐次 +1 持久化分配（个人域/组织域共享一条单调序列，跨进程重启不回退；初始种子为存量 pmeta 扫描）。早期版本的「meta 内现取现加 `vv[self] + 1`」是 per-key 计数口径，已随 Z.4 修复废弃（2026-09 协议守护会签时回写；org 域同口径修复见 [org-vv-fix](org-vv-fix)）。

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
- `msgWindow` 声明本机的消息窗口参数（接收能力），**每设备可配**（见消息窗口同步）。
- `attachmentPolicy` 声明本机的附件接收策略：`eager`（随同步全量拉取，PC 默认）/ `lazy`（只收消息元数据，附件用户点击时才拉取，手机端默认）。
- `dlogAck` 声明本机已收讫**对端**删除日志的最大序号（§5.6），对端据此停推已确认墓碑并推进 GC 水位。

### 5.2 `pdsync-need`（diff 请求）

收到 hello 后逐 category 比对：
- 对端摘要中 `vv[x] > 本地折叠vv[x]` 的类别 → 本地落后，发 `pdsync-need { category, knownVv }`；
- 对端落后 → 主动推 `pdsync-data`（即发即忘）；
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
- 墓碑记录（`value: null` + `meta.tombstone: true`）额外携带 `dseq`（发送方删除日志序号），接收方据以回执 `dlogAck`。

### 5.6 删除日志（delete journal）——墓碑的推送与回收

> 联调实证后新增，**取代**原"墓碑随 need→data 的 vv 比大小增量采集"与 §10 的"tombstone 90 天保留"决策。

**原方案缺陷**：墓碑沿用普通记录的 vv 比较判定，而折叠 vv 只保留 `nodeId → 最大序号` 一个维度——对端折叠摘要声明"见过本 nodeId 第 N 次写"推不出"知道 key K 被删"，墓碑 vv 必然 ≤ 该 nodeId 的折叠峰值，被判"已覆盖"而永不推送。

**现方案**：删除作为独立事实显式传播，与折叠 vv 解耦。

- **日志**：每条删除追加 `dlog:entry:{seq:016} → recordKey`，`dlog:seq` 持本机单调序号；
- **回执**：接收方记录 `dlog:seen:{peerId}`，收到墓碑后**立即回发 need 携带 `dlogAck`**；
- **推送**：`seq > 对端 dlogAck` 的日志条目随 data 推送，**不参与 vv 比大小**；
- **重发**：发送方推过墓碑后等回执，5s/15s 水位未覆盖则整批重发；
- **即时触发**：本地删除完成后立即向已连接自设备补发 hello（1s 防抖 + 尾随补发）；
- **严格 GC**：日志条目 `seq ≤ min(设备清单中各设备的水位)` 才可清理；墓碑 pmeta **永久保留**（防复活）；
- **升级迁移**：journal 引入前的既有墓碑 pmeta 在存储打开时一次性补登；
- **设备绑定**：`DeviceRecord.deviceUid` 标识物理设备，GC 等待集合可靠。

实现：`core/src/sync/dlog.rs`、`core/src/sync/pdsync.rs`、`core/src/kernel/inbound_dm/pdsync.rs`、`core/src/kernel/host/dm_handler/replies.rs`、`core/src/kernel/org_sync/tick.rs`。

## 6. 安全与隐私红线

1. pdsync 信封只接受 `from == 自己 rootId` 且验签通过，其他任何来源直接丢弃；
2. 配对设备完全信任是**前提假设**：设备配对即授予全部个人数据访问权；撤销设备 = 从 `device:` 清单删除（tombstone 传播），被撤销设备持有的历史数据不追回；
3. 个人域数据永不进入组织域同步流量，反之亦然；
4. 密钥材料（身份文件私钥、`p2p:identity:privateKey`）永不在设备间同步；可展示的个人资料与密钥材料**物理分离**。
