# 阶段四F 存证锚定/导出实施 — 协议守护会签记录（验签材料内嵌偏差）

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：`sync-evidence`（已迁 code 仓库 docs/protocol/foundation/） §6–§10（本会前轮次所落规格）
> 的两处实施偏差：① 锚记录/exporter 内嵌验签材料（rootId+publicKey /
> publicKey）入签名载荷；② §6「其余五字段」文字瑕疵（实列六个）
> 依据文档：[evidence-anchoring-export](../../architecture/sync/evidence-anchoring-export)
> 结论：**修订后通过**（偏差合理且必要，规格已按实现回写；向量实跑全绿）

## 1. 偏差核实（实现 vs 规格）

### ① 验签材料内嵌——必要偏差，采纳

- **问题成立**：§6/§9 原线形的验签键是 root 身份公钥，而
  `rootId = sha256hex(publicKey)` 不可逆推——不内嵌公钥，任何消费点
  （含导出包独立核验方）都无法验签。「同步面不验签、消费点验签」的既定
  分工在无线公钥下不成立；
- **实现形态**（`evidence/anchor.rs:48-118`、`export.rs:53-101`）：
  锚记录增 `rootId`/`publicKey`（camelCase，b64 32B），exporter 段增
  `publicKey`；均**入签名载荷**（防公钥替换），验签前置
  `sha256hex(b64decode(publicKey)) == rootId` 绑定校验——与
  `org/claim.rs` nodeInfoClaim 自包含模式同族先例；
- **向量证实**：`spec/vectors/evidence-anchor.json` 锚记录组含
  rootId/publicKey 且 canonical 载荷串含两字段（嵌套字符串化形态逐字节
  钉住）——向量即以此线形为验收权威。

### ② 「其余五字段」文字瑕疵——修正

§6 原写「其余五字段（anchorV/orgId/nodeId/headSeq/headHash/ts）」实列
六个；内嵌两字段后更须改。已统一为「**剔除 `sig` 的全部字段**」（实现
`anchor_sign_value` 同口径，normalize_object 内部排序故键序无关）。

### ③ 触发时机注记——按实施口径回写

§6 触发条原写「治理事件驱动 + 周期兜底（每日）」；实施为**链头变化挂钩**
（doc_put/doc_delete 后幂等刷新，kernel/doc_ops.rs:161/:191）+ **p2p 启动
兜底**（p2p_ops.rs:213-215）+ **治理事件显式 API**（kernel/evidence_ops.rs）
——三条路径幂等（链头未变不写），覆盖/取代每日周期兜底。规格已回写。

## 2. 规格修订点（均已落笔）

`wiki/protocol/sync-evidence.md`：

1. §6 JSON 示例与字段表补 `rootId`/`publicKey` 两行（含绑定校验口径）；
2. §6 签名载荷表述修正为「剔除 sig 的全部字段」（消文字瑕疵）；
3. §6 触发条按实施口径回写（链头挂钩 + 启动兜底 + 显式 API，幂等覆盖
   每日兜底）；
4. §9 示例 exporter 段补 `publicKey`；`exporter.publicKey` 表行转正式
   （去「待会签」）；`anchorRoot` 补可空口径（无锚 → `null`、proofs 空
   对象——export.rs:91 `Option<String>` 实证）；
5. §6 实施注记块转为「已会签」并指向本记录；§6/§9 两处待会签标注清除。

## 3. 验证

- `cargo test --test evidence_anchor_vectors`（code/core）：**5 passed /
  0 failed**——锚记录逐字节 + 篡改必败、默克尔根三形态、inclusion proof
  逐字节 + 篡改失败、导出包逐字节 + 逐项篡改/断链失败，全部覆盖 §10
  清单四组；
- 向量线形与修订后规格逐字段一致（rootId/publicKey 在锚与载荷中、
  exporter.publicKey、anchorRoot 可空）。

## 4. 连带检查

- org-orgsync.md §20.2.3 锚记录条目与表行无需改动（键域/路由口径不受
  字段增列影响；表行已由实施方更新为「已实施」）；
- §7 默克尔树叶定义「锚记录全文含 sig」自动覆盖新增字段（canonical 全文），
  无需修订；§8 分叉检测语义不受字段增列影响；
- §10 向量清单表述与所落向量组一致（root 密钥固定即决定 rootId/publicKey）。

## 5. 会签结论

**修订后通过**：验签材料内嵌为必要且正确实施（无它则验签分工不成立），
nodeInfoClaim 先例对口；文字瑕疵与触发时机已按实施回写；规格-实现-向量
三者一致（测试实证）。
