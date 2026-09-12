# 协议工作区（过程稿与历史档案）

> **定位变更（2026-09）**：已定稿的线形规格（26 篇）已迁入 code 仓库 `docs/protocol/`（索引见该仓 `docs/protocol/README.md`），协议的**字节级权威**以 code 仓库 `docs/protocol/` 为准。
> 本区保留：协议过程稿、known-issues、cosign 联签记录、待改写/待落地的篇目与历史协议档案。
> 修改协议的流程不变：「先改规格与 golden vectors，再改实现」——只是规格本体改在 code 仓库 `docs/protocol/` 进行。

## 已迁 code 仓库 docs/protocol/ 的篇目（26 篇，按 product 分层组织）

- `foundation/`：`identity`、`sync-evidence`、`data-mgmt`
- `foundation/p2p/`：`p2p-envelope`、`p2p-netstack`、`p2p-node-announce`、`p2p-peer-exchange`、`p2p-org-recovery`、`p2p-neighbors`、`p2p-dht`、`p2p-dm`、`p2p-app-messages`、`p2p-org-mail`、`personal-data-sync`
- `community/`：`credential`、`read-gate`、`policy`
- `community/org/`：`org-invite`、`org-address`、`org-node-card`、`org-recovery`
- `affairs/`：`affair`、`affair-sync`、`affair-metadata`
- `plugins/`：`plugin-dist`、`plugin-announce`

## 本区留存篇目

- [协议规格总览](overview) —— 原五份规格总览与权威次序说明（留档，不再维护）
- **cosign 联签记录 8 篇**：org/ 的 [evidence-anchor-cosign](evidence-anchor-cosign)、[f7-invite-scope-cosign](f7-invite-scope-cosign)、[org-invitations-cosign](org-invitations-cosign)、[org-member-split-cosign](org-member-split-cosign)、[org-vv-fix-cosign](org-vv-fix-cosign)、[p2-org-join-claim-cosign](p2-org-join-claim-cosign)、[p3-legacy-outbound-retirement-cosign](p3-legacy-outbound-retirement-cosign)，p2p/ 的 [dcutr-cosign](dcutr-cosign)
- **known-issues 2 篇**：[p2p-known-issues](p2p-known-issues)、[org-known-issues](org-known-issues)
- **历史档案 4 篇**：[org-claim](org-claim)（nodeInfoClaim 应用面已退役）、[org-pull](org-pull)、[org-sync](org-sync)（legacy org 同步编排）、[p2p-org-sync](p2p-org-sync)（org-share 平面已随 C8/P4 退役）
- **待 A53 改写 5 篇**：[org-genesis](org-genesis)、[org-signature](org-signature)（另待 C3）、[org-join](org-join)、[org-orgsync](org-orgsync)、[org-record](org-record)
- [plugin-decoupling-audit](plugin-decoupling-audit) —— 插件解耦审计

子目录索引（含 community 通用编码约定等总约内容）：[community](community) / [org](org) / [p2p](p2p) / [plugin-dist](plugin-dist)。

## 使用说明

- 核对结论（一致/不一致 + 漂移点）按主题或提交建档；
- 发现的「实现了但规格/向量没跟上」登记在此，直到回写完成；
- 提示词见 `.codebuddy/agents/协议守护.md`。
