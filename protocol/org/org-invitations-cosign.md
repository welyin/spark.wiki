# org:invitations 内建集合（管理面邀请投影）— 协议守护会签记录

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：[org-orgsync](org-orgsync) §20.2.3 新增内建集合 `org:invitations@v1`
> 表行（管理面邀请聚合，`org:invpub:` 键域）
> 依据文档：[org-followups-batch3 §2](../../architecture/sync/org-followups-batch3)（设计）、
> [f7-invite-scope-cosign](f7-invite-scope-cosign)（F7 会签，边界对照）
> 结论：**修订后通过**（表行原文准确；补落投影值线形与 dlog 路由两处字节级
> 细节，见 §3）

## 1. 表行核对（规格 vs 设计 vs 实现）

| 表行声明 | 核对 | 结论 |
| --- | --- | --- |
| 集合 `org:invitations@v1`，all-members 内建 | `builtin.rs:46/:55/:108-114`：Invitations 变体，name `org:invitations`、version `"1"`、入 `all()`（[; 3]），内建集合 accounts 恒 all-members（模块头注） | ✅ |
| merge = `lww-record` | `builtin.rs:73-75`：Invitations → `MergeRule::LwwRecord` | ✅ |
| 键域 `org:invpub:{orgId}:{inviterRoot}:{inviteeRoot}`（双维度定键） | `builtin.rs:103` data_prefixes = `org:invpub:{orgId}:`；`invite_records.rs:292-294` `org_invpub_key` 逐段一致 | ✅ |
| 值不含 inviteCode | `invite_records.rs:299-316` `invpub_projection` 值 = `{inviter, invitee, status, createdAt, updatedAt}`，无 inviteCode 字段；出站记录 `invite_code: None`（org_ops.rs:584，本就不存邀请码）——安全声明**属实** | ✅ |
| 真源是 personal 域 `org:inv:out:`，同 batch 双写 | `invite_records.rs:325-343` 发送路径单 batch 双写（out 记录 + 投影）；`org_ops.rs:589-595`、`inbound_dm/org_invite.rs:229-237`（回执受理置终态同口径）、对账路径（invite_records.rs:386-389）均同步投影 | ✅ |
| org:invpub: 纳管版本化/删除路由 | `versioned.rs:113`（managed）、`:138`（is_org_key）、`:150-153`（org_scope_of → org:invitations@v1） | ✅ |

## 2. 与 F7 会签的边界一致性

- F7 裁决 `org:inv:in:/out:` 退出 orgsync、仅经 pdsync `org:inv` category
  自设备同步；本次 `org:invpub:` 是**独立键域**，两键域不重叠：
  pdsync `org:inv` category 前缀为 `org:inv:in:`/`org:inv:out:`
  （pdsync.rs:91-92），**不覆盖** `org:invpub:`（前缀字节层面即分叉：
  `org:inv` 后一个是 `:`，一个是 `p`）；
- 投影仅 Outgoing 方向有（`invpub_projection` 对入站记录返回 None），
  入站记录维持 F7 裁决不进 orgsync——边界表述无矛盾；
- 可见性口径（邀请元数据全员可见）属设计裁决（batch3 §2.1 红线 5 论证），
  协议面如实反映。

## 3. 连带修订（本会签直接落笔，规格字节级补全）

表行原只写「值不含 inviteCode」，投影值的**完整线形**与 dlog 路由未落
规格。已补：

1. **§20.2.3 新增「管理面邀请投影」条目**：钉住值线形
   `{inviter, invitee, status, createdAt, updatedAt}`（投影随 orgsync-data
   上线，值形状属字节级协议面）、同 batch 双写规则、仅 Outgoing 有投影、
   `org:invpub:` 非 pdsync category（附前缀不覆盖的字节依据）；
2. **§20.2.3 双面规则补 `org:invpub:` 路由**：实现中 invpub 删除
   `is_org_key` 命中 org 域 dlog（作用域 org:invitations@v1）**且**非
   orgd:/org:coll: 前缀故同登个人域 dlog（versioned.rs `tombstone_local`
   路由）——与存量键同型双登，规格原枚举未覆盖，已补一句；
3. **§20.2「个人域 dlog 例外」枚举**：「存量组织键例外」→「存量组织键与
   `org:invpub:` 例外」，与双面规则对齐。

其余章节无需连带更新：§20.2 存储键表本就只列 orgsync 通用键族（内建集合
数据键由 §20.2.3 承载，先例如此）；存量键 pdsync category 枚举（`org:meta`/
`ct:org`/`org:inv`）不受新增集合影响。

## 4. 信封线形与 golden vectors

- 改动为新增集合声明 + 键域，信封线形（hello/need/data 字段布局）零变化；
- `code/spec/vectors/orgsync.json` 不涉及邀请投影键域，无失效（本轮未重跑
  测试——code 零改动，上轮 F7 会签已实证 3/3 绿；构造器与向量均未触碰）；
- 新旧混跑：旧端白名单不收 invpub 键（B3 整批拒收噪音），flag-day 立场
  见设计 §2.3，协议面无需增订。

## 5. 漂移登记（非本会签范围，备查）

1. **`builtin.rs:117` 注释枚举**：`builtin_collection_by_name` 的 doc 注释已
   随 F7 清掉 `org:invites`，但未补 `org:invitations`（现为
   「`org:structure`/`org:contacts`；F7 起 org:invites 已退出」）——提请
   执行开发顺手补全枚举。
2. **对账路径双写原子性**：`invite_records.rs:378-389`（org:meta 对账置
   accepted）为两次独立 `put_personal`（非单 batch）——设计 §2.1 对该路径
   仅要求「同步投影」，未要求原子；失败窗口为「out 记录已终态、投影未更新」，
   下轮 hello 反熵可收敛。登记备查，不阻塞。

## 6. 会签结论

**修订后通过**：§20.2.3 新表行与设计、实现严格一致，「不含 inviteCode」
安全声明属实；与 F7 边界无矛盾；本会签补落投影值线形与 dlog 路由两处
字节级细节（§3），规格与实现对齐完毕。
