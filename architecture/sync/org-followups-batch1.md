# org 系后续项·阶段一批裁决（暂存 DoS / acl 验签快照 / F7 迁移复活窗口）

> 状态：**已实施**（2026-09；用户拍板「记录在案的后续项全部做掉」的
> 阶段一批）。§1 判定细化经评审核实前提勘误（「reset 必升 epoch」不成
> 立）后按**评审修正版**（叠加 `deliver.ts ≤ acl.updatedAt` 条件）落地，
> 架构师会签认可——见 §1 前提勘误；治本建议（reset_epoch 并入
> acl.epoch 取 max）列 §1 末可后续项。来源：[review/org-f123-review](../../review/org-f123-review)
> 建议 1/2、[review/org-f7-review](../../review/org-f7-review) 建议 1、
> [review/org-f8-review](../../review/org-f8-review) 建议 1，外加两项口径确认
> （§4/§5，无需裁决，开发直接做）。

## 1. orgkey 暂存 DoS 面（f123 建议 1 / f8 建议 1）

**问题**：`orgkey-deliver-stash:` 无容量上限；`judge_orgkey_deliver` 的
owners 校验失败一律 Wait（`kernel/inbound_dm/orgkey.rs:204–211`）；暂存键含
攻击者可控的 epoch 维度（`orgkey-deliver-stash:{orgId}:{collection}:{sender}:{epoch}`）
→ 恶意成员可灌无限暂存且永久保留（重评估恒 Wait 不清）。

**裁决：三层组合——判定细化（主）+ per-org 容量上限（兜底）+ 老化（卫生）**。

1. **判定细化（主，评审修正版——会签认可）**：owners 校验失败分两种
   情形拆开——**本地 acl 非空 且 `deliver.epoch ≤ acl.epoch` 且
   `deliver.ts ≤ acl.updatedAt` 且 sender ∉ owners → definitive Drop**
   （不暂存）。**前提勘误（评审核实，原裁决不成立处）**：原安全性论证
   依赖「owners 创世与 reset 间不变、**reset 必升 epoch**」——前半句
   成立（grant/revoke 只动 readers，reset 才重写 owners），后半句
   **不成立**：`data_reset_access` 的 reset_epoch = 本地 orgkey 表
   max_known+1（`kernel/data_access.rs:293–299`），不回看 acl.epoch，
   非读者管理员接管时可回退（5→1），合入侧 resetBy 显式允许回退。
   真实反例：reset 后新 owner 的 epoch-1 投递抢跑先到（收端仍持旧
   acl epoch 5）→ epoch-only 规则误 Drop → 收端永失 reset 密钥。
   **ts 条件的正当性**：竞跑的 reset 后投递其 ts 必新于本地旧 acl 的
   落笔时刻（updatedAt）→ 回 Wait 暂存，待 reset acl 到达后 owner
   校验通过、重评估解包自愈；`deliver.ts` 在 sender 签名覆盖下
   （deliver_sign_payload 绑 ts），中间人不可伪造。残余面：发起方
   （成员）自取新鲜 ts 可规避 Drop，但落进容量闸 + 老化（下两条），
   有界。时钟偏斜安全性：Drop 分支只在 sender ∉ 当前 owners 时到达，
   而 owners 仅在创世/reset 变更——reset 后新 owner 的投递先过 owner
   校验（不进入本分支），reset 前 owner 的历史投递被 Drop 正是正确
   语义（历史密文 reset 后本就读不了），偏斜不改变该结论。
   acl 缺失/为空（epoch 0）或 `deliver.epoch > acl.epoch`
   （acl 陈旧、正常抢跑窗口）→ 维持 Wait；
2. **per-org 容量上限（兜底）**：每 org 暂存 ≤ **256 条**，达到上限拒绝新
   暂存（打 WARN，不清既有条目）。取值依据：合法暂存是同步窗口内每
   （集合 × epoch × sender）一条，量级为个位数；256 留两个数量级余量，
   256 × ~200B ≈ 50KB 有界可忽略。拒绝新暂存而非淘汰旧条目——旧条目
   可能是合法待投递，攻击者灌入的条目被容量闸挡在门外即可；
3. **老化（卫生）**：暂存条目带**本地接收时刻**（不用 body 内 deliver.ts——
   其在签名覆盖下但发送方可任意取值，不可作老化依据），超过 **24h** 未
   解出的条目在暂存写入/重评估时点顺手清除（不设独立定时器）。合法暂存
   在 acl/org:meta 到达后分钟级解出，24h 为极端离线窗口的宽松上限。

理由：判定细化消除攻击者的主要杠杆（epoch 维度灌水在 acl 到位且投递
确属历史后立即 Drop；ts 条件把 reset 竞跑挡回 Wait 自愈）；容量上限
兜住「acl 永不到位/集合不再活跃」的残余窗口；老化保持槽位长期可用。
三者均为本地机制，零协议变化。

**改动点（文件级）**：

- `code/core/src/kernel/inbound_dm/orgkey.rs`：`judge_orgkey_deliver` 的
  owners 失败分支细化（:204–211）；`OrgkeyJudge::Wait` 暂存前容量检查；
- `code/core/src/sync/orgsync/access.rs`：stash helper——值加本地接收
  时刻、`orgkey_stash_count(org)`、写入/扫描时按 24h 老化清除。

**测试要求**：acl 到位 + 旧 epoch + 非 owner → Drop 不暂存；**reset 回退
竞跑**（本地旧 acl epoch 高、新 owner 低 epoch 投递 ts 新于
acl.updatedAt）→ Wait 暂存、reset acl 到达后重评估解包（评审已补该回归
用例）；acl 缺失 / acl 陈旧（deliver.epoch 更大）→ 仍 Wait；容量 256
灌满后新暂存被拒且既有条目不动；老化条目在重评估时清除；合法链路回归
（deliver 抢跑 acl → 暂存 → 重评估解包）不动。

**治本建议（可后续）**：`data_reset_access` 的 reset_epoch 计算并入
`acl.epoch` 取 max（`max(max_known_epoch, acl.epoch) + 1`）——从源头
消除 epoch 回退，届时 §1 的 ts 条件可保留为防御纵深但不再是正确性
依赖。评审已记录，列后续项。

## 2. acl 验签读最新成员表（f123 建议 2）

**问题**：`handle_orgsync_data` 在函数入口读一次成员表快照
（`kernel/inbound_dm/orgsync.rs:358`），`apply_acl_record_verified` 沿用该
快照；同批「org:meta（携带 signer accessKey）+ acl」时 org:meta 虽已先
合入（两趟排序 acl 最后），快照不刷新 → `acl-signer-no-access-key` 拒一轮，
靠重推自愈。

**裁决：确认修改——acl 分支处理前重读成员表**（在
`apply_acl_record_verified` 入口或合入循环 acl 分支处重新
`OrganizationService::get_record`），弃用函数入口快照做 acl 验签。

理由与风险：

- 与「同批两趟排序、acl 最后处理」（f123 修复 2）语义一致：acl 验签本应
  见到同批已合入的 org:meta，读最新快照是修复的补齐而非新语义；
- 安全面不新增风险：org:meta 合入本身已过 from ∈ 复制组 + 键域白名单 +
  F1 结构化合并（accessKey 写一次守卫）——重读读到的是过了全部既有闸
  的快照；
- 成本可忽略（每条 acl 记录一次 sled get）；仅 acl 分支重读，其余分支
  沿用入口快照（它们不依赖 accessKey 段）。

**改动点（文件级）**：`code/core/src/kernel/inbound_dm/orgsync.rs`
（acl 分支重读成员表并传入 `apply_acl_record_verified`）。

**测试要求**：同批「org:meta（含 signer accessKey）+ 创世 acl」一轮合入
成功（不再依赖重推）；既有 acl 验签负向用例（非 owner 签名/坏签名/时间
窗外）不回归。

## 3. F7 迁移裸删的 pdsync 复活窗口（f7-review 建议 1）

**问题**：`migrate_org_invites_out_of_orgsync`
（`org/service/invite_records.rs:222–269`）对 `org:inv:in:*` 裸删（不墓碑、
不进 dlog）；未迁移的同账号自设备可经 pdsync 把记录推回已迁移设备
（无本地 pmeta → 无条件采纳）；复活终态记录还会被「终态不重置」幂等
卡住邀请人重发的恢复路径。

**裁决：改墓碑化删除，但不登 dlog、不 bump vv**——比评审建议（墓碑 +
个人域 dlog 传播）更简，同等效果：

- 迁移对每条 in: 记录：删本体 + 写墓碑 pmeta（**vv 保留既有分量不
  bump**，与迁移函数内声明墓碑化同口径）；
- 未迁移自设备推回旧记录：本地墓碑 pmeta vv == 远端记录 vv →
  `resolve_personal` 判 **Equal 拒收**——复活窗口关闭；
- 折叠侧两端 vv 一致 → 无 diff、无重复流量，故**无需 dlog 传播**（dlog
  推送的墓碑在对端判 Equal 本就不生效，登了也是噪音）；未迁移设备上的
  记录由其自身迁移时自清（各自 unlock 迁移，收敛方向不变）；
- 重发恢复不受阻：邀请人重发 → 入站写经 `put_personal` bump 到
  `{X:n+1}` 支配墓碑 → 正常落库。

理由：Equal 拒收 + 折叠无差已经完整关闭复活窗口；dlog 传播的唯一增量
效果（让未迁移设备提前删记录）会被 Equal 判定落空，不值得引入。多设备
部分升级窗口的行为从「可复活、可能卡死重发」收敛为「复活被拒之门外，
各自迁移后干净」。

**改动点（文件级）**：`code/core/src/org/service/invite_records.rs`
（`migrate_org_invites_out_of_orgsync` 的 in: 分支：删本体 → 删本体 +
写墓碑 pmeta；函数头注释同步）。

**测试要求**：迁移后对端推旧记录（同 vv）→ Equal 拒收、本地不复活；
重发邀请（bump 后 vv 支配墓碑）→ 正常落库；迁移幂等（二次运行无操作）；
pdsync category 保留断言（f7-review 建议 2 已指出的有价值断言）不回归。

## 4. 口径确认：orgkey/acl golden vectors 补最小组

确认口径：对齐 `spec/vectors/` 已有 orgsync 组的做法补 orgkey-deliver 与
acl 线形的最小向量组（信封构造/解析各 1–2 条），不追求覆盖矩阵——这两
组线形自 F2/F3 起已冻结，向量组是回归基线而非设计输入。开发直接做，
无需裁决。

## 5. 口径确认：reconcile 候选循环内剩余预算检查

确认口径：按 [org-sync-stall-fix](org-sync-stall-fix) §6 可后续项原定
语义实施——reconcile 的逐候选/逐组织循环在每次迭代前检查 tick S2 阶段
剩余预算，不足即放弃本轮余下候选（不中断在飞的一次请求）。这是 F6 修复
的细化而非新机制，开发直接做，无需裁决。

## 6. 汇总

| 项 | 结论 | 分级 |
| --- | --- | --- |
| 1 暂存 DoS | 三层组合：判定细化（acl 到位 + 旧 epoch + **投递 ts 先于 acl 落笔** + 非 owner → Drop；评审修正版）+ per-org 256 上限 + 24h 老化 | 已实施（会签） |
| 2 acl 验签快照 | acl 分支重读最新成员表 | 本次做 |
| 3 F7 复活窗口 | 墓碑化（vv 不 bump、不登 dlog） | 本次做 |
| 4 golden vectors | 口径确认（补最小组） | 本次做（开发直接） |
| 5 reconcile 预算检查 | 口径确认（按 stall-fix §6 原语义） | 本次做（开发直接） |

回归基线：core 全量（1184+ 新增用例）绿 + kernel_orgsync_inbound /
kernel_invite_scope 全绿；联调不新增收口条件（1–3 均为本地机制）。
