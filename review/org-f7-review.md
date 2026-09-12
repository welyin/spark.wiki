# org F7 邀请记录键碰撞修复 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：F7 批次（`code/` 工作区 org-vv-fix / F1–F3 之后的新增部分）——
> org:invites 退出 orgsync + 入站显式记账 + unlock 存量迁移。
> 设计依据：[org-invite-scope-fix](../architecture/sync/org-invite-scope-fix.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-vv-fix-review](org-vv-fix-review.md)、[org-f123-review](org-f123-review.md)

## 1. 评审范围

- `sync/orgsync/builtin.rs`：删除 `BuiltinOrgCollection::Invites`（枚举/
  name/merge/data_prefixes/all）+ `legacy_org_key_scope` 移除 org:inv 分支。
- `kernel/inbound_dm/org_invite.rs`：`handle_org_invite` /
  `handle_org_invite_reply` 两 handler 改显式 `put_personal` 记账。
- `org/service/invite_records.rs`：`_pdsync` 函数命名陷阱注释 + 新增
  `migrate_org_invites_out_of_orgsync`。
- `kernel/identity/login.rs`：unlock 挂接迁移（幂等、失败不阻塞）。
- 连带：`sync/versioned.rs`（dlog 路由注释）、`org/service/create.rs`、
  `kernel/org_sync/orgsync_hello.rs`（内建集合注册注释/范围）、
  `org/service/mod.rs`（导出）。
- 测试：新增 `tests/kernel_invite_scope.rs`（3 用例）+
  `orgsync/tests.rs` / `plugindata/tests.rs` / `unit_org/service/create.rs`
  断言修正。
- 文档：`protocol/org/org-orgsync.md` §20.2.3 删行 + 例外化注记（协议守护
  会签 `protocol/org/f7-invite-scope-cosign.md` 已在）。

## 2. 检查项与结果

### 2.1 残留引用 / 死路径

- 全仓搜 `Invites` / `org:invites` / `org:inv`：生产代码无残留引用
  （`BuiltinOrgCollection::Invites` 全部站点随枚举删除由编译器收尸；
  `declare_builtin_org_collections` / hello 补注册均经 `all()` 驱动，自动
  缩为 2 个集合）。✅
- pdsync 面确认不动：`pdsync.rs:60` `org:inv` category（in+out 两前缀）
  保留；`versioned.rs::managed()` 经 `category_for_key` 仍覆盖 org:inv 键——
  门面路径写邀请记录照常产生 pmeta（自设备同步不断）；仅
  `legacy_org_key_scope` 不再命中 → 删除路由回落个人域 dlog。与设计 §2.1
  逐条吻合。✅
- **发现两处过期注释**（§3 必须修 1）。

### 2.2 put_personal 记账时机

- `handle_org_invite`：upsert（终态不重置由 Some 分支不碰 status 保证）→
  `put_personal(...) ?` 在会话/消息 append 之前；失败经 `?` 整体报错，
  此前无其它写，无「先记账后报错」半态。✅（后续步骤失败留「记录已落、
  通知未落」为存量行为，见 §3 建议 3。）
- `handle_org_invite_reply`：读记录 → pending 校验（终态不重置）→ 改字段 →
  单次 `put_personal`——io_lock 内单线程无并发窗口；重复应答被 pending
  校验拦截（幂等）。相比旧实现（status 与 nickname 两次写两次 bump）合并为
  单次写，严格更好。✅
- `_pdsync` 命名陷阱收口：剩余调用方仅 `kernel/org_ops.rs:574/:687` 两处
  门面路径（版本化句柄，中间件自动记账）；raw 调用方已清零。✅

### 2.3 迁移正确性

- 扫删边界：`ORG_INV_IN_PREFIX` = `org:inv:in:` 精确前缀，无误伤面；
  记录 + pmeta 成对删除。✅
- 声明过滤 `ends_with(":org:invites@v1")`：集合名 charset
  （`is_valid_collection_part` 禁 `:`）下 `name` 只含一个 `:`，该后缀只能
  精确匹配 `org:coll:{orgId}:org:invites@v1`——已核实无误伤。✅
- 墓碑 pmeta：保留既有 vv（不 bump）、node_id=None、tombstone=Some(true)
  ——符合「迁移不是同步写事件」；测试断言 vv 分量原值（seq 4）。✅
- 幂等：in: 扫空即无操作；声明「记录不在且 pmeta 缺/已墓碑」跳过；二次
  执行 (0,0) 有用例钉住。✅
- unlock 失败仅 `eprintln!` 不阻塞登录：与 kernel 既有非致命告警口径一致
  （eprintln! 是全 kernel 的既定惯例），设计明确允许重试（每次 unlock
  重跑）。✅
- **复活窗口**见 §3 建议 1。

### 2.4 测试质量

- 用例 1（靶心）：入站记录 pmeta 存在且 per-node 序号 → 泄漏远端版本
  （同键、他节点 vv、更旧 ts——F7 实测形态）经合入**不覆盖**本地 pending
  （`!did_apply()` + 记录 id/status 不变 + `find_incoming_invite_by_id` 可查）→
  orgsync 面三断言（键域 None / 折叠空 / 增量空）→ reply 落点同构验证
  （status 流转 + nickname 合并 + pmeta）。真钉行为。✅
- 用例 3（迁移）：三者清净 + out: 保留 + 对照声明不动 + 墓碑 vv 不 bump +
  幂等。✅
- 用例 2 的「无互盖」部分是双独立 MemoryStorage，断言天然成立（凑数感）；
  真正有价值的是 pdsync category 保留断言。见 §3 建议 2。

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **两处过期注释**（规范 §2.3「代码改了注释必须同步改」）：
   - `sync/orgsync/builtin.rs:108`：`builtin_collection_by_name` 文档仍列
     `org:invites`——已改为两集合并注明 F7 退出。
   - `kernel/inbound_dm/orgsync.rs:522`：F5 注释仍把 `org:inv` 列入存量键
     枚举——已修正并注明 F7。

### 建议（不阻塞，后续处理）

1. **迁移裸删的 pdsync 复活窗口**：in: 记录裸删（不墓碑、不进 dlog）后，
   未迁移的同账号自设备可经 pdsync 把记录推回已迁移设备（无本地 pmeta →
   无条件采纳）；若复活的是泄漏终态记录，「邀请人重发」恢复路径仍被
   「终态不重置」挡住，需下次 unlock 再迁移自愈。影响面 = 多设备账号的
   部分升级窗口（未发版、flag day 下概率低），且收敛方向正确（全部设备
   迁移后即稳定）。建议：in: 记录改墓碑化删除（与声明墓碑化同口径，经
   个人域 dlog 传播给自设备），或在设计文档 §2.3 写明该窗口与自愈条件。
2. 用例 2 可强化：把「两管理员互见/互盖」写成同 orgsync 域内的折叠/增量
   断言（当前双独立存储的互盖断言恒真）。
3. `handle_org_invite` 后续步骤（系统会话/卡片消息 append）失败留
   「记录已落、通知未落」半态——存量行为、非本次引入；重投幂等
   （同键 upsert + 消息 id 去重）可兜底，列为存量观察。
4. 仓库级 rustfmt 漂移依旧（前两轮已记）。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1177 passed /
  0 failed**（较前轮 1174 +3 = 新增 kernel_invite_scope 3 用例；
  kernel_orgsync_inbound 41、unit_org、org_vectors 10 等回归基线全绿）。
- 迁移用例、靶心用例、命名空间守卫均在本轮跑通。

## 5. 结论

**修复后通过**（两处必须修为注释同步，已直接修复）。F7 三件套（作用域
退出 + 显式记账 + 存量迁移）实现与设计逐条对齐，pdsync 自设备面确认不受
影响，删除路由回落正确，靶心测试真实钉住「泄漏远端版本不覆盖 pending」。
建议 1（复活窗口）与本设计的 flag-day 立场相容，不阻塞；联调终验
（org_orgq 复跑至稳定全绿）按设计 §4 仍属验收收口条件，由测试/联调角色
执行。
