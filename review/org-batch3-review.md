# org 后续项阶段三批（功能补全）— 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：阶段三·功能补全批（`code/` 工作区最新未提交部分）——
> F4 回执可靠性双层、org:invitations@v1 管理面集合、QuickJS data.online\*。
> 设计依据：[org-followups-batch3](../architecture/sync/org-followups-batch3.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-batch2b-review](org-batch2b-review.md) 等七轮。

## 1. 评审范围

- F4 第一层：`kernel/org_ops.rs::deliver_org_invite_reply` 自管重试循环 +
  退避耗尽入 `org:dm:pending:` 队列；`dm_delivery.rs` 导出
  `delivery_needs_retry`。
- F4 第二层：`org/service/invite_records.rs::
  reconcile_outbound_invites_with_members` + 挂接 `orgsync/data.rs`
  （org:meta applied 分支）与 `host/mod.rs`（legacy 快照合入点）。
- invpub 集合：`builtin.rs` 新内建集合、`versioned.rs` 纳管与作用域解析、
  `invite_records.rs` 投影/双写/对账、`org_ops.rs`（发送双写）、
  `org_invite.rs`（回执受理投影同步）、`members.rs`（成员移除投影墓碑化）。
- online ops：`kernel/data_orgq.rs` 编排下沉（`OrgqOnlineCtx` + 三个自由
  函数）、`plugin/host_env/online.rs`（新，四 op）、`runtime_data_hooks.rs`
  PRELUDE、`host_env/mod.rs` 权限映射 + 分发注册。
- 测试：`kernel_invite.rs`（F4 第一层）、`merge.rs`（invpub 同步 + 对账
  两层集成）、`orgq_online.rs` 单测、`host_env/mod.rs` 权限映射用例。

## 2. 检查项与结果

### 2.1 F4 第一层

- 自管重试循环与共享 `deliver_with_retry` 语义一致：同一退避表
  （DM_RETRY_DELAYS 2s/5s）、同一终局分类（`delivery_needs_retry`：
  ok:true 与终态拒绝（blocked 等非 rate-limited）不重试→不入队 ✅）。
- 入队幂等：messageId = `org-invite-reply-{inviteId}`，`enqueue` 按键
  put 覆盖 ✅；Org 空间 pending 键为本地键（raw put，无 pmeta/流量）✅；
  `conv_id: None` → flush 的 `write_back` 空操作（既有兼容，无需改）✅。
- declined 先于投递落库（`org_respond_invite` 既有顺序）✅；终态拒绝
  不回滚本侧状态（测试钉住）。
- **发现缺口**：p2p 未启动时旧代码直接 return 不入队——裁决 §1.2 写明
  「重试耗尽（**或即时判定不可达**）后入队」，p2p 未启动正是即时不可达。
  → 评审已修（§3-1）。

### 2.2 F4 第二层（对账兜底）

- 触发点 = org:meta 两合入点（orgsync applied 分支重读最新记录 +
  legacy 快照合入后），语义「invitee 在成员表 ⟹ 必已接受」成立（加入
  只能经 accept 编排）；标 accepted + 投影同步 + OrgInviteUpdated 事件
  两处均接线。✅
- inviter_root 取值：outbound 记录 = 本机账号所发，两处分别传
  `ctx.my_root_id` / 当前账号 rootId ✅。
- **残余**（建议 1）：本地 `org_add_member` 直达加成员（绕过邀请流）时
  无对账触发——若先邀请后直达加人，outbound pending 会悬置到下一次
  org:meta 合入才收敛。低频且自愈，不阻塞。

### 2.3 invpub 集合（安全面重点核查）

- **投影不含 inviteCode** ✅——`invpub_projection` 值仅
  inviter/invitee/status/createdAt/updatedAt，集成测试断言
  `pv.get("inviteCode").is_none()` 钉住边界。
- 双写原子性：单 batch 两键（版本化句柄逐键记账）✅；对账路径两键各
  put_personal（两写非单 batch，但均为幂等推进，无脱节面）。
- remove_member 投影墓碑化：按 inviter 或 invitee 维度命中（rootId 无
  冒号，段比较安全），版本化句柄删除即自动墓碑 + org 域 dlog（
  `org_scope_of` 新增 invpub → org:invitations@v1 解析正确）✅。
- F7 边界清晰：原记录（org:inv:out:）仍 personal 域，投影是派生公开
  元数据（设计 §2.1 口径），builtin 头注与枚举注释均写明。✅
- 键无碰撞（双维度定键）有测试钉住（同邀请人两人 / 两邀请人同一人）。✅
- 协议守护会签：`org-orgsync.md` §20.2.3 加行为待办（本批流程既定，
  记录在此追踪）。

### 2.4 QuickJS data.online\*

- 权限映射：onlineGet/onlineQuery → storage:read，onlineSave/
  onlineDelete → storage:write，与既有 data.* 同轴（有测试）✅。
- encrypted 写加密：`encrypt_for_org_write` 与 data_save 同口径
  （encrypt_orgd_value + KeyUnavailable 映射）；delete 跳过加密（注释
  明示 Null 不加密）✅。
- 编排下沉忠实：Tauri 门面语义逐行核对不变（query 投递后读缓存、write
  三态 Option<bool>、ctx 缺失回退入队）；三态应答（accepted/denied/
  queued）以 resolved 值返回而非 reject——新 API 自定契约（PRELUDE
  注释已写明三态），见建议 2。
- callId 配对：照搬 sys.exec.start 的 startAsync/settleAsync 模式，所有
  出站路径（含 join 失败兜底）都回填 callId ✅；无新增泄漏面。
- 插件线程零 block_on（spawn_blocking 内同步上下文才 block_on 节点
  命令通道）✅。

### 2.5 规范与注释

- 新代码落点正确（online.rs 落在本轮新拆的 host_env/ 目录）；
  头注/为什么注释齐全；权限映射表注释同步。✅

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **F4 第一层：p2p 未启动时回执直接丢弃不入队**（裁决 §1.2 的「即时
   判定不可达也入队」漏网）——`deliver_org_invite_reply` 的
   `let Some(node) = ... else { return }` 早退。
   → 修复：提取 `enqueue_pending` 闭包（退避耗尽与 p2p 未启动两路共用），
   p2p None 分支直接入队。`cargo check` 绿。

### 建议（不阻塞）

1. 本地 `org_add_member` 直达路径无对账触发（先邀请后直达加人 →
   outbound pending 悬置至下次 org:meta 合入自愈）——可在 facade 补一行
   对账调用，或维持现状（低频自愈）。
2. online 写三态以 resolved 值返回（denied 不 reject）——新 API 自定
   契约可接受，但 `plugin-background.md` 后台 API 表增补时应逐字写明
   「denied 不 reject」与 Tauri 通路的差异（设计 §3.2 的文档项）。
3. `org-orgsync.md` §20.2.3 的 org:invitations 行待协议守护会签落笔
   （流程既定，追踪于此）。
4. 对账路径两键分两次 put_personal（非单 batch）——幂等无脱节，若追求
   严格原子可合 batch，不必现在做。
5. 存量 flaky 用例（batch1 记录建议 4）继续观察。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1211 passed /
  0 failed**（与开发自报一致；评审修复为等价重构 + 新增分支，未新增
  用例数）。修复后全量重跑含 kernel_invite / merge（invpub + 对账）/
  plugin runtime 套件全绿。
- 评审修复（enqueue 闭包提取）`cargo check` 绿，行为等价重构 + 新增
  p2p-None 入队路径。

## 5. 结论

**修复后通过**（一处必须修已由评审直接修复）。F4 双层的终局分类、
幂等入队、对账语义核实成立；invpub 安全边界（不含 inviteCode）有断言
钉住；online ops 权限/加密/异步配对与 Tauri 通路口径一致。协议守护
会签项（§20.2.3 加行）按流程追踪。
