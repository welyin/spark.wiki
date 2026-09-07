# F7 邀请记录作用域修复 — 协议守护会签记录

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：[org-orgsync](org-orgsync) §20.2.3 的 F7 改动（org:invites 内建集合
> 退出 orgsync、邀请记录例外化注记、存量键/双面规则收窄）
> 依据文档：[org-invite-scope-fix](../../architecture/sync/org-invite-scope-fix)（F7 设计）
> 结论：**修订后通过**（§20.2.3 改动准确；顺带修订 §20.8 残留矛盾一处，见 §3）

## 1. §20.2.3 改动核对（规格 vs 设计 vs 实现）

| 改动点 | 核对 | 结论 |
| --- | --- | --- |
| 内建集合表删除 `org:invites@v1` 行 | 表现存 `org:structure@v1`/`org:contacts@v1` 两行；实现 `sync/orgsync/builtin.rs:36-106` `BuiltinOrgCollection` 枚举仅余 Structure/Contacts，`all()` 返回 [; 2] | ✅ 删除完整 |
| 表行顺带并入 `org:acl:`/`org:coll:` 键域（F2-P1/R3 既刊） | 与 `builtin.rs:78-97` `data_prefixes` 一致（Structure 含 org:meta/org:acl:/org:coll: 三前缀，Contacts 含 ct:org:） | ✅（F7 时点口径；**C7 注记**：`org:acl:` 键域已随 encrypted 轴退役移出 Structure 前缀集，`builtin.rs:96` 注释同口径） |
| 邀请记录例外化注记（「per-account 一对一关系状态…不进 orgsync 流量…仅经 pdsync `org:inv` category 自设备间同步，键形状不变」） | 措辞与设计 §2.1 逐点对应；`builtin.rs:12-16` 头注同口径；pdsync 侧 `org:inv` category 保留（设计 §2.1「pdsync 侧不动」） | ✅ 措辞准确 |
| 存量键 pdsync category 句（仍列 `org:inv`） | 正确——F7 只退 orgsync 面，pdsync 自设备同步面保留（设计 §2.1）；「内建集合的 vv 折叠…按上表键域作用」因表已无 org:invites 而自然不再覆盖邀请键 | ✅ |
| 双面规则收窄（`org:meta`/`ct:org` 双登；`org:inv:*` 只登个人域 dlog） | 与 `builtin.rs:138-156` `legacy_org_key_scope`（org:inv 分支已移除 → 不再命中 org 域 dlog 路由）+ `versioned.rs` `tombstone_local`（非 orgd:/org:coll: 键恒登个人域 dlog）一致 | ✅ |
| 入站显式记账（P2） | `kernel/inbound_dm/org_invite.rs:123/:223` 两 handler 改显式 `put_personal`（本机 nodeId、per-node 序号）——与上轮 vv 会签（org-vv-fix-cosign）的分配器口径自洽 | ✅ |

## 2. 信封线形与 golden vectors

- F7 改动清单不含 `sync/orgsync/envelope.rs`；orgsync-hello/need/data 线形零变化
  （org:invites 退出是**集合注册/键域归属**变化，hello collections 内容由声明
  扫描驱动，声明移除后自然退出摘要——设计 §3「orgsync_hello 零改动」）；
- `code/spec/vectors/orgsync.json` 三信封不涉及邀请键域，无失效；
  `cargo test --test orgsync_vectors`（code/core）：**3 passed / 0 failed**；
- org-invite / org-invite-reply 信封线形不变（设计 §2.4），p2p-dm.md §19.2
  与 org-join.md 的 `org:inv:*` 键形状表述与 F7 无冲突（键形状不变）。

## 3. 发现并修订的残留矛盾

- **§20.8 灰度关系首条**（org-orgsync.md 原 :361）仍写「org:meta / ct:org /
  **org:inv** 等存量组织数据迁移为内建 `all-members` 集合」——F7 后 org:inv
  不再纳管内建集合，属关联章节残留矛盾。→ 已修订为「org:meta / ct:org …
  （`org:inv` 邀请记录例外，F7 退出 orgsync 回归 personal 域，§20.2.3）」。
  规格其余章节无 org:invites 残留（全 protocol 目录检索确认）。

## 4. 漂移登记（非本会签范围，备查）

1. **`builtin.rs:108` 文档注释残留**：`builtin_collection_by_name` 的 doc 注释
   仍枚举 `org:structure`/`org:contacts`/`org:invites` 三名——F7 后按名解析
   只会命中前两者。纯注释瑕疵、无行为影响，提请执行开发顺手清理
   （本会签不动 code/）。
2. **org-data-sync §2「已有组织元数据全部是 all-members 集合」口径修订 +
   §8 挂账条标注**：设计 §2.4 已点名由架构侧同步；本会签对应协议面已落笔，
   提请系统架构师回写。

## 5. 会签结论

**修订后通过**：§20.2.3 的 F7 改动（删行 + 注记 + 双面规则收窄）与设计文档、
实现严格一致；顺带完成 §20.8 残留矛盾回写一处（§3）；信封线形零变化、
golden vectors 无失效（测试实证）。
