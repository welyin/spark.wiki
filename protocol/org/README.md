# org 协议规格

> 组织模块的字节级权威规格。从 org.md 拆分而来（原 649 行 / 20 个 H2）。

| 文档 | 内容 |
| --- | --- |
| `org-invite`（已迁 code 仓库 docs/protocol/community/org/） | 邀请码编码与校验 |
| [org-record](org-record) | 组织记录、成员与角色 |
| [org-sync](org-sync) | 同步快照、合并规则、K 副本统计 |
| [org-claim](org-claim) | nodeInfoClaim |
| [org-join](org-join) | 加入流程 |
| [org-pull](org-pull) | 拉取/对账 |
| `org-recovery`（已迁 code 仓库 docs/protocol/community/org/） | 恢复流程 |
| `org-address`（已迁 code 仓库 docs/protocol/community/org/） | 密钥、网关、自认证地址 |
| `org-node-card`（已迁 code 仓库 docs/protocol/community/org/） | 节点名片 |
| [org-orgsync](org-orgsync) | 新 orgsync 协议 |
| [org-vv-fix-cosign](org-vv-fix-cosign) | org 域 vv 折叠失明修复的协议守护会签记录（§20.3 注记 + orgsync golden vectors 核对） |
| [f7-invite-scope-cosign](f7-invite-scope-cosign) | F7 邀请记录作用域修复的协议守护会签记录（§20.2.3 org:invites 退出 orgsync） |
| [org-invitations-cosign](org-invitations-cosign) | org:invitations@v1 管理面邀请投影的协议守护会签记录（§20.2.3 新增内建集合） |
| [org-member-split-cosign](org-member-split-cosign) | 阶段四A·P1 per-member 成员记录分拆的协议守护会签记录（§20.2.3 org:member: 键域） |
| [p2-org-join-claim-cosign](p2-org-join-claim-cosign) | 阶段四A·P2 的协议守护会签记录（join 改 orgsync 收敛等待、org-member-removed kind、claim 应用面退役） |
| [p3-legacy-outbound-retirement-cosign](p3-legacy-outbound-retirement-cosign) | 阶段四A·P3 的协议守护会签记录（legacy 出站停发 + dm 限流豁免扩列核对） |
| [evidence-anchor-cosign](evidence-anchor-cosign) | 阶段四F 存证锚定/导出实施的协议守护会签记录（验签材料内嵌偏差，sync-evidence §6–§10） |
| [org-known-issues](org-known-issues) | 常量速查与已知不一致 |
