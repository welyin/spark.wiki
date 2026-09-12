# org 后续项阶段一批 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：阶段一批（`code/` 工作区 F8 之后的新增部分）——暂存 DoS 三层
> 防护、acl 验签读最新成员表、F7 迁移墓碑化、orgkey/acl golden vectors、
> reconcile 预算检查、P2pError::Timeout、10 文件 rustfmt。
> 裁决依据：[org-followups-batch1](../architecture/sync/org-followups-batch1.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-f8-review](org-f8-review.md) 等四轮。

## 1. 评审范围

- `sync/orgsync/access.rs`：stash envelope `{body, stashedAt}`、
  `ORGKEY_STASH_MAX_PER_ORG=256`、`ORGKEY_STASH_MAX_AGE_MS=24h`、
  `orgkey_stash_count` / `orgkey_stash_age_sweep` helper。
- `kernel/inbound_dm/orgkey.rs`：judge 细化 + 容量闸 + 重评估老化清扫 +
  4 个新单测。
- `kernel/inbound_dm/orgsync.rs`：acl 分支处理前重读成员表。
- `org/service/invite_records.rs`：F7 迁移 in: 记录改墓碑化。
- `spec/vectors/orgkey-acl.json` + `tests/orgkey_acl_vectors.rs`（新）。
- `kernel/org_sync/tick.rs`：S2 候选循环剩余预算检查（<5s 放弃余下候选）。
- `p2p/mod.rs` + `p2p/node/api.rs`：`P2pError::Timeout` 变体 + 18 处迁移。
- rustfmt：本批 10 文件（全仓漂移 1806 处另立专项——评审前三轮已记）。

## 2. 检查项与结果

### 2.1 judge「Drop vs Wait」边界（最危险方向：误 Drop 丢合法投递）

- **owners 不变断言核实**：grant/revoke 均 `acl.owners.clone()` 不变
  （`data_access.rs:196/:245`）✅；但**「reset 必升 epoch」不成立**——
  `data_reset_access` 的 `reset_epoch = max_known_epoch(本地 orgkey 表)+1`
  （:298–299），不回看 acl.epoch；非读者管理员接管（本地无 epoch 密钥）
  时 reset_epoch 可回退（如 acl.epoch 5 → reset 1），合入侧
  `acl-epoch-regress` 检查以 `reset_by.is_some()` 放行回退。
- **由此存在误 Drop 场景**（epoch-only 规则）：旧 acl（epoch 5,
  owners={A}）仍在本地时，reset 后新 owner B 的 epoch-1 投递抢跑先到 →
  `1 ≤ 5 且 B ∉ owners` → 误 Drop → 收端永失 reset 密钥（发端无 pending，
  后续 grant 只全量补投给新读者、revoke 只投新 epoch，R 不在补偿路径
  上）。**必须修，已修复**（见 §3-1）。
- 修复后规则：`!acl.is_empty() && deliver.epoch ≤ acl.epoch &&
  deliver.ts ≤ acl.updatedAt → Drop`——ts 条件把 Drop 限定在「投递先于
  当前 acl 落笔 = 确属当前谱系历史」；竞跑的 reset 后投递 ts 必新于旧
  acl 落笔（ts 在签名覆盖下，中间人不可伪造）→ 回 Wait 暂存自愈。
  泛洪面变化：攻击者取新鲜 ts 可规避 Drop，但落进 256/org 容量闸 + 24h
  老化，有界——三层防护的兜底/卫生层正好接住。

### 2.2 老化 / 容量

- `stashedAt` 用本地接收时刻（body 内 ts 发送方可控，不作依据）✅；
  旧裸 body 兼容读（stashedAt=0 → 下一轮清扫即清，未发版可接受）✅；
  满拒新不清旧（容量闸在 `handle_orgkey_deliver` 的 Wait 分支，WARN 可
  观测）✅；清扫时点 = 暂存写入 + 重评估入口两处，无独立定时器，两处
  口径一致（同一 `orgkey_stash_age_sweep`）✅；不可解析条目视为损坏顺手
  清 ✅。同键去重改按 stashedAt（本地时刻，比原 body.ts 更可信）✅。

### 2.3 acl 验签重读

- acl 分支逐条重读 `get_record(a_org_id)`，异常回退入口快照（不会更糟：
  入口快照已过 from ∈ 成员表 + 复制组闸）；`a_org_id == org_id` 由上方
  scope 检查保证；重读读到的是过了键域白名单 + F1 合并 accessKey 写一次
  守卫的快照，安全面不新增。✅ 同批「org:meta + 创世 acl」一轮合入有新
  集成测试钉住（`acl_verify_reads_fresh_member_table_same_batch`）。

### 2.4 F7 迁移墓碑化

- Equal 拒收路径核实：未迁移自设备推回同 vv 旧记录 → 本地墓碑 pmeta vv
  == 远端 vv → `resolve_personal` 判 Equal 不采纳（测试直接断言
  `ApplyResult::Equal` + 本地不复活）✅；重发经 `put_personal` bump 支配
  墓碑（tombstone=None、vv 超集）✅；不登 dlog（测试断言个人域 dlog 空）
  ——Equal 判定下 dlog 传播确无增量效果，裁决成立 ✅。
- 边界核实：无 pmeta 的记录（F7 raw-bug 产物）在任何设备都无 pmeta
  （pdsync 不带无 pmeta 记录）→ 空 vv 墓碑无推回面对象，无复活面。✅

### 2.5 vectors / Timeout / 预算检查 / fmt

- orgkey-acl 向量：载荷固定键序逐字节 + Ed25519 确定性签名逐字节 + 篡改
  （epoch+1）验签失败 + 构造→解析往返；deliver 密文含随机数不钉字节
  （声明清楚）。✅
- `P2pError::Timeout`：18 处机械迁移，全仓核查无按 `Protocol` 变体判定的
  调用方（`delivery_needs_retry` 对 `Err(_)` 一律重试）——零行为变化。✅
- S2 预算检查：迭代前查剩余预算、不中断在飞请求（外层 timeout 兜底），
  新用例（budget=ZERO → 0 次 pull 发起 + S3 照发）钉住。✅
- rustfmt 本批 10 文件与仓库工具链一致；评审新增代码已过 rustfmt --check。

## 3. 发现问题与处置

### 必须修（评审已直接修复，重跑验证）

1. **judge epoch-only 规则误 Drop 竞跑的 reset 后投递**（正确性硬伤，
   最危险方向命中）：裁决文档 §1 的安全性论证前提「reset 必升 epoch」
   在代码中不成立（reset_epoch 取本地 orgkey 表 max+1，可回退）。
   → 修复：Drop 条件叠加 `deliver.ts <= current.updated_at`
   （`kernel/inbound_dm/orgkey.rs`），注释改写为真实不变量；既有用例
   fixture 修正（acl.updatedAt 100→2000 以正确建模「acl 新于投递」）；
   新增回归用例 `stash_racing_post_reset_deliver_waits_despite_epoch_regression`
   （旧 acl epoch 5 + 竞跑 epoch 1 投递 → 必须 Wait；原规则下误 Drop）。
   单测 9/9 绿。**请架构师会签此规则修正**（epoch-only → epoch+ts）。
2. 无其它必须修项。

### 建议（不阻塞，后续处理）

1. **裁决文档 §1 回写**：「reset 必升 epoch」前提修正 + Drop 规则补 ts
   条件（评审已修代码与注释）；另可考虑治本——`reset_epoch` 取
   `max(orgkey max, 本地 acl.epoch)+1` 进一步收窄回退窗口（全局单调无法
   纯本地保证，stale 接管者残余仍在，故 ts 条件仍必要）。
2. 全仓 rustfmt 漂移 1806 处——同意另立专项（本轮 10 文件局部 fmt 与
   评审三轮记录一致）。
3. `stash_dos_capacity_cap` 用例中断言 `res.orgkey_unbox.is_empty() &&
   res.orgkey_unbox.is_empty()`（重复条件，疑似笔误想断别的）——无害，
   可顺手清理。
4. **存量 flaky 用例移交测试工程师**：评审期间
   `kernel_orgsync_inbound::deliver::member_online_write_denied_maps_access_denied`
   （deliver.rs:282 `unwrap_err` 遇 Ok——B 的 data_save 在 orgq 拒绝应答
   未及时返回时落离线队列返回 Ok）间歇失败（约 2/7 套件运行率）。证据：
   该用例与本批改动零交集（deliver.rs 未动、批内无语义变更触及 orgq
   拒绝路径；评审的 judge 修正仅在 ts > acl.updatedAt 时改变行为，无既
   有用例命中该分支）；失败形态为真 p2p 双内核时序竞态。后续 6 次套件
   运行 + 1 次全量重跑全绿。建议测试工程师加固（拒绝应答窗口等待或
   断言收口到「最终 denied」）。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1193 passed /
  0 failed**（开发自报 1192 + 评审新增回归用例 1；orgkey 单测 9/9、
  orgkey_acl_vectors 2/2、kernel_invite_scope / kernel_orgsync_inbound /
  stall_tests 全绿）。全量共跑 2 次：第 1 次命中上述存量 flaky 用例
  1 败，第 2 次全绿；该套件单独 7 连跑 6 绿 1 败（同一用例）。
- 评审修复经 rustfmt --check（edition 2024）验证与本轮 fmt 口径一致；
  顺手消除了 merge.rs:503 的 unused-variable 警告（F8 自愈链测试遗留）。

## 5. 结论

**修复后通过**。三层 DoS 防护的容量/老化层与 acl 重读、迁移墓碑化、
vectors、Timeout 迁移、预算检查均核实无问题；judge 细化的 epoch-only
规则存在误 Drop 合法投递的正确性硬伤（裁决前提「reset 必升 epoch」
不成立），已由评审修为 epoch+ts 规则并补回归测试，待架构师会签。
