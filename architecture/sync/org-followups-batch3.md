# org 系后续项·阶段三批设计（邀请回执可靠性 / 管理面邀请聚合 / QuickJS 在线查询）

> 状态：**方案已定，待实施**（2026-09；用户拍板「记录在案的后续项全部
> 做掉」的阶段三·功能补全批）。来源：F4（[org-o2-acceptance](../../testing/org-o2-acceptance)
> §3 F4）、[org-invite-scope-fix](org-invite-scope-fix) 可后续项、
> [org-data-sync](org-data-sync) §8 挂账「QuickJS 后台运行时内同步在线
> 查询」。阶段一批见 [org-followups-batch1](org-followups-batch1)。

## 1. F4：org-invite-reply 回执可靠性

### 1.1 现状（文件:行号）

- 回执投递 = `deliver_org_invite_reply`（`kernel/org_ops.rs:714–743`）：
  构造信封后 `spawn_deliveries_with_retry(..., DM_RETRY_DELAYS)`——仅
  2s/5s 两次退避重试（`kernel/dm_delivery.rs:39`），邀请人离线/瞬态
  不可达即永久丢失（实测约半数试运行邀请人收不到接受回执，出站记录
  停留 pending）；
- 被邀请人侧本地状态先行落库（`org_respond_invite`，org_ops.rs:661–707），
  回执丢失不影响邀请人本侧加入，只留邀请人侧 pending 悬置；
- 已有基建：`dm_offline` 统一离线队列（`dm_offline/service.rs`——
  PendingRecord.kind 自由形态，已有 chat/feed/friend-request/`sync-`
  先例）+ `flush_pending_for_recipient`（`kernel/dm_delivery/flush.rs:98–137`：
  逐条 dm_direct 重发，`ok:true` 应答出队、终态拒绝出队、瞬态留队）
  + `on_peer_app_ready` 触发；**组织空间队列**
  （`org:dm:pending:{orgId}:`）的 flush 触发不依赖联系人关系（按组织
  成员表端点，host/mod.rs:459–502）——邀请人不必是好友，正对口径。

### 1.2 方案：双层（可靠投递 + 成员表对账）

**第一层·入队补投**：`deliver_org_invite_reply` 在重试耗尽（或即时
判定不可达）后把信封入 `org:dm:pending:{orgId}:` 队列（kind =
`org-invite-reply`，messageId = `org-invite-reply-{inviteId}`——同
inviteId 幂等覆盖）；flush 走既有 Org 空间通道（邀请人端点上线即补投）。
`write_back` 对该 kind 为空操作（发送侧本地状态已落库，无需回写消息
状态）；终态拒绝（如 blocked）出队并打 WARN 保留本地 accepted 状态
（邀请人已不可达/拒绝语义由邀请人侧记录自洽，不回滚本侧已加入事实）。
与 F7 后邀请记录回归 personal 域无冲突——回执是 dm 通道行为，邀请
记录本身不进 orgsync 的裁决不变。

**第二层·成员表对账（丢信自愈兜底）**：邀请人侧在 org:meta 合入点
（orgsync `handle_orgsync_data` 的 org:meta applied 分支与 legacy
`apply_incoming_snapshot` 两处）发现「某 outbound pending 邀请的
invitee 已在成员表」→ 原地标 accepted + 发 `OrgInviteUpdated` 事件。
语义正当性：invitee 出现在成员表 ⟹ 其必已接受（加入只能经 accept
编排）——回执只是通知，成员表才是事实源。此层使「回执永久丢失」也
收敛，第一层只决定收敛速度。

### 1.3 改动文件清单（预估）

| 文件 | 改动 |
| --- | --- |
| `code/core/src/kernel/org_ops.rs` | `deliver_org_invite_reply`：重试耗尽入 Org 空间 pending 队列 |
| `code/core/src/kernel/dm_delivery/flush.rs` | `write_back` 对 `org-invite-reply` kind 的空操作分支（或确认现默认已兼容） |
| `code/core/src/kernel/inbound_dm/orgsync.rs` + legacy 快照合入点 | org:meta 合入后的 outbound 邀请对账（标 accepted + 事件） |
| `code/core/src/org/service/invite_records.rs` | 对账 helper（按 org 扫 outbound pending ∩ 成员表） |

### 1.4 测试要求与兼容性

- 邀请人离线时接受 → 回执入队；邀请人上线（端点连接）→ flush 补投
  到达、出站记录标 accepted；
- 回执永久丢失（故障注入：邀端丢信）→ 成员表对账层自愈（invitee
  入表后 outbound 记录转 accepted + 事件）；
- 同 inviteId 重复补投幂等（入站 handler 终态不重置已有口径）；
- 终态拒绝出队不回滚本侧状态；
- 兼容性：线形零变化（信封 kind 既有）；pending 队列键族既有；
  新旧混跑下旧邀请人端无对账层——第一层补投仍使其收敛。

## 2. 多管理员互见 pending 邀请（管理面聚合）

### 2.1 现状与定案

F7 裁决（[org-invite-scope-fix](org-invite-scope-fix)）把邀请记录整体退出
orgsync——`org:inv:out:` 是邀请人本地记账，其他管理员看不到 pending
邀请。「定向查询 vs 管理面集合」两方向**定案为管理面集合**：

- 新建内建 **all-members** 集合 `org:invitations@v1`，键域
  `org:invpub:{orgId}:{inviterRoot}:{inviteeRoot}`（**双维度定键**——
  F7 的碰撞缺陷在键形上根除：同邀请人多人、多邀请人同一人均不撞）；
- 值 = 公开邀请元数据 `{inviter, invitee, status, createdAt, updatedAt}`
  ——**不含 inviteCode**（出站记录本就不存邀请码，投影维持此边界）；
- 可见性口径：邀请元数据（谁邀了谁、状态）按 §7 红线 5 属组织内公开
  元数据（成员表 added_by 本就全员可见），all-members 驻留使管理面
  离线可读、零查询通道依赖；
- **被否方向**：data-accounts 集合 + orgq 定向查询——可用性依赖数据
  账号在线、读写要走路由/受理/缓存全链，为低频管理面列表引入的复杂
  度不成比例；若未来证明邀请元数据需收窄可见性，再以新代际迁移；
- 真源仍是 personal 域 `org:inv:out:` 记录；`org:invpub:` 是**派生
  投影**——邀请发送/状态流转（回执受理、对账置 accepted）时与原
  记录**同一 batch** 双写（版本化句柄一次 batch 两键，原子）；org:meta
  对账置 accepted 时同步投影；成员移除/邀请撤销走墓碑（org 域 dlog
  既有机制传播）。

### 2.2 改动文件清单（预估）

| 文件 | 改动 |
| --- | --- |
| `code/core/src/sync/orgsync/builtin.rs` | 新增内建集合 `org:invitations@v1`（merge=lww-record，键域 `org:invpub:{orgId}:`） |
| `code/core/src/org/service/invite_records.rs` | 投影读写 helper（invpub 键构造/双写/墓碑） |
| `code/core/src/kernel/org_ops.rs` | 邀请发送/回执受理处双写投影 |
| `code/core/src/kernel/inbound_dm/org_ops` 合入点 | 对账置 accepted 时同步投影 |
| `wiki/protocol/org/org-orgsync.md` | §20.2.3 内建集合表新增一行（**协议守护落笔**） |

### 2.3 测试要求与兼容性

- 双管理员互见：A 邀 C pending → B（管理员）经 orgsync 收讫投影可见；
  A 侧转 accepted 后 B 侧投影同步转终态；
- 键无碰撞：同邀请人两被邀请人 / 两邀请人同被邀请人各共存；
- 投影不含 inviteCode（断言值内无该字段）；F7 回归（in: 记录仍
  personal 域，不进任何 orgsync 流量）；
- 兼容性：新增集合声明 + 键域，新旧混跑下旧端白名单不收 invpub 键
  （B3 整批拒收噪音）——沿用未发版 flag-day 立场；旧端管理面退回
  本地视图，无错误。

## 3. QuickJS 后台运行时内同步在线查询

### 3.1 现状（文件:行号）

- 在线 orgq 投递编排是 `Kernel` 同步方法（`kernel/data_orgq.rs:1–28`：
  在途记录 + `Handle::block_on` dm 直发 + 轮询在途消失，8s 有界超时）；
  Tauri 命令与 iframe 桥两通路经此层；
- QuickJS 后台通路**不能 block_on**（插件线程约束，`plugin/host_env_orgq.rs:1–9`），
  org data-accounts 集合的写只能离线入队、读只能读成员侧缓存——
  「在线」能力当前只有经桥（iframe → 壳层 → Tauri → Kernel）承担，
  纯后台插件（无视图）拿不到在线查询/受理；
- 可复用的异步宿主调用模式已存在：`sys.exec.start`/`sys.fetch.start`
  （`plugin/host_env.rs:1174–1222`）——host op spawn 到内核 runtime
  （内部 `spawn_blocking`），完成经 `event_tx` 回流，prelude 按 callId
  配对兑现 Promise；插件线程零 block_on。

### 3.2 方案：复用 start/事件配对模式，新增在线 data ops

- 新增四个宿主 op：`data.onlineGet` / `data.onlineQuery` /
  `data.onlineSave` / `data.onlineDelete`（载荷同 `data.*` 对应物 +
  orgId；权限映射沿用 storage:read/write，host_env.rs:363–371 表内加行）；
- 实现 = `sys.exec.start` 同款适配层：spawn 内核 runtime +
  `spawn_blocking` 调 data_orgq 投递编排，完成经 event_tx 回流兑现
  Promise（含 8s 超时/降级语义——超时回退缓存语义/入队确认，与
  Tauri 通路口径一致）；
- **编排下沉**：`data_orgq.rs` 的投递编排从 `impl Kernel` 下沉为
  「共享格 + runtime handle」自由函数（与 F3 `OrgkeyDeliverCtx` 的
  「两侧资源形态不同、装配规则一份」同模式），Kernel facade 与
  QuickJS 适配器共用一份规则；
- PRELUDE 侧配对 callId → Promise（既有模式）；插件后台 API 表
  （[plugin-background](../plugins/plugin-background)）实施时增补
  `spark.data.online*` 一行说明；
- 既有同步 ops（缓存路由/离线入队）**行为不变**——在线 ops 是增量，
  插件按能力选择；iframe 桥通路不动。

### 3.3 改动文件清单（预估）

| 文件 | 改动 |
| --- | --- |
| `code/core/src/kernel/data_orgq.rs` | 编排下沉为共享格自由函数（Kernel facade 改为薄转发） |
| `code/core/src/plugin/host_env.rs`（或 host_env_orgq.rs） | 四个 online op + 权限映射行 + spawn_blocking 适配 |
| `code/core/src/plugin/runtime.rs` PRELUDE | callId 配对 + `spark.data.online*` JS 包装 |
| `code/core/src/kernel/mod.rs` / facade | `data_*` 改调下沉后的自由函数 |
| `wiki/architecture/plugins/plugin-background.md` | 后台 API 表增补（实施时同步） |

### 3.4 测试要求与兼容性

- runtime 层（runtime.rs 既有 bare_host 测试基建）：online 查询在有
  在线数据账号（假目录）时经 Promise 返回数据；无在线数据账号回退
  缓存语义；写入 onlineSave 的受理/denied/超时三态；
- 权限门：未授权插件调 online ops 被拒绝（Promise reject）；
- 回归：kernel_orgsync_inbound / plugin runtime 套件全绿；iframe 桥
  通路行为不变（桥侧测试不回归）；
- 兼容性：纯增量 op，存量插件零影响；零协议变化。

## 4. 汇总

| 项 | 结论 | 协议影响 | 分级 |
| --- | --- | --- | --- |
| 1 F4 回执可靠性 | Org 空间 dm:pending 入队补投 + org:meta 合入点对账双层 | 无线形变化 | 本次做 |
| 2 管理面邀请聚合 | 内建 all-members 集合 `org:invitations@v1`（`org:invpub:` 双维度定键投影，不含 inviteCode）；定向查询方向被否 | §20.2.3 加一行（协议守护） | 本次做 |
| 3 QuickJS 在线查询 | `data.online*` 四 op，复用 sys.exec.start 异步配对模式 + data_orgq 编排下沉共享格 | 无 | 本次做 |

回归基线：core 全量绿 + kernel_orgsync_inbound / kernel_invite_scope /
plugin runtime 套件绿；联调：F4 项以「邀请人离线接受 → 上线补投」
e2e 序列收口（scenario_org 族扩展）。
