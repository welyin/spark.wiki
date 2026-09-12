# 阶段四F 存证收尾（锚定/导出/分叉检测）— 评审记录

> 评审日期：2026-09-04 ｜ 评审角色：代码评审
> 被评审改动：存证锚定 + 默克尔锚根 + 分叉检测 + 导出包 + 核验 CLI。
> 设计依据：[evidence-anchoring-export](../architecture/sync/evidence-anchoring-export.md) ｜
> 字节级权威：`sync-evidence §6–§10`（已迁 code 仓库 docs/protocol/foundation/）（publicKey
> 内嵌偏差已会签 org/evidence-anchor-cosign）｜ 规范：
> `coding-standards`（已迁 code 仓库 docs/dev/）

## 1. 评审范围

- 新增：`evidence/anchor.rs`（435 行）、`evidence/export.rs`（523 行）、
  `bin/evidence-verify.rs`（74 行 CLI）、`kernel/evidence_ops.rs`（112 行）、
  `tests/evidence_anchor.rs` + `tests/evidence_anchor_vectors.rs` +
  `spec/vectors/evidence-anchor.json` + 生成器。
- 接线：`builtin.rs`/`versioned.rs` 键域纳管（org:evi:anchor: →
  org:structure@v1）；`doc_ops.rs` 链头挂钩 ×2；`p2p_ops.rs` 启动兜底；
  `orgsync/data.rs` 分叉检测+留档；`commands/evidence.rs` 导出命令。

## 2. 检查项与结果

### 2.1 密码学正确性（§6/§7 逐字节核对）

- **锚记录**：8 字段线形 + canonical 载荷剔除 sig 完备（`anchor_sign_value`
  枚举全部非 sig 字段）；验签含 **publicKey→rootId 重算绑定**
  （`sha256hex(decode(publicKey)) == rootId`——公钥不可替换，规格的
  前置校验落实）；篡改任一字段/换公钥必败（单测 + 向量）。✅
- **默克尔树**：叶/内部节点域分隔串逐字一致；叶按 nodeId 字节序；逐层
  奇数复制；单叶 root=叶；左右推导 idx 奇偶规则生成/验证双侧一致；
  验证侧防截断/加长/错层（proof 长度 == 树深 + 层尺寸守卫）；篡改
  sibling/换叶/错根必败。✅
- **导出包**：`export_sign_value` 精确剔除 `exporter.sig`（唯一剔字段，
  与 §9「包全文剔除 exporter.sig」一致）；五步核验实现正确——① 导出者
  签名（含绑定）② 链连续（条数==head.seq + seq 递增 + prevHash + 逐条
  重算 + 末条==head）③ 锚验签+根重算+逐 proof+「无锚带 proofs」守卫
  ④ scope 覆盖（domain/collection 命中 + org 锚集归属）。✅

### 2.2 publicKey 内嵌偏差

**必要修正且已会签**——rootId=sha256hex(公钥) 不可逆推，无内嵌公钥则
消费点/离线核验无法验签；绑定校验（重算比对）在锚验签与导出包 ① 双侧
均落实；两字段入签名载荷防替换（篡改用例覆盖）。非越权。✅

### 2.3 分叉检测（§8）

- 判定表：锚 vs 锚两行（回退/同 seq 异 hash）在 `detect_anchor_fork`
  （异 org/异 nodeId 不比较）✅；「锚旧于本地链头/锚大于本地链高」两行
  是「锚 vs 本地链」的治理面判定，注释明确划出本函数职责（归采纳侧）。
- **留档在覆盖前完成**：data.rs 分叉检测块在通用 LWW 合入前执行（同
  io_lock 持期无穿插），双份签名锚全文落 `org:evi:fork:` 本地键 + WARN，
  随后仍按 LWW 合入（检测不裁决）——与 §8 处置口径一致；留档本地键
  不进同步流量。✅

### 2.4 五步核验与 CLI

- 评审亲验 CLI 退出码语义（非仅开发自报）：真实包（临时生成，用后已清）
  → exit 0 且报告正确；篡改条目 hash → exit 1 且报告精确点名 ①② 两
  步；文件不存在 → exit 2。✅
- CLI 只做 IO+排版，canonical/哈希/验签全部复用 crate 实现（红线 5）。✅

### 2.5 锚定时机覆盖

- 挂钩点：doc_put/doc_delete 链头变化 + p2p 启动兜底 + 显式
  `evidence_anchor` API（治理事件）——与规格 §6「已会签」触发口径一致；
  幂等（链头未变不写锚）。✅
- 观察项：远端合入（apply.rs evidence 追加）改链头不挂刷新——规格触发
  口径为「doc 写/删」，远端合入缝隙由下次本地写/启动兜底收敛（自愈
  方向正确，锚是周期承诺非实时锁）。

### 2.6 规范与注释

- 新文件头注齐备（职责+规格章节+偏差说明）；CLI 分层诚实标注（成员资格
  不在核验面）；`commands/evidence.rs` 走 inner+薄壳三层结构。✅

## 3. 发现问题与处置

### 必须修

无。

### 建议（不阻塞）

1. 远端合入改链头不挂锚定刷新（规格触发口径外，自愈收敛）——如治理面
   要求锚更贴链头，可在 apply.rs evidence 追加点补挂，列后续。
2. 成员资格核验增强（包内附成员表存证锚快照）——规格已列后续项，不变。
3. 存量挂账依旧（flaky / rustfmt 专项）。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（core 全量）：**1248 passed / 0 failed**
  （与开发自报一致；含锚定 3 单测 + 向量 5 例 + 导出包 3 例）。
- 评审亲验 CLI 三退出码（0/1/2）与篡改报告精确点名（非仅开发自报）。

## 5. 结论

**通过**（零必须修）。密码学面与 §6–§9 逐字节核对一致；publicKey 内嵌
偏差为必要修正且会签在案、绑定校验落实；分叉留档时序正确；CLI 退出码
亲验。治理面采纳侧（锚验签+留档查阅）归后续治理批次。
