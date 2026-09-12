# org F8 org:meta 读-改-写脱节修复 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：F8 批次（`code/` 工作区 F6 之后的新增部分）——
> `update_record_atomic` 原子段原语 + org:meta 全写入口收敛 + 收侧 WARN 观测。
> 设计依据：[org-meta-rmw-fix](../architecture/sync/org-meta-rmw-fix.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-vv-fix-review](org-vv-fix-review.md)、[org-f123-review](org-f123-review.md)、
> [org-f7-review](org-f7-review.md)、[org-f6-review](org-f6-review.md)

## 1. 评审范围

- `org/service/atomic.rs`（新）：`update_record_atomic` 原语（持
  `OrgMetaWriteLock` → 读记录记 base_vv → mutate → 提交前重读 pmeta，
  基线推进则三路合并 → save_record 落库）+ 单测 ×3。
- 写入口收敛：`members.rs`（4 个 `_pdsync` 变体 + `get_recovery_view`）、
  `settings.rs`（4 个）、`members_access.rs`（`publish_access_key_pdsync`）、
  `snapshot_apply.rs`（`apply_incoming_snapshot` / `apply_node_info_claim`
  加 io_lock 参数，各自拆「变更段」）。
- 穿锁：`kernel/org_sync/mod.rs`（ctx 加 io_lock）、`p2p_ops.rs` 注入、
  `org_sync/pull.rs`、`recovery.rs`、`org/pull.rs`、`host/mod.rs` 三处、
  `kernel/org_ops.rs` 8 facade + `accept_invite`、`data_access.rs`。
- 收侧观测：`inbound_dm/orgsync.rs` Remote 覆盖致 members 减少打 WARN。
- 测试：`merge.rs` 自愈链用例 + 21 处调用点适配。

## 2. 检查项与结果

### 2.1 锁正确性（首要核查点）

- **同一把锁**：`Kernel::io_lock`（`kernel/mod.rs:270` 单点创建）分别克隆给
  `KernelHost`（→ `KernelDmHandler`，入站落库持锁点 `dm_handler.rs:114`）、
  `OrgSyncContext`（`p2p_ops.rs:143/:214/:505`）、各 facade 直传
  ——facade 写、入站合入（orgsync + legacy 快照）、worker 写四方共享同一
  `Arc<Mutex<()>>`。原子段与入站合入互斥成立，修复前提成立。✅
- **重入死锁排查**（std::Mutex 不可重入）：全部 `update_record_atomic`
  调用方逐一核实**不在持锁态**——facade 只 `Arc::clone` 不传 guard；
  host 三处 P2pHost 方法由 p2p 事件循环线程调用（该线程不持 io_lock）；
  worker 任务不持 io_lock；mutate 闭包内只做存储写（tx 追加）与内存变更，
  无嵌套原语调用。✅
- **跨 await**：原语是同步 fn，guard 不出临界区，构造上不可能跨 await
  持锁；跨 await 编排（accept_invite 的 block_on 拉取）在段外完成、快照
  作为 mutate 输入——与设计 §2.2-2 拆段一致。✅

### 2.2 原语正确性

- base_vv 触发判定精确：比较整 vv（Option 语义含「无 pmeta → 有 pmeta」
  跃迁）；mutate 不写 org:meta pmeta（附属写只碰 org:tx: 键），无自触发；
  raw 句柄 read_vv 恒 None → 自动退化为普通 RMW（无 pmeta 面无脱节）。✅
- mutate 返回 false 幂等无写（单测钉住）；各 mutate 拆段均为「校验/探测
  在前、附属写仅在有变更路径」——无「附属写已落而返回 false/Err」的
  半态（抽查 claim 回填、publish_access_key、update_org_info 三处）。✅
- vv 支配双输入：三路合并后版本化句柄基于最新 pmeta bump →
  {外部分量保留, 本机分量+1}（单测断言 {node-a:7, node-b:2}）。✅
- 三路合并复用 `merge_org_meta_record`——其确定性/幂等/去重已由 F1 轮
  评审修复并钉住。✅

### 2.3 收敛完整性（org:meta 写入口普查）

全仓扫 `save_record`/`save_record_pdsync`/`organization_key`/`org:meta:` 写：
- `_pdsync` 生产写入口全部走原语（facades + worker pull/claim/recovery）；
- 裸变体（`add_member` 等）仅测试调用（grep 核实无生产调用方）；
- `create.rs` 创建路径未改——新建记录无基线无脱节面，成立；
- `create.rs:228` 删除为终结操作（墓碑 bump 基于提交时点 pmeta，无内容读，
  无 RMW 窗口）；`snapshot_apply.rs:159` 新建快路径同理；
- 入站两平面（orgsync F1 分流 / pdsync 自设备 / legacy 快照）均非本地写
  语义，不在原语收敛范围（入站由 io_lock 互斥保护）。
- 结论：worker 侧覆盖面本轮评审补齐普查，无漏网路径。✅

### 2.4 收侧 WARN

- 仅在 `did_apply()` 且 members 实际减少时触发；合法踢出同触发属设计
  明示（§2.3），仅观测不拦截、不刷屏（踢出是低频显式操作）；日志对
  rootId 截断 16 字符（防泄漏口径一致）。✅

### 2.5 测试质量

- 原语级确定性复现（commit_hook 注入入站合入）钉住三路合并 + vv 支配 +
  最新基线 bump；无注入逐字节一致、幂等无写两对照用例齐全。✅
- 自愈链集成测试（`merge.rs::org_meta_detached_record_self_heals_via_third_party_merge`）
  复现脱节 → 丢成员 → 第三方 Concurrent 合并复活 → 回流康复全环；设计
  偏差（末段走 org-pull 而非 C 回推）在测试注释中如实标注。✅

## 3. 发现问题与处置

### 必须修

无。本轮未发现正确性/规范硬伤（首要怀疑点「锁不同一」经核实不成立）。

### 建议（不阻塞，后续处理）

1. **设计文档 §2.3 自愈链口径回写**（文档归架构师维护，评审不动笔）：
   自愈末段写为「C 回推 → A 判 Remote」，但 C 的信封被「from ∈ 成员表」
   前置挡住（A 已丢 C）。实际通道有二：(a) org-pull 反熵（测试采用）；
   (b) **orgsync 中继**——B 等仍在 A 成员表内的成员收 C 的合并版后判
   Remote 整值覆盖，再向 A 推送/被 A 拉取（B 的信封过闸）——该通道无需
   C 直连 A，生产可达性比文档口径更宽。建议回写时补全。
2. 原语的 raw 句柄退化路径无单测（代码走查平凡正确：`read_vv` 恒 None
   → 不触发合并）。可后续补一例防回归。
3. `publish_access_key_pdsync` 等保留未使用的 `node_id` 参数
   （`let _ = node_id`，注释「保留以稳定签名」）——可接受；若后续清理
   签名可一并去掉（涉及 21 处调用点再适配，成本自负）。
4. 仓库级 rustfmt 漂移依旧（前轮已记）。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1184 passed /
  0 failed**（与开发自报一致：lib 505 = 前轮 502 + atomic 3 用例；
  kernel_orgsync_inbound 42 = 41 + 自愈链 1 用例）。
- 无新增编译警告。

## 5. 结论

**通过**（无必须修项）。F8 的核心风险点（锁同一性、重入死锁、跨 await
持锁、写入口漏网）逐一核实均闭合；原语语义与测试质量达标；设计已知残余
（踢出-合并交错复活、存量脱节靠自愈链）均有明示且接受理由成立。
收口条件「org_orgq 连跑 ≥15 次全绿」（兼 F6 收口）由测试工程师执行。
