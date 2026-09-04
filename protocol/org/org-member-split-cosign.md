# 阶段四A·P1 per-member 成员记录分拆 — 协议守护会签记录

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：[org-orgsync](org-orgsync) §20.2.3 的 P1 改动（org:structure@v1
> 键域增 `org:member:{orgId}:` 行 + per-member 注记）
> 依据文档：[org-member-split-and-legacy-retirement](../../architecture/sync/org-member-split-and-legacy-retirement)
> （设计，§2/§5）；对照既有会签：[org-vv-fix-cosign](org-vv-fix-cosign)、
> [f7-invite-scope-cosign](f7-invite-scope-cosign)、
> [org-invitations-cosign](org-invitations-cosign)
> 结论：**修订后通过**（注记主体准确；dlog 路由一句与实现不符，已修订，见 §3）

## 1. 逐点核对（规格 vs 设计 vs 实现）

| 注记声明 | 核对 | 结论 |
| --- | --- | --- |
| 键形状 `org:member:{orgId}:{rootId}` | `org/types/normalize.rs:17-22` `ORG_MEMBER_PREFIX`/`org_member_key` 逐段一致 | ✅ |
| 集合归属 org:structure@v1 键域扩行（声明不变、无需新代际） | `builtin.rs:97-105` Structure `data_prefixes` 增 `org:member:{orgId}:`；声明记录不含键域清单（设计 §2.3） | ✅ |
| 逐成员一条，merge = lww-record（vv + ts 既有规则） | `data.rs:209-231` 入站分流：Remote 整值覆盖、Local/Equal 不写；`versioned.rs:114/:140/:152-157` 纳管 + is_org_key + org_scope_of → org:structure@v1 | ✅ |
| 并发合入做条目级结构化合并：字段组按条目秩 `(pmeta.ts, canonical 字节)` 选取 | `meta_merge.rs:106-118` `merge_member_record` 秩定义逐字一致（秩由调用方从条目 pmeta 给） | ✅ |
| accessKey 写一次守卫（本地 Some 且与 incoming 不同 → 保留本地 + WARN） | `meta_merge.rs:110-111` 同口径（设计 §2.2 下沉至此） | ✅ |
| nodeInfo 端点集与 extra 并集 | `meta_merge.rs:111`（nodeInfo 按 deviceUid 并集 + extra 并集，与 F1 `merge_member` 同口径） | ✅ |
| 成员移除 = 成员记录墓碑（org 域 dlog 接力传播） | `atomic.rs:123-129` 移除 = 版本化句柄 delete → 中间件自动墓碑 + dlog；`data.rs:212-213` 远端墓碑走通用 LWW + org 域 dlog 接力 | ✅ |
| GC 等待集合按当前成员表动态计算，被踢者出表后不阻塞其墓碑 GC | `dlog.rs:219-264` `org_dlog_gc_threshold` 动态读成员表取 min（F8 等待集合语义），口径自洽 | ✅ |
| 双写期 org:meta members 段保留；写 = whole + 变更成员条目同 batch；读 = 装配视图（条目逐 rootId 覆盖 whole 同名成员、墓碑排除） | `atomic.rs:100-131` 同 batch 双写（未变更条目不重写）；`org/service/mod.rs:154-209` `assemble_members`：条目覆盖 + 墓碑排除（另扫 pmeta 前缀收墓碑 rootId）逐点一致 | ✅ |
| 收旧端 whole 流量在合入点就地投影（远端语义不 bump 本机） | `data.rs:195-205` `project_member_entries_from_whole`（raw 合入、不 bump） | ✅ |
| org:member: 非 pdsync category | pdsync.rs CATEGORIES（`org:meta`/`ct:org`/`org:inv:in:`/`org:inv:out:`）前缀均不匹配 `org:member:` | ✅ |

## 2. 与既有会签记录的一致性

- **org-vv-fix**：成员条目写/删均经版本化中间件（`bump_local`/`tombstone_local`）
  或 raw 远端合入，vv 分量 = per-node 共享序号，写入口结构不变量未破坏；
  迁移产出的「内容相同 vv 不同」等价记录经 Concurrent → LWW 收敛（设计 §2.4），
  与折叠/增量语义兼容。✅
- **f7-invite-scope / org-invitations**：`org:member:` 与 `org:inv:`/`org:invpub:`
  键域字节级互不重叠；邀请投影、F7 例外化表述不受 P1 影响。✅

## 3. 发现并修订的不准确处

- **dlog 路由一句与实现不符**（注记原文）：「`orgd:`/`org:coll:`/`org:member:`
  键两路均只登 org 域（org:member: 是 orgsync 原生新键，非 pdsync category，
  个人域无对应平面）」——实现上 `org:member:` **本地删除**经版本化中间件
  `tombstone_local`（versioned.rs:241 的个人域 dlog 条件仅排除
  `orgd:`/`org:coll:`）**双登** org 域 dlog（org:structure@v1 作用域）与
  个人域 dlog，与存量键/`org:invpub:` 同路由。「只登 org 域」不成立。
  → 已修订双面规则条目：`orgd:`/`org:coll:` 只登 org 域；`org:member:` 与
  `org:invpub:` 本地删除双登（附「非 pdsync category、个人域条目幂等冗余」
  说明）；远端 orgsync 合入的 member/invpub 墓碑走 B4 no-dlog + 本机补登
  org 域 dlog（不进个人域——存量键的 F5 远端双登仅限于
  `legacy_org_key_scope` 覆盖的 org:meta/ct:org，data.rs:270-285）。
- **§20.2「个人域 dlog 例外」枚举**：同步补 `org:member:`。
- **会签标注清除**：表行与注记中的「待协议守护会签」已替换为会签指向。

## 4. 其他章节检查

- §20.2.3 的 F1 whole 合并条目（成员级结构化合并）**保留有效**——双写/混跑期
  whole org:meta（含 members 段）的入站合入仍按 F1 规则；P1 注记的「F1 逻辑
  降级复用」指成员条目函数化，两者不矛盾，无需改动；
- §20.8.1 成员表端点线形（nodeInfo 聚合）适用于成员记录内 nodeInfo 字段，
  不受影响；§20.3/§20.4 信封无 member 相关表述，线形零变化。

## 5. 漂移/欠账登记（备查，不阻塞）

1. **golden vectors 欠账**：设计 §5 要求「org 组随 P1 补 member 记录线形向量」
   ——`spec/vectors/orgsync.json` 尚无 member 记录用例（本轮 code 未触碰，
   测试基线沿用既有 3 信封）。提请执行开发/测试工程师按 batch1 §4 口径补登。
2. **`org:member:` 个人域 dlog 双登是否合意**：实现为中间件通用路由的自然
   结果（与 invpub 同型），冗余但幂等无害；若后续希望 orgsync 原生新键
   严格只登 org 域 dlog，需扩展 `tombstone_local` 的个人域排除条件——属
   实现侧取舍，规格已按现状如实登记。

## 6. 会签结论

**修订后通过**：P1 的键形状、集合归属、合并语义、墓碑语义、GC 口径、
双写/装配/投影表述与设计、实现逐点一致；dlog 路由一句已按实现修订（§3）；
与三轮既往会签无矛盾。
