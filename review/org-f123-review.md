# org F1/F2/F3 修复批次 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：org-vv-fix 之后的三批未提交改动（`code/` 工作区）——
> 批次一 F3 重投接线、批次二 F1 org:meta 结构化合并、批次三 F2 声明收敛 +
> F3 残余两项裁决（§7.1 收端暂存 / §7.2 pending 键迁出）。
> 设计依据：[org-meta-lww-fix](../architecture/sync/org-meta-lww-fix.md)、
> [org-acl-genesis-fix](../architecture/sync/org-acl-genesis-fix.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：[org-vv-fix-review](org-vv-fix-review.md)

## 1. 评审范围

- 批次一：`kernel/data_access.rs`（`OrgkeyDeliverCtx` / `plan_orgkey_deliveries`
  / `plan_pending_orgkey_resend` 共享原语提取）、`kernel/dm_delivery/spawn.rs`
  （`deliver_with_retry` 提取）、`kernel/host/dm_handler.rs` +
  `dm_handler/replies.rs`（`orgkey_resend_trigger` 验签判定 +
  `spawn_orgkey_pending_resend`）、`inbound_dm.rs` / `kernel/mod.rs` 可见性。
- 批次二：`org/meta_merge.rs`（新，`merge_org_meta_record`）、
  `kernel/inbound_dm/orgsync.rs`（`apply_org_meta_record_merged` Concurrent 分流）。
- 批次三：`sync/orgsync/builtin.rs` + `collect.rs`（声明并入 org:structure
  键域）、`plugindata/decl_converge.rs`（新，确定性收敛）、
  `kernel/inbound_dm/orgkey.rs`（三态 `OrgkeyJudge` + 暂存 +
  `reevaluate_orgkey_stash`）、`sync/orgsync/access.rs`（stash/pending helper +
  键改名 `orgkey-pending:`）、`host/mod.rs`（legacy 快照平面重评估触发）、
  `InboundDmResult.orgkey_unbox` 改 `Vec`（全仓机械更新）。
- 测试：`org/meta_merge.rs` 内单测、`kernel_orgsync_inbound/merge.rs`（新）、
  `data_access_tests.rs`、`access_tests.rs`、`orgsync/tests.rs`、e2e 脚本与
  e2e_node 命令扩展。

## 2. 检查项与结果

### 2.1 正确性

| 检查项 | 结论 |
| --- | --- |
| `merge_org_meta_record` 确定性 | ✅ 记录秩 `(updated_at, canonical 字节)` 全序与方向无关；members/extra 经 BTreeMap + sort_members 归一；双端各算结果逐字节一致（方向无关性测试钉住） |
| 合并 vv 支配双输入 | ✅ 落库 pmeta.vv = `merge_version_vectors(local, remote)`，ts 取 max，node_id=None，不 bump 本机分量、不写序号键（无回声）；集成测试断言本机分量不动 + 收敛后再交换判 Equal |
| **members 并集去重** | ❌→✅ **发现成员翻倍 bug，已修**（见 §3 必须修 1） |
| 声明收敛 `(declaredAt, declaredBy)` 小者胜回声风险 | ✅ 败方原位替换以胜者远端 meta 落库（不 bump 本机分量，测试断言无 node-b 分量）；收敛后 vv 相等 → 重放判 Equal；确定性单胜者，无互推。`decl_converge` 不依赖 vv 门控而按值秩收敛——分析过降级/乱序场景，收敛方向唯一 |
| orgkey 三态分类 | ✅ 真拒绝（线形非法/recipient 不符/sender 不符/非成员/签名错/已有 ≥ epoch）→ Drop 不暂存（专项测试钉住）；「同步未到」两点位（owners 校验失败、sender accessKey 缺失）→ Wait 暂存；签名验算恒在 Unbox 之前——**暂存不绕过任何密码学把关** |
| reevaluate 触发覆盖 | ✅ orgsync-data 的 acl 分支（含本地胜出保留）与 org:meta 分支（落库时）+ legacy 快照平面（host/mod.rs）。org:meta 判 Local/Equal 不触发，但此前到达路径（orgsync 落库 / legacy / 本地发布）均已有触发，覆盖闭合 |
| `orgkey_unbox` Vec 机械更新 | ✅ grep 全仓约 30 处站点全部更新，无 `Option` 旧用法残留；host 侧聚合改 `extend` |
| **同批 acl/声明处理顺序** | ❌→✅ **发现永久死锁，已修**（见 §3 必须修 2） |

### 2.2 安全面

- `orgkey_resend_trigger`：kind 检查 + `verify_envelope`（签名/from 绑定/to==本机/
  新鲜度窗口）+ hello body parse 全过才触发重投；伪造信封不能驱动出站
  （专项测试覆盖非 hello kind、畸形 body、to 非本机三路径）。✅
- 暂存内容 = 未验证密文包裹，重评估时完整重放校验链（含验签）；伪造投递
  即使被暂存，重评估时验签失败 → Drop 清除，永不授予权限。✅
- 暂存 DoS 面：见 §3 建议 1（开发已自提，设计挂复议）。

### 2.3 一致性

- 实现与两份设计文档逐条对齐（含 §7 两项裁决的落点）；协议规格
  `org-orgsync.md` §20.2.1（收敛规则）/§20.2.3（键域表 + whole 语义注记）/
  §20.3（裁剪注记 + 线形示例修正）已同步回写，README 索引已登记。✅
- 头注/注释同步良好（meta_merge 模块头三条结构不变量、collect.rs F2-P1
  注记、access.rs 命名空间不变量）；例外两处由评审修复（§3 必须修 3）。
- `cargo check`：本次改动文件零警告（存量警告同上轮记录）。

### 2.4 测试质量

- F1 集成测试钉中间性质（合并后双 accessKey 俱在、合并 vv 支配、本机分量
  不动、逐字节收敛、不动点无出站）；F2 测试钉收敛胜者、无回声、创世 acl
  接受、幂等重放、策略冲突保留先见者；F3 roundtrip 测试走到「收端解出的
  epoch 密钥与 owner 侧逐字节一致」——均为真钉行为而非凑绿。
- **发现的断言盲区**：merge 单测全部用 `find()` 取成员，对「成员重复」失明
  （幂等测试在翻倍的稳定不动点上凑绿）——已由评审补 `members.len()` 断言。

## 3. 发现问题与处置

### 必须修（评审已直接修复，重跑验证）

1. **`merge_org_meta_record` 成员翻倍**（正确性硬伤）：
   `low_by_root.keys().chain(high_by_root.keys())` 对双侧共有成员的 rootId
   迭代两次，每次并发合并成员表翻倍（探针实测：1+2 成员输入产出 3 成员、
   再合并产出 4，含重复 rootId）。现有测试全部失明（find 式断言 + 翻倍
   不动点上幂等凑绿）。
   → 修复：键集经 `BTreeSet` 并集去重后迭代（`org/meta_merge.rs:62-68`）；
   4 个单测 + F1 集成测试补 `members.len()` 断言钉住。修复后重跑幂等探针
   （含同 `updated_at` 字节兜底路径 × 49 组合）0 违规——模块头注的
   「确定性/幂等/秩支配」三不变量修复后名副其实。
2. **`handle_orgsync_data` 同批 acl 抢跑声明 → 永久死锁**（正确性硬伤）：
   F2-P1 把声明并入 org:structure 键域后，采集按前缀序
   （`org:meta` → `org:acl:` → `org:coll:`，builtin.rs 键域序）排列批次，
   创世 acl 排在声明**之前**；acl 创世锚校验（`declaredBy == 签名方`）在
   本地无声明时失败 → 整批拒收 → 排在后面的声明永不落地 → 下轮同批同序
   同败。设计 §2.3「抢跑整批拒、下轮收敛」在确定性坏序下不成立。新增回归
   测试 `genesis_acl_and_decl_in_same_batch_converge` 复现
   （`acl-genesis-signer-not-declared-by`）。
   → 修复：合入循环前两趟稳定排序，acl 记录一律最后处理
   （`kernel/inbound_dm/orgsync.rs:417-430`；max_dseq 为 max 聚合与顺序无关）。
   修复后该测试转绿，kernel_orgsync_inbound 41 全绿。
3. **注释小修**：`orgkey.rs` reevaluate 文档注释 typo（"hhost" → host）。

### 建议（不阻塞，后续处理）

1. **orgkey 暂存 DoS 面**（开发已自提，设计 §7.1 挂复议）：owners 校验失败
   一律 Wait 且暂存键含攻击者可控的 epoch 维度 → 恶意成员可灌任意数量
   暂存且永久保留（重评估恒 Wait 不清）。有界因素 = 须为成员 + 每条体积小。
   建议后续：per-org 暂存容量上限，或细化判定「本地 acl 非空且
   deliver.epoch ≤ acl.epoch 且 sender ∉ owners → definitive Drop」。
2. **acl 验签用函数入口成员表快照**：同批「org:meta（携带 signer
   accessKey）+ acl」时 acl 因 `acl-signer-no-access-key` 被拒一轮（组织
   meta 虽已先合入，`record` 快照不刷新），靠下轮重推自愈。建议后续 acl
   验签改读最新成员表（或在 org:meta 合入后刷新局部快照）。
3. **e2e 规避编排可退役**：`scenario_org_orgq.py` 仍保留「临时晋升 B 拉取
   声明」绕过；F2-P1 + 同批顺序修复后声明经 org:structure 全员可达且同批
   有序，建议联调时移除该编排并直连验证（设计 §4 联调项）。
4. `merge.rs` 测试 helper `exchange_structure` 的 LocalAhead 分支注释含糊
   （"本函数即 sender 侧视角的反向……"），实际路径已被收敛断言覆盖——
   建议后续澄清或补 LocalAhead 方向用例。
5. 仓库级 rustfmt 漂移依旧（前轮已记）：本机 rustfmt 1.9.0 与全仓风格
   不一致，建议统一工具链或 CI 固定版本。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1174 passed /
  0 failed**（= 开发自报 1173 + 评审新增回归用例 1；含 kernel_orgsync_inbound
  41、meta_merge 单测 7、orgkey 暂存三态用例、pending 键命名空间守卫）。
- 修复 1 验证：meta_merge 单测 7 绿 + 临时幂等探针（49 组合含字节兜底
  路径）0 违规 + kernel_orgsync_inbound 全绿。
- 修复 2 验证：新回归测试修复前红（`acl-genesis-signer-not-declared-by`）、
  修复后绿；同文件其余 40 用例无回归。

## 5. 结论

**修复后通过**。两个正确性硬伤（F1 合并成员翻倍、F2 同批顺序死锁）由
评审发现并已修复、补断言钉住、全量测试 1174 绿；F3 重投接线与暂存方案的
安全面（验签完整性、暂存不绕密码学把关）核查无问题。建议项 5 条不阻塞
合并；建议 1（暂存 DoS）与设计 §7.1 的复议挂账同轨，建议随下次联调一并
评估建议 3（e2e 规避退役）。
