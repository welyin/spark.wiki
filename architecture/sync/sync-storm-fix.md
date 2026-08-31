# 同步风暴修复：旧同步通道退役与远端合入记账统一

> 状态：**已实施**（2026-08-13：路径 A 止血 + 对端记账下沉为底层 API `apply_snapshot_remote`/`delete_snapshot_remote`；用户拍板开发阶段不做旧通道退役，防线用始终打日志）。验证：core `cargo test --lib` 447 passed / 0 failed。改动待重新构建端验证。
>
> 追加：**§X（2026-08-15，设计中）**——入站合入走 raw 句柄，根治 `last_local_write_ms` 回环。**关键现状校正**：dm 入站 handler 当前**已接收裸 `SledStorage`**（`KernelHost`/`KernelDmHandler.storage`），入站合入天然不 touch `last_local_write_ms`，前文对端记账已覆盖 digest 路径；本节能把「入站必走裸存储」固化为结构不变量并补测试护栏。见 §X 全文。
> 相关：[个人数据同步核心设计](personal-data-sync)、[个人数据同步分期与迁移](personal-data-sync-phases)、[同步与存证设计](sync-and-evidence)。
> 协作方：本设计涉及 pdsync 底层写入路径与入站合入语义，属系统架构文档；不涉及具体 UI。

## 1. 问题定义

### 1.1 已确认的根因

contact-sync（旧同步通道）在**合入远端快照**时误用了本机写入路径 `put_personal(node_id=本机)`，导致：

- 合入行为被记成本机写入 → 本机版本向量分量被推进；
- `org_sync/tick.rs::local_personal_write_digest` 把该分量计入「本机写入摘要」；
- `maybe_send_steady_hello` 检测到摘要变化 → 发 `pdsync-hello` → 对端 diff → 回 `pdsync-data` → 对端合入（同样误用本机记账）→ **双向无限回环风暴**，手机端 tokio 事件循环被打满卡死。

### 1.2 要解决的问题

1. **立即止血**：杜绝 contact-sync / conv-sync / device-sync 合入远端快照时推进本机 vv 分量，消除双向风暴。
2. **合入语义统一**：所有远端/入站合入收敛到同一口径——远端合入必须「保留远端 vv / 用对端记账」，绝不推进本机分量。
3. **底层防回声**：把「合入识别/豁免」做进 pdsync 底层，而不是让每个调用方各自小心，避免未来再有人误用本机写路径。
4. **旧通道退役**：给出 contact-sync 的分级退役策略与过渡期兼容方案。

### 1.3 不解决的问题（明确排除）

- **不改对外协议线形**：contact-sync / conv-sync / device-sync 信封格式**不变**（仍是数组 + 整域版本号 / metaUpdatedAt / 记录体），避免动 wire format 引入跨版本风险。修复只发生在**入站合入的记账对象**上。
- **不重写 pdsync 反熵算法**：hello/need/data 三信封、删除日志、消息窗口、附件策略均不动。
- **orgq 语义污染**（`orgd:` 键）不在本次风暴路径（不在 pdsync CATEGORIES，不喂摘要），仅标记为可顺带修复的低优先级项，不阻塞本次。

## 2. 现状（立据）

### 2.1 正确参照：pdsync-data / orgsync-data 入站

两条**正确**的远端合入路径都走 `apply_personal_remote` / `apply_personal_remote_no_dlog`（`core/src/sync/personal.rs` L142/L181），**保留远端 vv、不推进本机分量**：

- `inbound_dm/pdsync.rs::handle_pdsync_data`（L304）逐条 `apply_personal_remote`；
- `inbound_dm/orgsync.rs::handle_orgsync_data`（L455）逐条 `apply_personal_remote_no_dlog`。

这两条路径天然防回声：远端合入的 pmeta 只含远端 vv 分量，本机 `local_personal_write_digest`（只累加**本机** nodeId 分量）不变。

### 2.2 错误路径：三条旧通道合入

| 通道 | 合入函数 | 记账现状 | 危害 |
| --- | --- | --- | --- |
| contact-sync | `contact/service/sync.rs::apply_contact_sync_snapshot` | 第2部分申请(L195)/第3部分标签/分组/拉黑(L233-292) 用 `put_personal`/`delete_personal(node_id=本机)`；第1部分朋友(L169) 走 `upsert_friend_pdsync` 裸写（安全） | **高危**，命中 `ct:req/ct:tag/ct:group/ct:blocked` CATEGORIES |
| conv-sync | `message/service.rs::upsert_conversation_pdsync`(L133) → L144 `put_personal`；`message/sync.rs::apply_conv_sync_snapshot`(L51) 合入传本机 node_id(L108-135) | 本机记账 | **高危**，命中 `msg:conv:personal:` |
| device-sync | `device/mod.rs::upsert_pdsync`(L334) → L342 `put_personal`；`device/mod.rs::apply_remote`(L504) 合入传本机 node_id | 本机记账 | **中危**，命中 `device:` |
| orgq | `inbound_dm/orgq.rs::apply_orgq_write`(L88) → L101 `put_personal` | 本机记账 | **低危**，键 `orgd:` 不在 CATEGORIES，不喂摘要，仅语义污染 |

> 注：`apply_conv_sync_snapshot` / `apply_remote` / `apply_contact_sync_snapshot` 均已有 `node_id` 形参——**修复只需在入站合入时把传入值从「本机」改为「对端」**，即可不推进本机分量。

### 2.3 风暴机制与「对端记账」为何能止

- `local_personal_write_digest`（`tick.rs` L674）逐条扫描 pmeta，只累加 **local_node_id** 分量的和。
- 本机记账 → 合入的每条记录都带本机分量 → 摘要变化 → 触发稳态 hello → 对端同样本机记账 → 对称回环。
- **对端记账**：合入时 bump **发送端设备**的 nodeId 分量。对端设备的 vv nodeId = 其 p2p peerId（`personal-data-sync.md` §2.2），即入站上下文的 `ctx.remote_peer_id`。合入后本机 pmeta 只含**对端**分量 → 本机摘要（只算本机分量）不变 → 不触发稳态 hello → **无回声**。
- 数据仍对 pdsync 可见（P1 意图不破）：记录有 pmeta、对端分量被折叠进 category vv；对端看到本机折叠落后时主动补推 `pdsync-data`，本机经 `apply_personal_remote` 收敛到真实 vv。单向数据流一次收敛，无回环。

### 2.4 一个边界：伪造 vv 的计数偏差

旧快照**不携带每条记录的 pmeta/vv**（只有值 + 整域版本号），故对端记账只能**伪造**一个 `{对端: 1}` 的起始 vv（`put_personal` 从 0 +1）。这带来两个可接受且**仅限过渡窗口**的边角：

1. **落后并收敛**：本机伪造 `{对端:1}` 落后于对端真实 `{对端:n}` → 对端见本机落后补推 → 本机经 `apply_personal_remote` 收敛到 `{对端:n}`。正常。
2. **计数膨胀（次要）**：若该记录已从 pdsync 同步过（本机 pmeta 已有 `{对端:n}`），本次快照合入用对端记账会 bump 到 `{对端:n+1}` → 本机折叠略领先 → 对端补一次 need→data 后两端都收敛到 `{对端:n+1}`，内容一致、计数器+1。多一次往返，**非回环**；一旦旧通道停发（退役）即消失。

> 该边角不影响风暴止住与收敛正确性，列为已知限制并给出可选加固（见 §5.4）。

## 3. 方案对比

### 路径 A（推荐）：入站合入改对端记账 + 旧通道出站退役

- **最小修复**：contact/conv/device 三处入站合入把 `node_id` 实参从 `ctx.node_id` 改为 `ctx.remote_peer_id`（设备记录的 key 恰为 `device:{peer_id}`，对端记账时 vv nodeId == 记录 key 的设备身份，语义最自洽）。
- **退役**：按 `personal-data-sync-phases.md` §1.1 的「能力探测驱动」清理——出站 `send_self_snapshots` 只发 `pdsync-hello`；入站旧 kind 处理**全部保留**（跨版本安全，旧设备仍发旧信封可正常合入）。
- **能力/代价/风险**：
  - 代价：需在入站 handler 处把「记账对象」与「本机 nodeId」区分开；旧通道合入仍走伪造 vv，见 §2.4。
  - 风险：低。不动 wire format；`ctx.remote_peer_id` 在 `from == my_root_id` 的自设备帧里恒存在且恒为对端设备 peerId。
  - 边界：只改入站合入的记账对象，不触碰任何协议线形。

### 路径 B：彻底停发旧通道（激进退役）

- 直接停发 contact-sync / conv-sync / device-sync 出站，一律只走 pdsync；入站也逐步移除旧 kind 处理。
- **能力**：最快清掉旧通道，避免伪造 vv 边角。
- **代价/风险**：**高**。旧版本客户端（未升级）仍只发旧快照，若入站也移除会直接丢数据；且 pdsync 尚未在**全量历史场景**兜底（见 §4.3 的 P1 迁入尚未覆盖全部边角的说明）。跨版本回退不友好。
- **结论**：不推荐作为第一步，应作为 A 的「收尾终点」在足够长的共存窗口后执行。

### 路径 C：快照携带每记录 pmeta（协议升级）

- 让旧快照（或直接让 pdsync）每记录携带 pmeta/vv，彻底消灭伪造 vv。
- **能力**：最干净，无计数偏差。
- **代价/风险**：**高**。动 contact-sync / conv-sync wire format → 跨版本兼容需双格式并存与探测；与「旧通道退役」方向相悖——既然要退役，就不值得为其升级线形。
- **结论**：不采用。干净目标交给 pdsync 本体（每记录自带 vv），旧通道只做止血。

**推荐**：路径 A（最小修复 + 出站退役收敛），以路径 B 为长期终点；路径 C 否决。

## 4. 合入语义统一（决策点 2）

### 4.1 统一口径

所有「远端/入站合入」统一为：**不推进本机 vv 分量，账记到数据来源设备**。据此分三类收敛：

| 合入类型 | 推荐改法 | 理由 |
| --- | --- | --- |
| **带 vv 的远端合入**（pdsync-data、orgsync-data） | 维持 `apply_personal_remote` / `apply_personal_remote_no_dlog`（保留远端 vv） | 已正确，为字节级权威 |
| **带对端 nodeId 的旧通道合入**（contact-sync、conv-sync、device-sync） | 入站 handler 传 `ctx.remote_peer_id` 作记账 nodeId（伪造起始 vv），**不推进本机分量** | 旧快照无每记录 vv，只能伪造；对端记账止回声且保 pdsync 可见 |
| **orgq 写入**（orgd: 键） | 顺带改：不 bump 本机分量（若仍用 put_personal 则传对端/或改走 org 专用路径），低优先级可延后 | 键不在 CATEGORIES，不喂摘要；仅语义污染 |

### 4.2 为什么不会破坏 P1「旧通道数据对 pdsync 可见」

P1 意图是「让旧通道合入的数据进入 pdsync 反熵」。其**充分条件**是「记录有 pmeta、且该 pmeta 的 vv 分量被折叠进 category vv」——**并不要求本机分量被推进**。

- 对端记账后，本机该记录 pmeta 带 `{对端:n}` 分量，`collect_category_vv` 取 max 折叠进对应 category；
- 对端（真实数据源）的折叠 vv ≥ 本机伪造值 → 对端见本机落后 → 补推 `pdsync-data` → 本机收敛到真实 vv；
- 数据自然进入 pdsync 扩散，**可见性不破**，且不再以「本机写」名义出现。

### 4.3 退役路径与过渡期

- **出站退役**：`send_self_snapshots` 停发 contact/conv/device-sync 旧快照，只发 `pdsync-hello`（依赖对端能力探测，见 phases §1.1——对端从未回应 pdsync 则回退旧快照）。
- **入站兼容**：旧 kind 入站分支**全部保留**，仅修复其记账对象（传对端 nodeId）。旧版本客户端仍发旧快照时可正常合入、且不再触发风暴。
- **共窗口**：新旧通道并存至少一个版本；旧通道出站移除后，新客户端间不再有任何旧快照流量，伪造 vv 边角自然消失。

## 5. 底层防回声加固（决策点 3）

用户核心诉求：**在 pdsync 底层做统一的「合入识别/豁免」，不要每个调用方各自检查**。现有机制 `apply_personal_remote` 天然豁免，但因为底层允许任何人用 `put_personal(local)` 伪造「本机写入」，导致旧通道误用。加固目标是把「本地写分量只能由真正本机写产生」变成**结构性不可违反**。

### 5.1 底层二元写入 API（核心改动）

在 `core/src/sync/personal.rs` 明确**写入口分类**，让「本地写」与「远端合入」在 API 层不可混淆：

- **本地写入口**（现状保留）：`put_personal(node_id, ...)` / `delete_personal(node_id, ...)` / `bump_personal_meta`。**语义收紧为：node_id 必须是本机 nodeId**，即唯一合法的「推进本机分量」通道。文档与 debug 断言注明。
- **远端合入入口**（现状保留）：`apply_personal_remote` / `apply_personal_remote_no_dlog`——带 vv，保留远端 vv，不推进本机。
- **快照合入入口**（新增，供旧通道）：`apply_snapshot_remote(remote_node_id, key, value, now)` 或等价——内部等价于「对远端分量 bump 的 put_personal」，但**签名显式要求 remote_node_id ≠ 本机**，从 API 形状上杜绝把本机 id 误传。

### 5.2 记账对象守卫（防御纵深）

- 在入站层（`kernel/inbound_dm`）统一注入「记账 nodeId = 对端」：contact/conv/device 三个 handler 把传给合入函数的 `node_id` 实参从 `ctx.node_id` 改为 `ctx.remote_peer_id`。
- 在 `maybe_send_steady_hello` 之前加**防线校验**（debug 断言/日志）：若某 category 折叠 vv 的本机分量在「未发生本地写」的时段内被推进，打印告警——这是风暴的前兆信号，便于未来新调用方误用本机路径时立刻暴露。

### 5.3 为什么在底层而非每个调用方

- 摘要 `local_personal_write_digest` 只认「本机分量是否被推进」。只要底层保证「**任何远端/合入路径都不推进本机分量**」，摘要就**结构性免疫**，无需每个调用方记得豁免。
- 把「合入 = 不动本机分量」从「调用方自觉」上升为「写入 API 的语义契约 + 签名约束 + debug 断言」，未来新增通道只能选对入口。

### 5.4 可选加固（过渡窗口的伪造 vv 边角）

若希望完全避免 §2.4 的计数膨胀，可给快照合入入口加一个**幂等守卫**：合入前若该 key 已有 pmeta（说明已从 pdsync 同步过真实 vv），则**不 bump**、仅保留既有 pmeta（或按「远端分量取 max 而非 +1」）。此为可选项，不阻塞本次——旧通道退役后自然无此问题。

## 6. 风险与测试（决策点 4）

### 6.1 对 golden vectors / 协议测试的影响

- contact-sync / conv-sync / device-sync 信封格式**不变**，golden vectors 中无 contact/conv/device-sync 的逐字节向量（`spec/vectors/` 无匹配，见核查）；不产生向量变更。
- pdsync-data / orgsync-data 入站路径**不动**，其向量与测试保持。
- 改动集中在「入站合入的记账 nodeId 实参」与「personal.rs 新增/收紧写入口语义」——不触碰任何 wire format，**无字节级回归**。

### 6.2 需补的测试

| 测试 | 目的 | 位置 |
| --- | --- | --- |
| 双向收敛（无回声） | 两台设备互发 contact/conv/device 快照 → 各自 digest 不变、pdsync 稳态不互触、数据收敛 | `sync/pdsync/tests.rs`、`contact/service/sync.rs`、`message/sync.rs`、`device/mod.rs` |
| 风暴抑制 | 复现「本机记账」场景 → 断言摘要不变、稳态 hello 不触发 | `kernel/org_sync/tick.rs`（digest 测试区） |
| 对端记账可见性 | 快照合入（对端记账）→ 记录有 pmeta、category vv 含对端分量 → 对端补推后收敛 | pdsync 集成测试 |
| 旧版本兼容 | 模拟旧客户端只发旧快照 → 新客户端正常合入、不触发回声 | inbound_dm 测试 |
| 幂等/伪造 vv 守卫（若做 §5.4） | 已有 pmeta 时快照合入不膨胀计数 | personal.rs 测试 |
| 摘要防线断言 | 未本地写但本机分量被推进 → 触发告警断言 | tick.rs |

### 6.3 升级/迁移风险

- **跨版本混合**：旧客户端仍发旧快照（本机记账）与新版（对端记账）相遇时，旧端可能仍会因本机记账触发一次回环——这是**旧端缺陷**，新版入站已改成对端记账、不再回灌，故升级后的新端不会扩大回环；旧端升级后自愈。**建议新版优先发布、旧端尽快升级**以缩短风暴窗口。
- **设备清单记账一致性**：device 记录 key 与对端 nodeId 同源（均 peerId），对端记账不会产生自指/错账；无需迁移既有 device 记录。
- **既有已污染的存量数据**：历史上被本机记账污染的 pmeta（本机分量虚高）在退役过渡期由 pdsync 反熵自然纠正（本机分量是「真写的计数」，对端看到领先补推后收敛，不产生回环）。不要求一次性清洗。

## 7. 落点（决策点 5）

### 7.1 改动清单

| 文件 / 函数 | 改动 |
| --- | --- |
| `kernel/inbound_dm/sync.rs::handle_contact_sync`（L298-299） | 实参 `ctx.node_id` → `ctx.remote_peer_id` |
| `kernel/inbound_dm/sync.rs::handle_conv_sync`（L333） | 实参 `ctx.node_id` → `ctx.remote_peer_id` |
| `kernel/inbound_dm/sync.rs::handle_device_sync`（L230-231，`apply_remote`） | 实参 `ctx.node_id` → `ctx.remote_peer_id` |
| `sync/personal.rs` | 收紧本地写入口语义 + 新增快照合入入口 `apply_snapshot_remote`（可选：幂等守卫 §5.4） |
| `kernel/org_sync/tick.rs::maybe_send_steady_hello` / `local_personal_write_digest` | 加防线告警断言（§5.2） |
| `kernel/org_sync`（出站 `send_self_snapshots`） | 按能力探测停发旧快照，只发 pdsync-hello（退役步骤） |
| `kernel/inbound_dm/orgq.rs::apply_orgq_write`（可选，低危） | 不 bump 本机分量（若改） |

### 7.2 分级

- **第一级（最小修复，止血）**：三条入站 handler 的记账实参改对端 + 底层写入口语义收紧 + 防线断言 + 补测试。不触发退役。
- **第二级（退役收敛）**：出站停发旧快照（能力探测驱动），清理旧通道出站；入站旧 kind 保留。
- **第三级（可选加固）**：orgq 记账 + 快照合入幂等守卫。

## 8. 实施拆分

1. **止血（独立提交）**：改三处入站 handler 记账实参为 `ctx.remote_peer_id`；跑 contact/conv/device 现有测试，确保合入结果不变（只是记账对象变了）。涉及 `kernel/inbound_dm/sync.rs`。
2. **底层写入口收紧（独立提交）**：`sync/personal.rs` 增加 `apply_snapshot_remote` 并文档化「本地写 vs 远端合入」二分；把三处旧通道合入改走它（或直接传对端 nodeId 走 put_personal 但附断言）。
3. **防线断言（独立提交）**：`tick.rs` 摘要函数加「本机分量被非本地写推进」告警断言。
4. **回归测试补强（随 1-3 各步附带）**：双向收敛、风暴抑制、对端记账可见性、旧版本兼容各用例。
5. **退役收敛（独立立项，前置 = 1-4 全绿）**：出站 `send_self_snapshots` 按能力探测停发旧快照；跨版本回归测试。
6. **可选加固（独立立项）**：orgq 记账 + 快照合入幂等守卫。

## 9. 决策点（需人拍板）

1. **旧通道出站退役的节奏**：是否本轮就启用「能力探测驱动停发旧快照」，还是先只做止血（第一级）、退役延后？建议先止血并发布新版，退役在共存窗口后单独立项。
2. **对端记账是否加「幂等守卫」**（§5.4，避免伪造 vv 计数膨胀）：加则多一层逻辑与测试，不加则靠退役自然消除。建议先不加，退役后无此问题。
3. **防线断言强度**：`maybe_send_steady_hello` 的本机分量告警用 `debug_assert`（仅 debug）还是 `eprintln!`（始终打）？建议始终打日志便于线上观测，但不 panic。

---

# §X 入站合入走 raw 句柄（根治 last_local_write_ms 回环）

> 状态：**设计中**（2026-08-15）。本节能独立于前文 §1-§9 立项；它解决的是前文「对端记账」**没有覆盖**的第二条回环路径——`last_local_write_ms` 变更信号。对前文 §5「底层防回声」在**接线层**补上「入站合入必须经裸存储」的结构性保证。
> 相关：[个人数据同步核心设计](personal-data-sync)、[同步风暴修复：旧通道退役与合入记账统一](sync-storm-fix)（前文）。
> 协作方：本设计只涉及系统架构层（存储中间件、入站编排、host 接线、pdsync/orgsync 反熵），不涉及具体 UI。

## X.1 现状校正：入站 handler 当前**已接收裸存储**

**设计前提必须先校正一个与任务描述不符的代码事实。**

任务描述假设「host `handle_dm` L199 `storage.clone()` 得到 VersionedStorage，入站合入经 VersionedStorage 写受管 key → touch `last_local_write_ms` → 回环」。**实测当前工作区代码并非如此**：

| 符号 | 任务描述的假设 | 当前代码事实（已核实） |
| --- | --- | --- |
| `KernelHost.storage` | — | `SledStorage`（裸，`kernel/host/mod.rs` L102） |
| `KernelDmHandler.storage` | VersionedStorage | **`SledStorage`（裸，`host/dm_handler.rs` L52）** |
| `handle_dm` L199 `storage.clone()` | VersionedStorage | `SledStorage`（裸） |
| 传给 `handle_inbound_dm_with_orgq_hooks`/`with_e2e` 的 `storage` | VersionedStorage | **裸 `SledStorage`（S=SledStorage）** |
| `Kernel.storage`（`require_storage_mut`） | — | `Option<VersionedStorage<SledStorage>>`（**本地写业务**专用） |

**结论**：dm 入站全链路（`KernelDmHandler.handle_dm` → `handle_inbound_dm_*` → 各 kind handler）收到的 `storage` 参数**就是裸 `SledStorage`**。因此：

- 入站合入 `apply_personal_remote` / `apply_personal_remote_no_dlog` / `apply_snapshot_remote` / `delete_snapshot_remote` / `upsert_friend_pdsync` / `storage.batch` 全部在**裸存储**上执行，**不 touch `last_local_write_ms`**，也**不会被 VersionedStorage 二次 bump vv**。
- 只有 `Kernel::require_storage_mut()`（VersionedStorage）触达本机写业务，touch `last_local_write_ms`——这是**正确的本机写信号**。

即：**任务描述的「入站合入 touch last_local_write_ms 回环」在当前工作区代码里已不存在**。`KernelHost`/`KernelDmHandler` 用裸存储正是前文 §5「远端合入必须使用 raw 句柄」在接线层的既有落实（与 `require_storage_raw_mut` 的 doc 注释、`VersionedStorage::raw()` 的 doc 注释互为印证）。

**对真机 CPU 103% 复验的两种解释（需排障确认）**：
1. 真机跑的是**未包含本接线结构**的旧版本（`KernelDmHandler.storage` 此前可能是 VersionedStorage，之后改为裸存储但未覆盖真机）；本设计的价值正是把「入站必走裸存储」固化为不变量并补测试，杜绝回归。
2. 若真机已是本结构仍复现，则 touch 源**不在入站合入**，而在别处本机写（host 侧 `profile_apply` 回写身份文件资料、`maybe_spawn_device_notice_broadcast`、pdsync 合入后触发的 epoch/key 补发等经 `require_storage_mut` 的**正当本机写**），需另立排障专项定位（见 X.5 决策点）。

本设计以「入站 handler 必须稳定拿到裸存储，且这一属性被类型/测试/文档固化」为交付目标，无论真机属哪种解释都成立。

## X.2 接线方案：把「入站拿到裸存储」固化为结构不变量

### X.2.1 现状态（已满足，勿回退）

`KernelHost.storage` / `KernelDmHandler.storage` 都是裸 `SledStorage`，`handle_inbound_dm_*` 的 `S=SledStorage`，天然是 raw。**本设计第一步是把它声明为不变量，禁止未来 host 改回 VersionedStorage。**

### X.2.2 防御性加固（可选，防回归）

任务第 1 问关注「若 host 传 VersionedStorage，入站 handler 如何剥离 raw、避免 borrow 冲突」。当前无此问题，但为防未来有人把 `KernelDmHandler.storage` 改回 VersionedStorage，给出两条不冲突的接线方案：

**方案 A（推荐，零运行时成本）**：`KernelDmHandler.storage` 字段**保持裸 `SledStorage`**，入站 handler 收到的就是 raw。这要求 `dm_handler_impl` 的 `storage: self.storage.clone()` 只克隆**裸存储**。已在当前代码成立。**无需 raw_mut()，不存在 borrow 冲突**——因为 handler 的 `storage` 参数本身就是裸存储，不是 `VersionedStorage` 的可变借用。

**方案 B（若未来必须传 VersionedStorage，才需要）**：把入站 handler 泛型约束从 `S: StorageBackend` 收紧为 `S: StorageBackend + RawStorage`（新增 trait，暴露 `fn raw_mut(&mut self) -> &mut Self::Inner`），`VersionedStorage` 实现之、裸 `SledStorage` 也实现之（raw_mut 直接返回 `&mut self`）。这样 handler 内部统一 `let raw = storage.raw_mut();` 再交给 `apply_*_remote`，无论入参是裸还是包装都剥离到裸存储。**borrow 冲突规避**：host 在 `handle_dm` 内 `let mut storage = self.storage.clone()` 得一个独立的裸/包装实例，`&mut storage` 一次借出传给 handler，handler 内再 `storage.raw_mut()`——同一 `storage` 上先 `&mut S`（函数入参）再对内部 `raw_mut()` 是**合法的**（`raw_mut(&mut self)` 借的正是这个 `&mut S`，无第二处借用）；唯一的坑是「同一作用域同时持有 `&mut storage` 与 `storage.raw()` 的 `&S`」会造成冲突，规避法是**全程只用 `&mut storage` 派生 raw_mut，不再直接触碰 `storage` 本体**。

> 当前**不需要**实现方案 B（现有 `S=SledStorage` 已满足）。方案 B 作为回归防线记档：只有未来有人把入站入参改成 VersionedStorage 时才启用，且届时需一并改 `apply_*_remote` 内部 `storage.batch` 为经 raw。

### X.2.3 一个可选项：handler 内显式断言「入参是裸存储」

在 `handle_inbound_dm_inner` 顶部（或测试路径）加 debug 断言/注释，标注「`storage` 必须是裸存储（`SledStorage` 或 MemoryStorage），禁止 VersionedStorage 直接传入——否则受管 key 会被二次 bump 且 touch last_local_write_ms」。此项作为文档护栏，不改行为。

## X.3 逐 kind 分类：走 raw 还是 versioned

判定标准：**「该入站处理是否为『本机主动写』」**。入站帧一律表示「对端数据/对端指令」，**合入数据本身永不属于本机主动写**，故**所有入站合入数据都必须走 raw**（= 当前已成立的裸存储路径）。个别入站触发的「本机副作用写」另列。

| 入站 kind | handler | 数据写入是否=本机主动写 | 应走 | 现状 | 说明 |
| --- | --- | --- | --- | --- | --- |
| contact-sync | `sync::handle_contact_sync` | 否（对端快照） | **raw** | ✅ 已 raw | `apply_contact_sync_snapshot` 在裸存储上（S=SledStorage） |
| conv-sync | `sync::handle_conv_sync` | 否 | **raw** | ✅ 已 raw | `apply_conv_sync_snapshot` |
| device-sync | `sync::handle_device_sync` | 否 | **raw** | ✅ 已 raw | `DeviceService::apply_remote` |
| profile-sync | `sync::handle_profile_sync` | 朋友字段否；自设备身份文件是**本机侧** | 数据 **raw**；身份文件回写是 **host 侧本机写**（经 require_storage_mut，正当 touch） | ✅ 已 raw + host 侧 LWW 回写 | 身份文件 `profile_apply` 属本机写，touch 是正当的；其 LWW 收敛保证不 ping-pong（前文已述） |
| pdsync-data | `pdsync::handle_pdsync_data` | 否 | **raw** | ✅ 已 raw | `apply_personal_remote` / `apply_message_record` / conv/device/pwv 分支全在裸存储上 |
| orgsync-data | `orgsync::handle_orgsync_data` | 否 | **raw** | ✅ 已 raw | `apply_personal_remote_no_dlog` |
| chat | `chat::handle_chat` | 否（对端消息） | **raw** | ✅ 已 raw | 消息落库在裸存储；`msg:item` 不受管本就不 touch |
| friend-accept | `friend::handle_friend_accept` | 否（对端确认） | **raw** | ✅ 已 raw | `merge_friend_record` → `upsert_friend_pdsync` |
| friend-request | `friend::handle_friend_request` | 否（对端申请） | **raw** | ✅ 已 raw | 同上 |
| device-notice | `notice::handle_device_notice` | 否（纯事件） | 不写存储 | ✅ | 只发事件 |
| epoch 相关 | `epoch:` pdsync 分支 | 否 | **raw** | ✅ 已 raw | `apply_personal_remote` 在裸存储上；`try_refresh_keys`/`maybe_grant_epoch_key` 若写受管 key 也走裸存储 |
| pdsync-hello/need | `pdsync::handle_pdsync_hello/need` | 否 | 只读为主 + 少量**状态写**（dlogAck/remote_class/remote_epoch/seen） | ✅ 已 raw | 状态写键（`pdsync:*`/`dlog:seen`）非受管，不 touch，走裸存储无碍 |
| pdsync-ack | （内嵌于 data 批尾） | 否 | **raw** | ✅ 已 raw | `set_seen`/`verify_and_anchor_ack` |
| orgq-req/orgq-accept/orgq-resp | `orgq::*` | 否（对端成员写） | **raw** | ✅ 已 raw | `orgq:` 键非 CATEGORIES 受管（前文已注低危），走裸存储 |
| orgq-write | `orgq::apply_orgq_write` | 否 | **raw** | ✅ 已 raw | 前文 §7 列为可选清理项 |
| dm_echo/ping | （kind 分发其余） | 否 | 不写存储 | ✅ | 应答即可 |

**关键点**：上述**全部已 raw**，无一遗漏需要改。本设计的实质工作不是「逐 handler 改成 raw」，而是**把『入站必走裸存储』固化为不变量**（类型注释 + 文档 + 测试），并补上「回归时能立刻暴露」的测试护栏（X.5）。

## X.4 raw 合入后如何保证正确收敛（不依赖 immediate hello）

### X.4.1 触发机制依赖链

入站合入走 raw 后，本机 `last_local_write_ms` **不被 touch**、本机 digest **不变** → 本机 watchdog 不触发 `SelfHelloNow`、steady_hello 不因本机合入触发。那么「对端需要本机数据」由以下既有机制保证，**无需依赖入站合入触发的 immediate hello**：

1. **本机真正的本地写**（用户操作，经 `require_storage_mut`）→ touch 本机 `last_local_write_ms` → 本机 watchdog → `self_hello_now` → 立即发 pdsync-hello。**这是数据扩散的主要驱动**，语义正确。
2. **steady_hello 周期兜底**（`SelfHelloState` 周期间隔）→ 即使本机无新写，也周期性发 hello → 对端 diff 拉取/推送。覆盖「对端缺本机数据但本机最近无写」的静默期。
3. **对端侧同理**：对端有本地写时对端发 hello → 本机 diff → 本机落后则 `pdsync-need` → 对端补推 `pdsync-data` → 本机经 raw 合入收敛（不 touch，不回灌）。
4. **握手式交换（profile/device）走显式回发指令**，不依赖 immediate hello：
   - `profile-sync` 自设备快照 → handler 产出 `profile_sync_reply`（LWW 裁决）→ host 直接回发；收敛后相等不再互发，无 ping-pong。
   - `device-sync` → handler 产出 `device_sync_reply`（仅对端带来新信息时回发）。
   - `friend-request` 配对 → `auto_accept` 回发 friend-accept。
   这些回发由**入站 handler 显式产出指令**、host 装配投递，与 `last_local_write_ms` 无关，**不因走 raw 而漏**。

### X.4.2 评估是否有依赖 immediate hello 而会漏的场景

逐一核查后**没有**：immediate hello 的唯一正当语义是「本机产生了新的本机写，尽快通知对端拉取」。入站合入**不产生新的本机写语义**（数据归属对端），所以**不应该**触发 immediate hello。若曾经依赖「合入后立即 hello 回推」，那是把「对端数据」误当「本机写」，正是回环根源。

**不需要补对端侧显式拉取**：pdsync 反熵（hello/need/data + dlog ACK 游标 + 消息窗口）已覆盖「对端缺我数据」「我缺对端数据」两个方向；握手式协议自带显式回发。唯一需要留意的延迟场景是「对端本机有新写、但本机落后且对端恰好在静默期」——这由 steady_hello 周期兜底兜住，最坏延迟 = 兜底周期（秒级到分钟级），可接受且是既有语义，不引入新机制。

## X.5 测试与风险

### X.5.1 需补的测试

| 测试 | 目的 | 位置 |
| --- | --- | --- |
| 入站合入不 touch `last_local_write_ms` | 用 `VersionedStorage<MemoryStorage>` 跑 `handle_pdsync_data`/`handle_contact_sync` 等，断言入站合入**经裸存储路径**后 `last_local_write_ms()==0`；若未来 host 改传 VersionedStorage 此测试立刻红 | `inbound_dm` 测试（构造 VersionedStorage 包装传入，验证 handler 内部剥离/裸路径） |
| 双向收敛无回声 | 两台设备互发 pdsync-data + 旧快照，断言两端 digest 不变、steady_hello 不互触、数据收敛、`last_local_write_ms` 不被入站推进 | `sync/pdsync/tests.rs`、contact/message/device 同步测试 |
| raw 与 versioned 混用不破坏 | 同一存储上：本机写（versioned，touch）→ 入站合入（raw，不 touch）→ 断言只有本机写推进 `last_local_write_ms`，且 pmeta/vv 记账正确（本机分量 vs 对端分量不串） | `versioned.rs` 测试区 |
| host 接线不变量断言 | `dm_handler_impl` 的 `KernelDmHandler.storage` 类型是裸 `SledStorage`（编译期即保证），文档化防回退 | 编译期 + 文档 |
| 握手回发不依赖 hello | profile-sync/device-sync 合入（raw）后仍产出 `profile_sync_reply`/`device_sync_reply`，host 正常回发，无 ping-pong | `inbound_dm/sync.rs`、host 集成测试 |

### X.5.2 并发/borrow 风险

- **io_lock**：入站合入在 `handle_dm` 的 `self.io_lock` 内（`dm_handler.rs` L223），与 Tauri 命令线程的变更互斥；watchdog（`p2p_ops.rs` L196-210）只读 `last_local_write_ms`（`AtomicI64`），不持 io_lock。**无新增锁竞争**——raw 路径不引入额外共享可变状态。
- **borrow 冲突**：当前 `S=SledStorage` 无冲突（见 X.2.1）。若启用方案 B，规避法是「全程只经 `&mut storage` 派生 raw_mut，不同时持 `&mut` 与 `&`」，已在 X.2.2 记档。
- **VersionedStorage 内部 `pmeta_cache`**：raw 路径（裸 SledStorage）不经中间件 batch 展开，不涉及该缓存，无一致性风险。

### X.5.3 升级风险

- **跨版本混合**：新旧内核同仓升级时，新端入站已 raw（不 touch）、旧端入站若为 VersionedStorage 会 touch → 旧端可能仍自触发一次 hello，但新端合入不再回灌，升级后自愈。**建议新版优先发布**。
- **存量污染**：历史被 touch 推高的 `last_local_write_ms` 只在触发一次多余 hello 后即被稳态 digest 判定吸收，不产生持续回环。
- **无协议线形变更**：本设计只改接线/存储句柄选择，不触碰任何 wire format、信封、golden vectors。

## X.6 落点清单

| 文件 / 符号 | 改动 | 分级 |
| --- | --- | --- |
| `kernel/host/mod.rs` L102 `KernelHost.storage` | **保持裸 `SledStorage`**，加注释声明不变量「dm 入站必走裸存储」 | 必需（固化） |
| `kernel/host/dm_handler.rs` L52 `KernelDmHandler.storage` | **保持裸 `SledStorage`**，加注释声明不变量 | 必需（固化） |
| `kernel/host/dm_handler.rs` L199 `handle_dm` | 加注释：`storage`（裸）传给入站 handler 即 raw，禁止改回 VersionedStorage | 必需（固化） |
| `kernel/inbound_dm.rs::handle_inbound_dm_inner` | 顶部加 debug 断言/注释「storage 必须为裸存储」 | 必需（护栏） |
| `kernel/inbound_dm/orgq.rs::apply_orgq_write` | 可选：确认走裸存储（当前已 raw）；如发现误经 versioned 则改 raw | 可选 |
| `sync/versioned.rs::raw/raw_mut` | 无需改（已存在且正确） | 无需 |
| `sync/personal.rs::apply_snapshot_remote/delete_snapshot_remote` | 无需改内部（入站已裸存储，其 `storage.batch` 天然不 touch） | 无需 |
| 新增 `RawStorage` trait（方案 B） | 仅当未来 host 改传 VersionedStorage 时启用 | 可选（记档） |
| 测试 | X.5.1 各用例 | 必需 |
| `wiki/architecture/sync/sync-storm-fix.md` | 本节（已追加） | 已落 |

## X.7 实施拆分

1. **固化不变量（独立提交）**：在 `KernelHost.storage`/`KernelDmHandler.storage`/`handle_dm` L199 加「必走裸存储」注释与内联文档；跑 `cargo test --lib` 确认无行为变化。涉及 `kernel/host/mod.rs`、`kernel/host/dm_handler.rs`。
2. **入站护栏（独立提交）**：`handle_inbound_dm_inner` 顶部加 debug 断言/注释「storage 必须为裸存储（SledStorage/MemoryStorage）」。涉及 `kernel/inbound_dm.rs`。
3. **回归测试（随 1-2）**：X.5.1 全部用例，重点是「用 VersionedStorage 包装传入 → 断言入站合入仍不 touch `last_local_write_ms`」——这条测试在未来 host 误改回 VersionedStorage 时立即暴露。
4. **真机复验专项（独立立项，前置=排障定位）**：确认 CPU 103% 复验属「旧版本未含裸存储接线」还是「本机写副作用误触 touch」（X.1 两种解释）；若是后者，定位具体本机写点并评估是否需抑制其 hello 触发（可能涉及 `maybe_grant_epoch_key`/`try_refresh_keys`/`profile_apply` 等）。
5. **可选（记档）**：方案 B `RawStorage` trait 不实施，仅保留设计以备未来 host 改线。

## X.8 决策点（需人拍板）

1. **真机复验归属**：CPU 103% 是「旧版本」还是「新版本仍有本机写误触 touch」？决定是否需启动 X.7 第 4 步专项。**建议**：先确认真机二进制是否包含 `KernelDmHandler.storage: SledStorage` 的提交；若不包含，则本设计固化即可，专项无需启动。
2. **是否启用方案 B**（`RawStorage` trait，双存储剥离）：当前 `S=SledStorage` 已满足，建议**不启用**，仅记档，避免过度设计。
3. **入站护栏强度**：`handle_inbound_dm_inner` 的「必须裸存储」断言用 `debug_assert`（仅 debug）还是文档注释（零成本）？建议先**文档注释**，待真机专项有结论再决定是否加运行时断言。

---

# §Y 验证：profile:self / pwv 的 Concurrent「风暴根因」判断是否成立

> 状态：**验证完成（2026-08-15，结论：机制前提成立、根因主张不成立）**。本节回答「`profile:self`/`pwv` 是否因 `diff_category` 判 Concurrent 导致同步风暴」这一判断。**结论：`profile:self`/`pwv` 判 Concurrent 是正确且必需的收敛机制，不是风暴根因；真正根因是 data 合入在某侧未生效（第二缺陷），需另行排障。** 本节同时给出排障方向与测试护栏。
> 相关：[个人数据同步核心设计](personal-data-sync)、[同步风暴修复：旧通道退役与合入记账统一](sync-storm-fix)（前文 §1–§X）。
> 协作方：本验证涉及 pdsync 反熵算法、LWW 收敛语义与入站合入，属系统架构文档；不涉及 UI。结论可能「不讨喜」（未采纳提问方的根因主张），依据是代码与既有测试实证，非主观。

## Y.1 结论速览（先给结论）

| 提问 | 结论 |
| --- | --- |
| `profile:self`/`pwv` 是否共享 key、两端各写、折叠 vv 必 Concurrent？ | **成立**（`PROFILE_SELF_KEY="profile:self"`、`PWV_KEY="pwv:self"` 是账号级共享单记录 key；两端 `sync_profile_to_sled`/`put_pwv` 用各自 nodeId 写 → 折叠 vv 各含自己分量、互不重叠 → `diff_category` 判 Concurrent）。日志证据 2 实证。 |
| 是否「必导致无限 data 推送」？ | **否**。对单记录 LWW Register，Concurrent 双向推 data + LWW 在数据/ts 恒定时**一轮必收敛**（既有测试 `two_device_exchange_converges_profile_and_conv` 实证）。「永不收敛」需要 data 合入在某侧未生效（第二缺陷），非 `diff_category` 缺陷。 |
| 「只比本机分量」是否语义正确？ | **否**。`profile:self` 是账号级共享资料（K 改昵称需同步给 W），且全新设备本机分量空时「只比本机分量」会判 Equal、拉不到对端 profile → 破坏资料同步。 |
| 是否还有其他共享 key/每设备私有 category 有同样「Concurrent 缺陷」？ | **无「缺陷」**。`profile:self`/`pwv` 的 Concurrent 是 LWW Register 收敛的正常中间态；`pwack`/`epoch`/`ikey`/`orgkey`/`dm:e2e`/`dm:pending` 同理是 LWW/单调收敛，非缺陷。 |
| 推荐哪个修复？ | **不改 `diff_category`**。最小修复 = 定位 data 合入断链 + 补完整链路收敛测试 + 加「收敛不动点告警」暴露第二缺陷。 |

## Y.2 立据：机制前提确实成立（日志证据 2 自洽）

### Y.2.1 profile:self 是共享单记录 key

- `identity/mod.rs` `PROFILE_SELF_KEY: &str = "profile:self"`。
- `dm_delivery/profile_sync.rs::sync_profile_to_sled`（L182）：**本机每次资料变更**（`update_profile`/`update_profile_session`）把**本机身份文件**镜像到 sled `profile:self`，`node_id = self.sync_node_id()`（本机），bump 本机 vv 分量。
- `handle_pdsync_data` 的 `profile:self` 分支（inbound_dm/pdsync.rs L563）走 `apply_personal_remote`（LWW）。
- `host/dm_handler.rs` L296 `profile_applied → apply_profile_from_sled`：pdsync 合入胜者回写身份文件 → **证明 profile 是同账号共享、跨设备同步的语义**。

故：**两台设备 W/K 各自 `sync_profile_to_sled` 写同一 key `profile:self`，vv 各含自己分量**。单记录 category 的折叠 vv = 该记录 vv，故 W 折叠 `{W:1}`、K 折叠 `{K:1}`。`diff_category` 用 `compare_version_vectors` 判 **Concurrent**（各自有对方没有的分量）。**机制前提完全成立**。

### Y.2.2 但「Concurrent → 无限推送」不成立：单记录 LWW Register 一轮收敛

`diff_category` 判 Concurrent 后（inbound_dm/pdsync.rs L119-135）**双向推 data**（推本机 profile + 发 need 请求对端）。`handle_pdsync_data` 的 `profile:self` 分支用 `apply_personal_remote`（`resolve_personal`）做 LWW 裁决：

- `resolve_personal`（personal.rs L324）：vv Concurrent → 比较 ts（大者胜）；ts 相等按 nodeId 字典序兜底。**全局确定性偏序**。
- **任何 ts 分布下双向交换一轮必收敛**到单一胜者 vv（若 W ts>K ts：K 采纳 W、K vv→`{W:1}`；W 保留 `{W:1}` → 两端 `{W:1}` → Equal。反之亦然。ts 相等：nodeId 兜底单胜，同理收敛）。
- **既有测试实证**：`two_device_exchange_converges_profile_and_conv`（pdsync/tests.rs L353）——A/B 各自写 `profile:self`（不同 ts），走 `exchange_simple`（完整 hello→need/data→`apply_personal_remote`）双向交换，断言 vv 收敛到单一胜者 `{B:1}`，且收敛后再 hello 断言**无新响应（Equal）**。

**因此 `diff_category` 判 Concurrent + 双向推 data 是 profile:pwv 这类单记录 LWW 共享 key 的正确收敛机制，不是缺陷。** 若 data 合入正常，绝无「永远 Concurrent」。

## Y.3 核心矛盾：日志证明 data 合入未生效（第二缺陷）

日志证据 2 的关键矛盾：

```
handle_hello profile:self | outcome=Concurrent
  local_vv={"W": 1}      # W 侧恒为 W 分量
  remote_vv={"K": 1}     # 对端 K 的折叠 vv 恒为 K 分量
```

- **若 LWW 已触发**，无论谁胜，一端 vv 必变（W 采纳 K → local_vv 含 K；或 K 采纳 W → remote_vv 变 W）。**两端各自恒为自己分量 = LWW 从未被触发 = data 从未合入成功。**
- 且 `local_vv={W:1}` 恒定（不递增），排除「本机反复重写推高 vv」。
- 日志证据 1 显示 W 反复**推** `profile:self`（`[PDSYNC-DATA-OUT]`），但推出去的 data 在对端**没产生 vv 收敛**。

**结论**：`diff_category` 判 Concurrent 双向推 data **持续发生**（因为两端折叠 vv 恒 Concurrent），但 **data 合入链路在某侧断了**，导致 LWW 永不触发、折叠 vv 永不收敛 → 每轮 hello 都 Concurrent 双向推 → 高频 data 风暴 → CPU 打满。

**`diff_category` 是「放大因子」，不是「根因」。** 消除放大因子（如改成单向/只比本机分量）会**破坏 profile/pwv 收敛**（见 Y.4），反而引入数据不同步缺陷。正确做法是定位并修复 data 合入断链。

## Y.4 候选方案评估（为什么用户三方案都不应采纳为「根因修复」）

| 方案 | 语义/机制 | 结论 |
| --- | --- | --- |
| **A：`diff_category` 只比本机分量** | 让 profile:self 永不因对端分量判并发 | **否决**。①破坏资料同步：全新设备本机分量空时判 Equal/永不拉取对端 profile；②LWW Register 收敛本就需要看对端分量，只看本机分量把双向收敛退化为单向，无法收敛。 |
| **B：`collect_category_vv` 折叠时排除对端分量** | 折叠时剔除对端节点分量 | **无效**。`collect_category_vv` 无对端上下文，无法识别「对端分量」；即便剔除，本机折叠 `{W:1}` 与对端发来的 `{K:1}` 比较仍 Concurrent。 |
| **C：改 key 为 `profile:self:{deviceId}`** | 每设备独立 key | **否决**。①动协议线形（wire/折叠/golden vectors 全变）；②破坏「账号共享资料」语义（`apply_profile_from_sled`/`apply_self_profile` 依赖单 key LWW 收敛）。 |
| **（推荐）不改 `diff_category`，定位 data 合入断链** | 保持正确收敛机制 | **采纳**。最小且不破坏语义。 |

**唯一的架构修正点**：`profile:self`/`pwv` 判 Concurrent 是**正确中间态**，不应「避免」。若确有风暴，修复对象是 **data 合入链路**，而非 `diff_category`。

## Y.5 第二缺陷排障方向（data 合入未生效的候选点）

在纯逻辑层 `handle_pdsync_data` 的 `profile:self` 分支正常（`apply_personal_remote` 可达），故断点在其上游或宿主侧，按嫌疑度排序：

1. **M3 epoch 解密丢弃（高嫌疑）**：`handle_pdsync_data` L367-371 `try_unwrap_record_value` 失败 → `continue` 静默丢弃。若发送侧按 `min(local_effective, remote_epoch)` 把 profile/pwv 套了 epoch 密文（`encrypt_records_for_push`），而接收侧 epoch key 缺失/不匹配 → **data 被静默丢，vv 不收敛**。需核对 profile:self/pwv 是否在 `classify_for_push` 的明文豁免白名单；不在则解密失败即风暴。
2. **信封投递/自设备路由（中嫌疑）**：`pdsync-data` 信封 from==to==自己 rootId 的投递是否确实到达 `handle_pdsync_data`（配对握手、连接层懒拨号是否稳定）。
3. **真机二进制版本（中嫌疑）**：真机是否含本仓库裸存储接线提交（前文 §X.1），旧二进制可能有入站合入 touch/丢弃差异。
4. **host 回写二次写（低嫌疑，已排除）**：`apply_profile_from_sled` 只写身份文件、**不调 `sync_profile_to_sled`、不 bump sled vv**——不会直接触发二次风暴。但 unlock/login 的 `sync_profile_to_sled`（login.rs L97 存量迁移）会用本机 nodeId 重写 sled，若与对端合入竞争可拉高 vv——需在排障时留意。

## Y.6 测试护栏（补完整链路收敛 + 不动点告警）

### Y.6.1 补的测试

| 测试 | 目的 | 位置 |
| --- | --- | --- |
| 完整链路 profile 收敛（含 epoch 解密分支） | 两端各自写 `profile:self` → hello→need→data→apply 全链路（**含 `try_unwrap_record_value`**）→ 断言收敛到单一胜者、再 hello 为 Equal | `sync/pdsync/tests.rs` |
| pwv 收敛 | 两端各自 `put_pwv` → 交换 → `changed_at` 单调 + LWW 收敛，不再 Concurrent | `sync/pdsync/tests.rs`、`pw` 相关测试 |
| data 合入不被静默丢弃 | 构造 epoch 包裹的 profile:pwv data → 断言入站正确解密合入（或失败显式告警，而非静默 continue） | `inbound_dm/pdsync` 测试 |

### Y.6.2 收敛不动点告警（排障钩子，可选加固）

在 `handle_pdsync_hello` 的 Concurrent 分支，若**同一 category 连续 N 轮（如 5）折叠 vv 完全无变化（`local_vv`/`remote_vv` 恒等）且仍判 Concurrent**，打 `WARN`：「疑似 data 合入未生效，category=… 连续轮次无收敛」——这是第二缺陷的直接信号（正常收敛不应超过 1-2 轮）。**只打日志/告警，不改行为**。

## Y.7 落点清单

| 文件 / 符号 | 改动 | 分级 |
| --- | --- | --- |
| `sync/pdsync.rs::diff_category` | **不改**（当前语义正确） | 不改 |
| `sync/pdsync.rs::collect_category_vv` | **不改** | 不改 |
| `inbound_dm/pdsync.rs::handle_pdsync_data` L367 `try_unwrap_record_value` | **排障**：核对 profile:pwv 是否明文豁免；解密失败改显式日志（当前静默 continue） | 排障 |
| `inbound_dm/pdsync.rs::handle_pdsync_hello` Concurrent 分支 | **可选**：加「连续 N 轮 vv 不动点仍 Concurrent」WARN 告警 | 可选加固 |
| `epoch` `classify_for_push` | **排障**：确认 profile:self / pwv:* 明文豁免白名单 | 排障 |
| 测试 | Y.6.1 各用例 | 必需 |
| `wiki/architecture/sync/sync-storm-fix.md` | 本节（已追加） | 已落 |

## Y.8 实施拆分

1. **排障专项（独立立项，前置）**：复现风暴 → 打点确认 data 是否到达 `handle_pdsync_data`、是否被 `try_unwrap_record_value` 丢弃、epoch 是否把 profile:pwv 加密。**定位第二缺陷具体点**。涉及 `inbound_dm/pdsync.rs`、`epoch`。
2. **data 合入显式化（随排障）**：`try_unwrap_record_value` 失败从静默 `continue` 改为带 key/category 的 `WARN` 日志（或按白名单豁免 profile:pwv 加密）。
3. **测试护栏（独立提交）**：Y.6.1 全链路 profile/pwv 收敛测试 + data 合入不被静默丢弃测试。
4. **收敛不动点告警（可选）**：`handle_pdsync_hello` Concurrent 分支加 N 轮不动点 WARN。
5. **文档归档**：排障结论回填本节。

## Y.9 决策点（需人拍板）

1. **是否接受「`diff_category` 非根因、不改」结论**：若坚持改 `diff_category` 以「止血」，需接受**破坏 profile/pwv 跨设备同步**的后果。**建议**：不改 `diff_category`，投入排障 data 合入断链（Y.5）。
2. **profile:pwv 是否纳入 epoch 明文豁免**：若第二缺陷确因 epoch 加密丢弃，需确认 profile:self / pwv:* 是否应明文豁免（涉 M3 加密范围边界，需协议守护拍板）。
3. **收敛不动点告警强度**：WARN 日志（推荐）还是 panic？建议 WARN，便于线上观测不中断。


---

# §Z 双端登录死循环根治（PC 已登录 → Android 登录卡死 / CPU 100%）

> 状态：**已修复**（2026-08-30）。根因 = 助记词恢复路径漏写方案 Y 恢复标记 → 双主导 epoch 分裂脑；
> 叠加 pwv 重放丢弃不推进 pmeta 的永不收敛环。验证：core `cargo test` 全量绿（lib 462+，集成套件全过）。
> 关联：§Y（Concurrent 机制验证）、[m3 epoch 轮换 §5.11](../identity/m3-epoch-rotation-plan)、
> [pdsync-pwack 断点](../../troubleshooting/pdsync-pwack-sync-breakpoint)。

## Z.1 根因链（因果顺序）

1. **split-brain 源头**：`recover_backup`（QR 恢复）在 `ensure_p2p_after_login` 前写
   `p2p:epoch:recovered` 标记（方案 Y，login.rs），而 **`recover_mnemonic`（助记词恢复）
   漏写** → Android 助记词登录自升主导 `rotate(Init)`，与 PC 各持 epoch 1 / 同名不同密钥。
2. **互解不开**：发送侧按 `min(local_effective, remote_epoch)` 加密——两端都宣告 epoch 1 →
   各自用自己的 key-1 加密 → 接收侧 AES-GCM 失败。`handle_pdsync_data` 按 m3 设计
   「不解不推进」静默丢弃（m3 §176：密钥到位后下轮自愈）——但密钥永远到不了位：
   ikey 授予需对端 device 记录（含 devicePubKey），而 device: 属加密类目，split-brain
   下互解不开，授予链断死 → **结构性不收敛**。
3. **放大器**：登录期大量受管本地写 → 800ms watchdog（p2p_ops.rs）+ 1s 防抖 → 每轮
   hello 全量加密重推 + 全量解密失败 + 逐条诊断日志，全程持 io_lock 做 O(全库) 扫描
   （消息窗口 / pmeta 折叠 / blob 调和）→ UI 存储调用全排队 = 卡死。

## Z.2 修复清单

| 落点 | 改动 |
| --- | --- |
| `kernel/identity/login.rs::recover_mnemonic` | 补写 `p2p:epoch:recovered`（与 recover_backup 同位置同语义）——恢复加入方统一跳过 init，等主导 epoch:state + ikey；主导不存在由 RECOVERED_ESCAPE_MS 超时兜底自升 |
| `kernel/inbound_dm/pdsync.rs` pwv 入站重放分支 | `changed_at <= applied` 丢弃时把对端 vv 分量**见讫记账**并入本键 pmeta（内容水位不动）——消除 pwv 折叠 vv 永不收敛的双向互推环 |
| `kernel/inbound_dm/pdsync.rs::handle_pdsync_hello` Concurrent 分支 | §Y.6.2 收敛不动点告警落地：同一对端同一 category 连续 5 轮折叠 vv 不动仍 Concurrent → WARN（只观测不改行为） |
| `kernel/inbound_dm/pdsync.rs` | 拆除两条逐条诊断日志（pdsync-data 逐条 serde 序列化 info、消息窗口逐条 println）；`[PDSYNC-UNWRAP]` 逐条 warn 降为 debug（类目级不收敛由不动点 WARN 兜底） |
| `sync/pdsync.rs` `HELLO_REQUEST_KEY` + `kernel/p2p_ops.rs` watchdog + `kernel/epoch_ops.rs` | ikey 补发即时 hello：补发/轮换走裸存储不触发变更信号 → 挂 `pdsync:hello_request` 旗标，watchdog（800ms）消费即补发 `SelfHelloNow`——修复「授予后 ikey 滞留到下次周期 hello（分钟级）」 |
| `sync/personal.rs` / `sync/versioned.rs`（§Z.4） | vv 计数器 per-key → per-node 单调序号（含升级种子），根治同 category 第二条记录折叠失明 |
| `tests/kernel_pdsync_inbound.rs` | 新增 `pwv_inbound_replay_merges_remote_vv_into_pmeta`（重放合流断言） |

**刻意未改**（设计语义，非缺陷）：
- 解密失败「不解不推进」——m3 §176 明确设计（推进会让发送方停推、密钥到位后永久丢数据）；
- orgsync tick 60s cadence 与全库 digest 扫描——属设计行为，降频收益低风险高，观测不动点 WARN 先行。

## Z.3 遗留观察项

- **双恢复加入方超时竞态**（m3 §5.11.5 兜底态）仍可构造 split-brain：收敛依赖
  epoch:state LWW + device-sync DM 快照明文带 devicePubKey（退役前有效）+ pwack 门控授予链。
  若真机再现不动点 WARN，按 §Y.5 排障方向定位。
- **方案 Y 源过滤的可用性取舍**：`try_refresh_keys` 只采信 `writer == rotated_by`
  的包裹（防双主导互换的承重墙）——非主导设备（含善意在线设备）的补发被拒；
  新设备在主导离线时拿不到 key，保持 effective=0（对端明文兜底，功能不受影响），
  待主导上线经 device 记录落库钩子补发后收敛。`kernel_epoch.rs
  revoked_device_cannot_decrypt_new_data_forwarded_by_ignorant_peer` 已按此语义对齐
  （含非主导 writer 拒收的反向断言）。

## Z.4 vv 计数器语义修正：per-key → per-node 单调序号（2026-08-30）

> 状态：**已修复**（qr_backup_payload_compact_and_recoverable 138s 超时失败 → 62.7s 通过；
> core 全量回归绿）。这是 §Z.1 风暴的深层放大器，也是独立的数据丢失级缺陷。

**缺陷**：pmeta vv 计数器原为 **per-key**（每条记录 key 独立从 1 递增）。同 category
下本机写第二条记录时，其 vv 与第一条同值 `{node:1}`——而 hello 折叠摘要按
nodeId 取 **max**，`collect_incremental` 按「记录 vv 是否被对端 knownVv 覆盖」过滤：
对端已有任一同值记录即判 Equal 跳过，**第二条记录对已有该 category 记录的对端
永久不可见**。同构于 §5.6 已知的墓碑折叠缺陷（折叠丢失 key 维度），但作用于普通
记录，影响面是「同账号第二台设备拉不到第一台之后新增的任何联系人/会话/pdoc」。
方案 Y 前被 B 端自升 init 造成的 epoch category 永久 Concurrent 偶然掩盖（互推夹带
ikey）；方案 Y 清除 Concurrent 后暴露为 qr 收敛测试的稳定超时失败。

**修复**：计数器改 **per-node 单调序号**（`p2p:vvseq:{nodeId}`，个人域第 N 次写）：
- `sync/personal.rs`：`put_personal`/`bump_personal_meta`/`delete_personal`/
  `apply_snapshot_remote`/`delete_snapshot_remote` 五个写入口统一取序号
  （同一 batch 原子落序号键）；
- `sync/versioned.rs`：受管 batch 路径 `bump_local`/`tombstone_local` 穿入
  序号分配器（首条受管写前惰性读存量，batch 内逐条 +1，末尾随 batch 持久化）；
- **升级种子**：序号键首读缺省时扫描全部 `pmeta:` 取该节点分量存量最大值
  作为种子——存量 per-key 值 ≤ 种子，新写恒大于种子，折叠/增量语义平滑衔接。

**验证**：`tests/repro_grant_fold.rs`（两条同 category 记录增量可见性 + epoch
补发折叠可见性）；qr 全链路收敛 62.7s 通过。

**遗留（记录不修）**：
- org 域 `meta.rs::generate_updated_meta`（orgd: 集合逐行 meta）与
  `inbound_dm/orgq.rs` 墓碑 bump 仍是 per-key 计数——orgsync 平面有同构风险，
  待 org 数据面联调时单独立项；
- 混合版本互操作：旧端 per-key 写法的「第二条不可见」缺陷在旧端未升级前依旧
  （新端无回归），全量升级后消除。
- **存量 split-brain 设备**（已互灌过自升 epoch:state）升级后 LWW 已定局，授予链若断
  需按 Z.3 上条路径自愈；建议真机复验时抓 `epoch_key_activated` / `pw_grant_gated` 安全日志。

## Z.5 真机双端联调：残留循环根因与重推抑制守卫（2026-08-30/31）

> 状态：**重推抑制已修复**（lib 462 + 4 同步集成套件全绿）；两条设计级根因
> 记录待裁决。真机环境：PC（Windows 桌面实例）× Android（MIUI 16）同账号
> 经 `dev_pair_peer` 免扫码配对。

### Z.5.1 现象

双端建连同步后，发送侧每 ~4s 重推同一批记录（vv 不变），接收侧折叠永不
前进，CPU 40→70% 持续爬升。日志铁证：发送侧 `handle_hello device diff
outcome=LocalAhead local={phone:8,pc:8} remote={phone:8}`——接收侧 device
折叠**始终缺发送侧分量**，同一版本无限重推。

### Z.5.2 根因链（两段设计级问题叠加）

1. **epoch split-brain（逃逸舱路径）**：手机 `recover_mnemonic` 打了恢复
   标记，但 30s 窗口内 PC 未在线 → 逃逸舱自升主导 init 自己的 epoch 1。
   后续建连后 epoch:state LWW 由手机（ts 新）胜出，PC 采纳手机为
   rotated_by——两端各持同名 epoch 1 的不同密钥，**互解不开对方密文**
   （接收侧按 m3 设计静默丢弃、不推进 pmeta）。
2. **D′ 门控永久关闭（密码未统一）**：`recover_mnemonic` 两端同口令但
   pwv 的 V 按设备随机 salt 派生 → **V 不同** → pwack MAC 互验不过 →
   锚定永不完成 → `pw_grant_gated` 反复触发 → ikey 授予被无限期暂扣
   （两端 grant 钩子各触发 8+ 次）。密码统一（password-unify 流程）是
   设计内的解决路径，但**没有任何机制自动发现/触发它**——用户不点
   「统一密码」则 split-brain 永久存在。
3. 两者叠加 = 发送侧无限重推（m3「密钥到位后下轮自愈」假设被门控打破）。

### Z.5.3 修复：hello 推送重推抑制守卫

`kernel/inbound_dm/pdsync.rs::push_category_data`：按 `(peer, category)`
记录「对端折叠指纹 + 推送时间」（`pdsync:pushed:{peer}:{cat}`），指纹
不变且 30s 窗口内已推过 → 跳过本轮。对端折叠一变（密钥到位/合入成功）
立即恢复推送，最坏延迟 = 窗口时长；墓碑走 dlog ACK 通道不受此限。
这把「合入受阻」场景的推送频率从 ~0.25Hz 压到 ≤1/30s，CPU 空转消除。

### Z.5.4 待裁决（设计级，未动）

- **自动密码统一**：两端检测到「同账号 + 同口令 + V 不同」时应自动
  发起 unify（或至少强提示），否则 split-brain + 门控 = 密文同步永久
  不可用（当前明文兜底可用，但违背 M3 加密目标）。
- **逃逸舱的 split-brain 代价**：m3 §5.11.5 已接受「无丢失、有重发
  开销」，但真机实测开销是**持续 CPU 占用 + 加密形同虚设**——建议
  结合上一条一起重估（例如逃逸舱自升前先尝试 DHT/局域网发现主导）。

### Z.5.5 真机终验结果（2026-08-31）

双端（PC 实例 × Android 真机）重建带守卫版本后：pair_peer 建连 → 同步交换
（pwack/device/ct:req 完成收敛）→ **稳态 CPU 0.0%**（80s 采样累积时间不增长），
重推频率从 ~0.25Hz 压到 ≤1/30s/类目，无 UNWRAP 丢弃、无不动点 WARN。
二分定位记录：锁定态（未起 p2p）0%；解锁无连接 0.17s/20s；连接 + 待收敛
状态 CPU 可达 100%（收敛过程中的全库扫描与密文重推所致，收敛后即归零）。
守卫的最坏代价：合入受阻场景重推延迟 ≤30s（折叠一变立即恢复）。

### Z.5.6 连接态 100% CPU 真根因：profile 快照 ts 逐跳递增 ping-pong（已修）

真机二分（锁定 0% / 解锁无连接 0.17s/20s / **建立连接即 100% 且永不收敛**）
+ simpleperf（权限受限不可用）+ 日志定位：`apply_self_profile` 每 ~5s 触发一次，
快照 `incoming.updatedAt` 恒定而本机 file.updated_at 每轮刷新。

根因：`identity/file.rs::patch_profile_fields` **无条件** `updated_at = now_ms()`。
同步采纳路径（apply_self_profile / apply_profile_from_sled）对内容相同的快照
重复调用 → 每 hop 重盖时间戳 → 较新方回发 → 对方采纳再重盖 →
profile-sync 快照 ts 严格递增、两端无限互发（各带一次 scrypt-free 但
昂贵的身份文件重写 + 全量 category 扫描 + 推送），单核吃满。

修复：仅五字段（nickname/avatar/gender/region/signature）实际变更时才推进
`updatedAt`；内容一致的补丁保持时间戳不动 → 交换一轮后 ts 相等、双方
return false，收敛。用户主动编辑语义不变（真实变更照常刷新）。

这是「BUG-1 卡死吃满 CPU」的最后一块拼图：此前修复的同步风暴（解密丢弃
重推、vv 折叠失明、重推无界）都是放大器，本项是连接态持续空转的基线引擎。

关联修复（本轮同交付）：`start_p2p` 30s 超时护栏（kernel/p2p_ops.rs，
须 `handle.enter()` 提供 reactor）；`self_listen_addr_set` 并入通配 listener
的 loopback 展开（消「localhost 拒绝连接」自拨噪音，不影响对外广播与
单机多开互连）。

### Z.5.7 连接态 100% CPU：待 profiler 定位的残余 busy-loop（2026-08-31 挂账）

profile ping-pong 根修后验证：`apply_self_profile` 从每 ~5s 一次降到窗口内
~2 次，时钟收敛生效。但**连接态 CPU 仍 100% 不归零**（手机 PC 端仅 ~16%）。
决定性二分证据：

| 状态 | 手机 CPU |
|---|---|
| 锁定（未起 p2p） | 0% |
| 解锁、p2p 运行、无连接 | 0.17s/20s |
| **建立连接（同步进行中或已完成）** | **~103% 持续不降** |
| WiFi 关闭（连接断开） | **0%（秒降）** |

且与同步内容无关：**全新手机（pm clear 后 recover，无 split-brain、明文
路径）建连后同样 100%**。线程差分：3 个 tokio-rt-worker 各 ~28%/20s 均匀
受热（单一 busy task 应钉住单 worker——均匀分布提示多 handler 类 spin 或
高频短任务洪流），p2p 事件循环为标准 `select!`（会 park），`wait_topic_subscriber`
等有界轮询均排除。simpleperf 被 SELinux/paranoid 拒绝，无法取栈。

结论（2026-08-31 更新："已定位并修复"）：根因不是协议 handler，而是
**每个 dm 入站信封都重跑 scrypt 派生 Kverify**——`handle_dm` 逐信封调用
`derive_kverify_from_password_shared`（scrypt 单次数百 ms），按 ~1 信封/4s
计即满核；"均匀受热的多 worker" 实为阻塞线程池执行 `handle_dm` 的指纹。
修复：`KernelDmHandler` 增加按 pwv salt 键控的 Kverify 缓存（salt 轮换即
失效，口令变更天然安全；`kernel/host/dm_handler.rs`）。真机终验：连接态
CPU 从 ~103% 持续 → **0.0%**（3 分钟采样累计仅 +1s）。qr 收敛测试顺带
从 76s 提速到 52s。

另：开发期「Localhost 无法连接」应用窗口报错 = 裸 `cargo build` 的 debug
exe 走 `devUrl localhost:1420` 而无 vite（`npm run tauri dev` 会拉起 vite
故正常）；内核不受影响（联调全部有效）。E2E/手动跑 exe 时需先
`npx vite --port 1420 --strictPort`。

### Z.5.8 真机终验记录（2026-08-31 深夜，含自动统一版双端）

- 连接态 CPU：8×30s 采样全程 0.0%（此前同状态 103% 永不收敛）；
  全类目 diff 17 Equal / 1 Concurrent（一轮即收敛）/ 1 LocalBehind。
- epoch 折叠两端同含 {phone:21, pc:11}——ikey 双向可见，密钥收敛达成；
  epoch:state LWW 收敛于 rotatedBy=phone（逃逸舱场景）。
- **遗留（D′ 链活性，独立立项）**：设备自身 ack 记录（pwack:{self}）缺失/
  未通告时，对方对该设备的授予门控常闭（pc 侧 pw_grant_gated 反复）。
  现状不阻塞数据面收敛（密钥经 rotated_by 方向单向可达即够），但
  「设备自身 ack 的产生/重发时机」需补一轮专项：解锁时已验证场景
  maybe_ack_on_unlock 幂等跳过不重写 pwack 记录。
- dev_harness 新增 `dump` 动作（按前缀扫 sled 键，debug 构建）——
  真机排障免 UI。

### Z.6 初始同步突发的 UI 冻结：拆批让锁 + 加载遮罩（2026-08-31）

**机制**：同步本就异步（tokio 阻塞线程池），但 `handle_dm` 入站处理整段持
`io_lock`，UI 命令线程的存储写需等同一把锁——初始突发时锁连续被占 →
界面冻结。

- **b（治本）**：大宗 pdsync-data 按 40 条/子批拆分，每子批独立持锁
  （`dm_handler.rs::maybe_chunked_process`，小信封路径不变）。事件/出站
  指令/标志逐子批聚合，语义不变（§X 裸存储不变量不受触及）。
- **a（体验）**：登录/恢复/注册/切换进入主界面显示「数据同步中…」遮罩
  （RootGate.vue），首个同步事件（数据落地）即收起；1.5s 无事件提前收起
  （无可同步数据）；兜底超时（移动 10s / 桌面 6s）必收起。
