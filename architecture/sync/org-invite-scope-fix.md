# 邀请记录键碰撞修复设计（F7：org:invites 退出全员集合 + 入站显式记账）

> 状态：**方案已定，待实施**（2026-09 立项；阻塞多被邀请人 join，
> 优先级高——修复后须复跑 org_orgq 终验至稳定全绿）。
>
> 来源：O2 终验 [testing/org-o2-acceptance](../../testing/org-o2-acceptance) §3 F7
> （证据归档 `temp/o2-acceptance/f7-invite-clobber/`；当日 8 次 org_orgq
> 运行 5 次命中）。验收记录 §5 给了两个方向（①键加 invitee 维度 + 存量
> 迁移；②入站记录纳入受管写），本文裁决为**作用域修正 + 显式记账**——
> ①的 rekey 不采纳（理由见 §2.1），②以修正后的形态采纳（§2.2）。

## 1. 问题精确描述（文件:行号）

1. **键碰撞**：入站邀请记录键 `org:inv:in:{orgId}:{inviterRootId}`
   （`org/invite_record.rs:84–86`）——同一邀请人 A 先后邀 B、C 时，B/C
   各自设备上的入站记录**同键**；出站键 `org:inv:out:{orgId}:{invitee}`
   存在同构缺陷（两管理员邀同一人 = 同键，见 §2.1）；
2. **无 pmeta 写入**：入站处理器 `handle_org_invite`
   （`kernel/inbound_dm/org_invite.rs:118`）调 `put_invite_record_pdsync`——
   该函数记账已下沉中间件、函数体只剩裸 `put`（`org/service/invite_records.rs:35–53`），
   而入站 handler 按 sync-storm-fix §X 结构不变量持有的是 **raw 存储**
   （`host/dm_handler.rs:68`）→ 版本记账被沉默跳过，记录无 pmeta；
   `orgsync` 合入对无本地 meta 的键**无条件采纳**远端版本
   （`resolve_personal` 首分支，`sync/personal.rs:382–385`）——实测更旧的
   远端记录也能覆盖更新的本地 pending；
3. **传播面错位**：`org:inv:in:` 属于 all-members 内建集合 org:invites
   （`sync/orgsync/builtin.rs:91–95`、`:153–161`）→ B 的已接受记录（经
   内核门面落库、带 pmeta）经 B→C orgsync 直达 C 同键覆盖 C 的 pending
   （记录 id 被换成 B 的 inviteId）→ C 应答时
   `find_incoming_invite_by_id` 查无此 id（`kernel/org_ops.rs:665–666`）
   报「组织邀请不存在」。且「终态不重置」幂等使覆盖**粘滞**：A 重发邀请
   的 upsert 撞上 B 的 accepted 终态记录，不重置状态，C 永久卡死。

### 1.1 复核结论：邀请记录本就不该是 all-members 集合

- **入站记录是 invitee 私有的应答状态**：含 inviteCode（接受邀请的
  入场凭据载体——payload 本身只是引导/寻址信息，`org/invite.rs:39–56`，
  无密钥材料，但记录语义是「我被谁邀请、我应答没有」，对他人无意义）；
- **出站记录是 inviter 的记账**：多管理员互见 pending 邀请是真实需求，
  但属管理面聚合，可由后续定向查询补——不构成全员驻留的理由；
- 旧模型「组织元数据全员全量」是粗粒度历史遗产（org-data-sync §2
  「逐字节一致」口径），邀请记录是其中唯一含**跨账号私有一对一关系
  状态**的键族——F7 正是这个错位的实证；
- 附注：今天 in: 记录**已经在**经 orgsync 泄漏（F7 里 B 的记录到达 C
  即实证）——不是「修复引入的隐私变化」，而是「既有泄漏面随修复关闭」。

## 2. 修复设计（裁决）

### 2.1 P1：org:invites 内建集合整体退出 orgsync（in/out 双向回归 personal 域）

- `sync/orgsync/builtin.rs`：`BuiltinOrgCollection::Invites` 从
  `all()`/声明注册/键域/`legacy_org_key_scope` 中移除——`org:inv:in:` 与
  `org:inv:out:` 不再是任何 orgsync 集合的数据键域；
- **pdsync 侧不动**：`org:inv` category（`sync/pdsync.rs:60`，in+out 两
  前缀）保留——邀请记录继续经个人域在**自设备间**同步（invitee 换设备
  仍能应答，inviter 换设备仍能对账），这是唯一正当的同步面；
- 删除路由随之自然回落：`legacy_org_key_scope` 不再命中 →
  `versioned.rs` 删除只登个人域 dlog（墓碑随 pdsync 自设备传播）；
- **键形状不变、不加 invitee 维度**：scoping 修正后键只在账号内存在，
  `org:inv:in:{orgId}:{inviter}` 在 invitee 账号内天然唯一（同一邀请人
  重复邀请幂等原地更新），碰撞面消失——rekey 是无谓的存量迁移成本，
  且若未来再入任何集合，invitee 维度也救不了语义错位。**验收建议①
  （rekey）不采纳**；
- org:structure/org:contacts 两内建集合不受影响（结构/通讯录确为全员
  数据）。

### 2.2 P2：入站/回执写路径显式版本记账（验收建议②的修正形态）

「纳入受管写」不能靠给入站 handler 换版本化句柄实现——§X 不变量
（入站持 raw 存储）是有意的防回声结构，不动。采既有先例
（`inbound_dm/orgq.rs:102`：入站 raw 存储上直调 `put_personal` 显式
记账）：

- `handle_org_invite`（org_invite.rs:118）：`put_invite_record_pdsync`
  调用点改为显式 `crate::sync::put_personal(storage, ctx.node_id, &key,
  &json, now)`——入站记录是**本机事实**（我收到了邀请），记账对象 =
  本机 nodeId，per-node 序号，自设备 pdsync 立即可见；
- `handle_org_invite_reply`（org_invite.rs:202–215）同修正（出站记录的
  状态流转同样写在入站 raw 路径上——同一潜伏缺陷的另一落点）；
- `put_invite_record_pdsync`/`mark_invite_status_pdsync` 的命名陷阱
  （raw 句柄上沉默无记账）随调用点清理收口：门面调用方（版本化句柄）
  维持中间件自动记账；函数注释修正为「记账依赖调用方句柄」并指向
  本裁决，防再犯（评审检查点：`_pdsync` 后缀函数的 raw 调用方）。

### 2.3 存量迁移与兼容性

- **零键迁移**（键形状不变）；
- **泄漏记录清理（升级迁移，一次性）**：扫 `org:inv:in:` 前缀**全部
  删除**（含 `pmeta:org:inv:in:*`）——自有与泄漏记录无法区分（记录无
  invitee 字段），且被覆盖设备上的自有 pending 已是粘滞坏态；恢复路径
  = 邀请人重发（幂等 upsert 重建干净记录）。可接受性依据：邀请是短
  周期流程、当前全线未发版（O1–O4 工作区改动）、F4 回执可靠性本就
  挂账待收口。被否方案「保留 pending 只删终态」：无法区分自有/泄漏，
  残留记录会持续污染邀请列表 UI；
- **存量 org:invites 声明记录**（`org:coll:{orgId}:org:invites@v1`，已
  随 orgsync 流出）：随迁移墓碑化删除；旧端漂浮的同名声明为空集合
  （无数据键），无害；
- **新旧混跑**：旧端仍把 inv:* 纳入 org:invites 折叠并推送，新端无该
  集合声明 → 旧端单向 diff 重推、新端整批拒收（B3 键域为空）——流量
  噪音，无数据错误。沿用 F2 同一立场：**flag day**（未发版，无公网
  存量节点）；若发版计划要求灰度，按 F2 §6 能力位方案补（可后续）。

### 2.4 协议规格影响（协议守护落笔）

- `wiki/protocol/org/org-orgsync.md` §20.2.3 内建集合表：**删除
  org:invites 行**；补一句「邀请记录为 per-account 关系状态，仅经
  pdsync 自设备同步，不进 orgsync 流量」；
- `wiki/protocol/org/org-invite.md`：信封线形不变，无需修订；
- 本裁决修订 [org-data-sync](org-data-sync) §2「已有组织元数据全部是
  all-members 集合、与旧模型逐字节一致」的口径——邀请记录例外化
  （§8 挂账条同步标注）。

## 3. 改动文件清单（预估）

| 文件 | 改动 | 分级 |
| --- | --- | --- |
| `code/core/src/sync/orgsync/builtin.rs` | 移除 Invites 内建集合（枚举/all()/键域/legacy_org_key_scope 的 in/out 分支） | **必须** |
| `code/core/src/kernel/inbound_dm/org_invite.rs` | invite/reply 两 handler 的写改显式 `put_personal` 记账 | **必须** |
| `code/core/src/org/service/invite_records.rs` | `_pdsync` 函数注释修正（记账依赖调用方句柄 + 指向本文） | **必须** |
| 升级迁移（内核启动迁移处，实施时定位） | 扫删 `org:inv:in:*` + 其 pmeta + org:invites 声明墓碑化 | **必须** |
| `code/core/src/kernel/org_sync/orgsync_hello.rs` 等 | 零改动（集合列表由声明扫描驱动，声明移除后自然退出 hello） | — |
| `code/core/src/sync/pdsync.rs` | 零改动（org:inv category 保留） | — |
| `wiki/protocol/org/org-orgsync.md` | §20.2.3 删行 + 注记 | **本次一并**（协议守护） |
| `code/core/src/sync/orgsync/tests.rs`（:616/:654 涉及 inv: 键域的用例） | 按新键域断言修正 | **必须** |
| 多管理员互见 pending 邀请的管理面聚合 | 定向查询/管理面集合，另行立项 | 后续 |
| F4 org-invite-reply 回执可靠性 | 与本次迁移的「重发恢复」语义互补，保持独立挂账 | 后续 |

## 4. 测试要求

- **F7 靶心回归（单测级）**：同一邀请人 A 邀 B、C；B 接受（带 pmeta）
  → 断言 B 的 in: 记录**不出现**在任何 orgsync 折叠/增量/白名单内；
  C 的 pending 不被任何远端版本覆盖；C 应答成功（不再报「组织邀请
  不存在」）；
- **同构 out: 用例**：两管理员邀同一人——双方 out: 记录各自留存
  （仅本地 + 各自 pdsync），无互盖；
- **显式记账**：入站 invite/reply 写后 pmeta 存在且 vv 为 per-node 序号；
  自设备经 pdsync 收讫入站记录（多设备应答能力）；
- **迁移**：预制 in: 记录 + pmeta + org:invites 声明 → 迁移后三者清净，
  out: 记录保留；
- **回归**：kernel_orgsync_inbound / unit_org / org_vectors 全绿；
- **联调终验**：org_orgq 复跑至稳定全绿（验收记录 §5 的收口条件），
  并观察 F6 抖动是否随邀请链路修复消退。

## 5. 风险

- 迁移清空 in: 记录会丢未应答邀请——靠邀请人重发恢复（重发幂等），
  已与 §2.3 的可接受性依据绑定；若试点已有真实用户数据，需先公告
  「升级后未应答邀请需重发」；
- org:invites 声明的存量漂浮与新旧混跑重推噪音（§2.3）——flag day
  接受；
- 「_pdsync 函数在 raw 句柄上沉默无记账」是**类级陷阱**（F7 的第二
  成因就是它）——本次只修邀请两调用点；其余 `_pdsync` 函数的 raw
  调用方面普查列为可后续（评审/执行开发配合，可借 debug 断言暴露）。

## 6. 分级

**本次必须做**：P1（Invites 退出 orgsync）+ P2（两 handler 显式记账 +
命名陷阱注释修正）+ 迁移清理 + §4 测试与 org_orgq 终验复跑 +
规格 §20.2.3 修订。

**可后续做**：多管理员 pending 邀请管理面聚合（立项另行评估）；F4 回执
可靠性；`_pdsync` 函数 raw 调用方全面普查；新旧混跑能力位（仅当发版
计划要求）。
