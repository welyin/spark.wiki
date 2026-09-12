# 共同体模型 C2/C5/C9 —— 凭证与策略引擎 评审记录

> 评审日期：2026-09-05 ｜ 评审角色：代码评审
> 被评审改动：community-affairs 变更集的「凭证与策略引擎」区域——
> C2 凭证纯逻辑（`core/src/credential/`）、C5 策略引擎 B1（`core/src/policy/`）、
> C9 内核门面（`kernel/credential_ops.rs` / `kernel/policy_ops.rs`）及对应
> golden vectors 消费测试。
> 对照规格：`credential`（已迁 code 仓库 docs/protocol/community/）、
> `read-gate`（已迁 code 仓库 docs/protocol/community/）、
> [org-signature](../protocol/community/org-signature)、
> [org-genesis](../protocol/community/org-genesis)（§2 orgId 双形态为主，§6
> 决议效力声明归 C6/affair，本区域无对应物）、
> `policy`（已迁 code 仓库 docs/protocol/community/）；规范：`coding-standards`（已迁 code 仓库 docs/dev/）

## 1. 评审范围

- `code/core/src/credential/`：types.rs（§2–§5 线形）、credential.rs
  （credId/结构/验签/静态链/签发入口）、revocation.rs（§3 签名链 + 头承诺 +
  「未注销」证明）、trust.rs（§4 合入 LWW + 既往不咎时间线）、link.rs
  （§5 同人关联声明）、read_gate.rs（read-gate §3–§4 readAuth 段验证）、
  error.rs（稳定 kind()）。
- `code/core/src/policy/`：doc.rs（B1 文档线形 + policyDocHash）、eval.rs
  （§4 求值 + visible_fields）、analyze.rs（§5 静态分析）、error.rs。
- `code/core/src/kernel/credential_ops.rs`（listHeld / presentHolderProof /
  queryVerifiers）、`kernel/policy_ops.rs`（policy.read / submitDraft）。
- 测试与向量：`tests/community_credential_vectors.rs`（541 行）、
  `tests/community_policy_vectors.rs`（121 行）、模块内单测；
  `code/spec/vectors/community.json` 的 credential.* / trustDecl /
  samePersonLink / readGate.*（含 policyRef）组。
- 不在范围：OrgSigSet 五步验证链线上实现（C3 `core/src/org/sigset.rs`，
  经 `OrgSigSetVerifier` 注入，本区域只见接口与线形）；readPolicy 声明扩展
  与 orgq 集成（read-gate 头注明示未落地）。

## 2. 规格一致性（逐条对照）

**credential.md**
- §2 线形：`credV`/`credType` 正则/issuer/holder（kind person|org）/
  `subjectDomain` 双形态/`linkRef` 缺省 null/`issuedAt`/`sig`——types.rs:44-67
  逐字段吻合；`credId = sha256hex(canonical 剔除 sig)`（credential.rs:102-104）。
- §3.1 链规则：seq 从 1 递增、prevHash 链接、逐条重算 entryHash + 验签、
  空链合法——revocation.rs:34-69 全中；断链各环（revV/issuer 作用域/seq/
  prevHash/credId 形状/签名）各有独立错误码。
- §3.2 头承诺：验签 + `headSeq == 条数` + `headHash == 末条 entryHash`；
  **空链头形态规格未定义 → fail-closed 拒绝**（revocation.rs:90），与
  「任一失败即无效」一致。asOf 新鲜度默认 ±10 min、持旧头由消费方取舍的
  取舍点在注释中写明（revocation.rs:82-84）。
- §4 trustDecl：线形/`org:verifiers:{orgId}` 键（trust.rs:18-23）/合入校验
  结构 → sigSet 绑定 → 注入五步验证 → LWW（seq 大者胜、同 seq 比 updatedAt，
  `>=` 平局保留本地，与 contact/service/sync.rs:165 同口径）/「清空信任集」
  合法（空 verifiers 数组不拒）。既往不咎：`trust_decl_at` 取
  `effectiveFrom <= issuedAt` 中最大者（trust.rs:107-113），无任何已生效
  版本 = 不信任（trust.rs:144）。
- §5 同人关联声明：linkId 公式、members ≥ 2、成员槽位形状、issuer 绑定、
  双向索引核对（credId 复算/holderIdentity/issuer 一致/linkRef 回指，
  link.rs:68-85）。§5「每个 credId 须已签发未注销」的回查被正确排除在
  纯函数外、由调用方逐成员走完整验证链（link.rs:26-31 注释明确）。✅
- §6 验证链：五步顺序（结构 → credId 复算 → 验签 → 信任按 issuedAt 时刻
  → 注销检查）在 `verify_credential_chain`（credential.rs:197-220）逐步
  对应；第 6 步 holderProof 由 read-gate 闭合，分工注释清晰
  （credential.rs:189-192）。fail-closed：无注销数据即
  `RevocationUnavailable`（credential.rs:217）。✅

**read-gate.md**
- §3 holderProof 载荷五键（credId/requestId/orgId/collection/presentedAt）
  逐字节被 `readGate.envelope` 向量钉住（read_gate.rs:22-36）。
- §4 四步顺序：结构+新鲜度 → 逐凭证验证链 → credType/域匹配 → holderProof
  逐凭证验签（read_gate.rs:92-131），与规格逐条对应；proof 绑定值取
  `cred.subject_domain`（与 verifierDomain 口径一致）。孤儿 proof / 重复
  proof 拒绝（read_gate.rs:132-135、161-167）。policyRef 归 C5 不消费，
  缺省全集合放行——read_gate.rs:8-9 注释与规格 §4 第 5 步一致。✅

**org-signature.md**：本区域只消费线形与注入接口。分量载荷 8 键、
memberSetHash 排序口径、signer 绑定 + 去重由消费测试的
VectorSigSetVerifier 复算验证（tests/community_credential_vectors.rs:49-124，
锚根替身放行已注明理由）；trustDecl 侧防跨包搬签的 subject 绑定校验在
trust.rs:85-89。trait 注释把 legacy 降级裁决权留给实现方，与 §5.1 分工
一致。✅（五步链本身归 C3，不在本次范围。）

**org-genesis.md**：§2 orgId 双形态（16/64 hex 小写）在
credential.rs:65-73 与 policy/doc.rs:123-131 两处实现一致。§5/§6 属
C3/C6 区域，本区域代码无越界引用。✅

**policy.md**
- §2 线形与 policyDocHash 公式（doc.rs:141-153，sigSet 剔除经注入键测试
  验证 doc.rs:226-240）；`sigSet` 可省缺省键省略；求值入口不验签、
  policyRef 复算即完整性校验（eval.rs:99-103）——与 §2 sigSet 行、
  §4 第 1 条（哈希校验先于引擎分派）逐字吻合。
- §3 受众模型：org-members 基线 / representatives = 成员或代表 / public
  恒真（eval.rs:122-130）；请求者上下文字段与 §3 一致。
- §4 求值：名册行三档、字段掩码不回看档位、向上开放矩阵命中 +
  凭证域匹配、未声明字段 fail-closed——eval.rs:133-186 逐条对应，
  拒绝原因名（row-hidden/field-hidden/not-covered）与规格一致。
- §5 静态分析：9 个 code（invalid-structure/unsupported-engine/
  duplicate-field-rule/duplicate-upward-entry/field-rule-redundant/
  field-rule-shadowed/roster-tier-raised/field-audience-widened/
  field-exposed/new-upward-entry）与规格表逐字一致（analyze.rs:51-140），
  收窄静默有测试。✅

## 3. 正确性 / 分层纪律 / 安全

- **时间语义**：credential 模块刻意拆分「呈现验证不查 issuedAt（旧凭证长期
  有效，credential.rs:150-157）」与「签发入口新鲜度
  （validate_credential_issuance）」——与 §2「凭证不设有效期」一致。
  新鲜度用 `abs` 含未来（credential.rs:91-94）。policy 模块全程无时钟
  （§1「不读本地时钟」落实）。kernel 门面取 `system_now_ms` 属编排层
  惯例。⚠ link 的对应问题见发现 1。
- **分层**：credential/policy 两模块零存储/零网络/零运行时引用，时间全
  参数注入，符合 §3.1 纯逻辑层硬线；kernel 门面只做存储读写 + 签名
  编排。`pub use` 门面集中（两模块 mod.rs），键全走键构造函数。✅
- **安全**：全部验签走 `verify_ed25519_signature`；公钥自包含绑定
  （identity == sha256hex(pk)，32 字节强校验，credential.rs:46-54）；
  重放面由 holderProof 五键绑定 + presentedAt ±10 min 双保险闭合；
  搬签面由 sigSet.subject 绑定 + 分量 8 键载荷闭合（均有向量钉住）；
  注入面：键构造函数全在，格式化串不入键（credential.rs:27-29、
  trust.rs:21-23、policy_ops.rs:21-23）。发现 3 为一处不对称。
- **编码/结构**：单文件均 ≤450 行（最长 eval.rs 386 含测试）；错误用
  thiserror + 稳定 kind()，与向量 expect 对齐；未发现乱码注释、空 catch、
  半成品声明；`sig`/`sigSet` 恒为末字段的约定在 types.rs:4-6 头注写明并
  被 serde 线形满足。✅

## 4. 发现问题与处置

### 阻塞

无。

### 建议（🟠 应当修）

1. **同人关联声明的验证期新鲜度判定与「不设有效期」语义冲突**——
   `link.rs:55`：`verify_same_person_link` 在验证路径上对 `issued_at` 做
   ±10 min 新鲜度检查。凭证侧已刻意拆分（静态验证不查 issuedAt，
   credential.rs:150-157；新鲜度只归签发入口 `validate_credential_issuance`），
   且产品语义（credential §2「凭证不设有效期」、§5 关联声明的失效路径 =
   成员凭证注销）不要求 link 常新。按现实现，签发超过 10 分钟的合法
   关联声明在计票消费点将被拒绝——功能在真实时间流下不可用。
   **建议**：按 credential 先例拆为 `verify_same_person_link`（结构+签名）
   与 `validate_link_issuance`（新鲜度），或回写规格 §5 明确「link 须在
   ±10 min 内重新签发」的语义。向量 `samePersonLink` 组（issuedAt = NOW）
   两种改法下都仍通过。
2. **C9 内核门面五个方法零测试覆盖**——`credential_list_held` /
   `credential_present_holder_proof` / `credential_query_verifiers` /
   `policy_read` / `policy_submit_draft`（credential_ops.rs、
   policy_ops.rs）在 `core/tests` 无任何调用方（全仓 grep 证实）。规范 §五
   「新功能必配测试」。关键未钉路径：present_holder_proof 的 holder 公钥
   ≠ 域身份派生公钥拒绝分支（credential_ops.rs:64-72，防为别人的凭证
   出具持有证明，是本门面最重要的安全分支）、query_verifiers 遇损坏
   声明 fail-closed（:96-99）、submit_draft 的 prev 草稿比较链与 Error
   findings 仍保存语义。**建议**：按 kernel 集成测试惯例（tempdir 真内核）
   补一组门面测试。
3. **`credential_query_verifiers` 缺 orgId 形状校验**——
   `credential_ops.rs:91-93` 直接用调用方入参拼 `org:verifiers:` 键读存储，
   而同区域 `policy_read` 先过 `is_valid_org_id`（policy_ops.rs:35-37）。
   虽无直接越权面（读到的是全员工信声明、结构校验 fail-closed），但任意
   字符串可触达任意 `org:verifiers:` 前缀键并回显，与同门面其他入口的
   校验口径不对称。**建议**：入口处复用 `affair::is_valid_org_id` 口径
   （policy_ops.rs:27-29 已示范）。

### 提示（🟡 nit）

4. **注销链 issuer 未与凭证 issuer identity 显式相等核对**——
   `verify_revocation_chain`（revocation.rs:34-69）只保证链内自洽 + 签名
   为 `issuer_pubkey` 有效；`verify_credential_chain`（credential.rs:217-218）
   未断言 `entries[0].issuer == cred.issuer.identity`。当前无实际攻击面
   （冒名链过不了 issuer 公钥验签），属纵深加固：建议在
   `verify_not_revoked` 增加一行作用域相等断言，把「链属于该 issuer」
   从隐式（验签公钥）变成显式（identity 相等）。
5. **线形类型 serde 未拒绝未知键**——`PolicyDoc`（policy/doc.rs:100-120）
   等 community 线形类型走 serde 默认「忽略未知键」。`policy_submit_draft`
   （policy_ops.rs:53-54）提交路径上，误拼键（如 `sigset`）会被静默丢弃
   后照常受理，无声丢签名。**建议**：至少提交入口做 round-trip 比对
   （反序列化前后 canonical 相等），或评估 `deny_unknown_fields`——注意
   与「旧端忽略未知键」兼容口径的取舍需规格背书。
6. **`is_valid_org_id` 三处重复实现**——credential/credential.rs:65、
   policy/doc.rs:123 各持一份，kernel/policy_ops.rs:27 已示范委托
   `affair::is_valid_org_id`。建议 credential 模块导出 pub(crate) 统一
   实现，三处共用，防双形态口径漂移。
7. **重复呈现同一凭证的错误名误导**——`verify_read_auth` 对重复凭证
   会走到孤儿 proof 长度校验（read_gate.rs:132-135），报
   `holder-proof-missing`，与真实原因（重复呈现）不符。fail-closed 行为
   正确，仅诊断性 nit；可在发现重复 credId 时给专用错误码。

## 5. 遗漏覆盖清单

| 缺口 | 位置 | 建议归属 |
|---|---|---|
| `readGate.declExt` 向量组无消费测试 | community.json 有组；全仓仅 `gen-community-vectors.mjs` 引用，无 Rust 消费方 | readPolicy 声明扩展落地（read-gate 头注明示未落地）时补消费测试，或在 read-gate §6 登记注明「待消费」 |
| C9 门面五方法零测试 | credential_ops.rs / policy_ops.rs | 见发现 2 |
| samePersonLink 新鲜度语义无向量钉住 | samePersonLink 组只在 issuedAt = NOW 下验证 | 发现 1 裁决后补「旧 link 验证」用例 |
| LWW 平局（同 seq 同 updatedAt）无测试 | trust_decl_lww_keep_current 只测 ±1 | nit：补相等用例钉 `>=` 口径 |
| OrgSigSetVerifier 注入接口的线上实现 | 归 C3（core/src/org/sigset.rs） | 不在本区域；merge_trust_decl 的 fail-closed 消费依赖其拒绝口径，C3 评审时对照 |

## 6. 验证

- `cargo test --test community_credential_vectors --test community_policy_vectors`
  （code/core）：**15 + 3 passed / 0 failed**。
- `cargo test --lib credential::`（6 passed）、`--lib policy::`（15 passed），
  全绿。
- 消费测试为行为钉桩（逐字节载荷/哈希/固定签名 + 逐环失败 expect），
  非实现细节断言；静态分析 code 与求值结论名有向量级防漂移断言
  （tests/community_policy_vectors.rs:77-87、
  community_credential_vectors.rs:533-541）。

## 7. 结论

**有条件通过**。C2/C5 纯逻辑与规格逐条对齐（线形/哈希/签名/验证链/
求值/静态分析全有向量钉住），分层纪律与安全面（验签、重放、搬签、
fail-closed）干净，目标测试全绿。两个条件建议在下批消费方接入前处理：
① 同人关联声明的验证期新鲜度语义（发现 1，影响功能在真实时间流的
可用性，改法便宜）；② C9 门面测试补全（发现 2，防 holder 公钥绑定等
关键拒绝分支回归）。③–⑦ 为提示级，不阻塞。`readGate.declExt` 消费缺位
登记在遗漏覆盖清单，随 readPolicy 声明扩展落地一并收口。
