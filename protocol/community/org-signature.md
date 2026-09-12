# org-signature（组织签名包）

> 状态：**协议先行（C0），尚无线上实现**。依据：[总体方案](../../architecture/community-affairs) §4.4；产品语义：[共同体模型](../../product/community-model) 第四节。
> 通用编码约定见 [community 总约](README)。策略文档与 policyHash 链见 [org-genesis](org-genesis) §5。
>
> ⚠️ 决策变更（2026-09-10）：组织与共同体已合并为统一概念（成员分个人/组织两类，加入类型由创世策略声明；副本按全副本设备计数）。本篇涉及"叶组织/共同体域"二分的规则以 [docs/product/community/model.md](../../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53。（组织签名机制本身为决策列明的不变项，本篇主体仍有效。）

## 1. 定位

组织作为成员行动（加入、退出、表态、签发声明）时，签名方不是某个管理员个人密钥，也不是「组织单一私钥」（保管无解，且违反单点禁令），而是**满足该组织当前策略的签名集合**：

- 默认「任一现任管理员签名」——验证时回查历史名册，确认签名者**当时**确为管理员；
- 可配置 m/n 管理员多签；
- 远期门限签名（m/n 分片合成单一公钥）v1 不做——`sigSetV` 版本字段即为预留（产品已定）。

## 2. 签名包线形（OrgSigSet）

```json
{
  "sigSetV": 1,
  "orgId": "org_<…>",
  "subject": "<64hex>",
  "policyHash": "<64hex>",
  "roster": {
    "memberSetHash": "<64hex>",
    "anchor": { "orgId": "org_<…>", "anchorRoot": "<64hex>", "ts": 1720000000000 },
    "snapshot": [ { "identity": "<64hex>", "role": "admin" } ]
  },
  "signedAt": 1720000000000,
  "signatures": [
    { "signer": "<64hex>", "publicKey": "<b64 32B>", "sig": "<b64 64B>" }
  ]
}
```

| 字段 | 约束 |
| --- | --- |
| `sigSetV` | 恒 1（门限签名升级走版本 bump） |
| `orgId` | 签名主体组织；双形态（[org-genesis](org-genesis) §2） |
| `subject` | 被签对象哈希 = `sha256hex(normalizeObject(被签对象))`——操作条目、声明记录等以哈希入包，包本身不内嵌被签对象全文（防二义） |
| `policyHash` | 签名时刻生效的策略文档哈希（org-genesis §5）；验证方据此定位策略 |
| `roster.memberSetHash` | 名册状态承诺（§3） |
| `roster.anchor` | 名册快照的存证锚引用（sync-evidence §6–§7 锚根）；承诺快照不可编造 |
| `roster.snapshot` | **可省**：随包携带的名册快照全文；缺省时由验证方本地副本提供——两种路径都必须复算 memberSetHash 匹配 |
| `signedAt` | 签名方声明时刻（毫秒）；新鲜度 ±10 min 门槛同总约 |
| `signatures[]` | 分量签名集合；`signer` 必须满足 `signer == sha256hex(base64decode(publicKey))`；去重（同 signer 重复 = 只计一次） |

### 2.1 分量签名载荷（所有签名者签同一份）

```
componentPayload = canonical({
  "sigSetV": 1, "orgId": …, "subject": …, "policyHash": …,
  "memberSetHash": …, "anchorRoot": …, "anchorTs": …, "signedAt": …
})
sig_i = Ed25519_sign(signer_i 私钥, utf8(componentPayload))
```

- 字段集固定 8 键（上表），canonical 规则同总约——分量签名**绑定名册承诺与策略版本**，防「拿旧名册冒充当下资格」与跨包搬签；
- 签名者密钥 = 其在该组织内的**域身份私钥**（个人：`org-access:{orgId}` 既有域，org-orgsync §20.6 同域口径；组织嵌套场景不在本层——共同体域中签名者仍是各成员组织内的管理员个人）。

## 3. 名册状态承诺

```
memberSetHash = sha256hex(normalizeObject(按 identity 字典序排序的成员条目数组))
成员条目 = { "identity": "<64hex>", "role": "admin" | "member" }
```

- 条目只含身份与角色两键（端点/时间戳不入承诺——承诺「谁在册、什么角色」，不承诺易变元数据）；
- 名册来源 = 目标组织在 `anchor.ts` 时刻的 `org:meta`/`org:member:` 装配视图（org-orgsync §20.2.3 口径）；
- anchorRoot 校验：验证方持该组织全部已知锚记录按 sync-evidence §7 重算默克尔根比对；锚缺失/过期 → 按 §5 降级规则处置。

## 4. 策略求值（内核纯逻辑）

按 `policyHash` 定位的策略文档（org-genesis §5）求值：

| signingPolicy | 通过条件 |
| --- | --- |
| `{ "kind": "any-admin" }` | ≥1 个分量：signer ∈ 快照名册且 role == admin，分量验签通过 |
| `{ "kind": "m-of-n", m, n }` | ≥m 个**不同** signer 满足上行条件；n 为策略声明值，实现校验 m ≤ n ≤ 快照内 admin 数（不满足即该策略在当下名册不可执行 → 走失联恢复：经 delayed-veto 修改策略，硬编码解锁路径 `affair`（已迁 code 仓库 docs/protocol/community/） §5.3） |

## 5. 验证链（五步，按序全过才接受）

1. **结构**：字段类型/形状；`signer == sha256hex(publicKey)` 逐分量绑定校验；signatures 去重；
2. **策略定位**：按 `policyHash` 取策略文档（创世哈希型组织可自认证验证至创世记录——orgId 哈希段 == policyHash₀；legacy 组织按 §5.1 降级）；沿 prevPolicyHash 链可溯；
3. **分量验签**：§2.1 重建载荷 + sig + publicKey，detached verify 逐分量；
4. **名册回查**：快照全文复算 `memberSetHash` 匹配承诺 → anchorRoot 复算匹配 → 逐签名者确认其**在该快照中**的角色（历史名册快照比对，「当时确为管理员」）；
5. **策略求值**：§4。

> 线上实现（C3 已落地）：`core/src/org/sigset.rs`——`OrgSigSetVerifyContext`（策略链 + 锚/名册来源注入，纯逻辑）实现 `credential::OrgSigSetVerifier`（C2 注入接口）；`verify_detailed` 返回含 `degraded` 标注的裁决，trait 口径下 legacy 降级证明同样通过（信任裁决归消费方）。

### 5.1 legacy 组织降级（如实标注）

legacy（`org_<16hex>`）组织的 orgId 无自认证性（org-genesis §2.2）：第 2 步无法闭环至创世哈希，名册承诺的可信锚退化为**传输层可信锚**（sync-evidence §6 锚记录 + orgsync 复制组白名单）。验证方必须在结果中标注 `degraded: "legacy-orgId"`，消费方（治理钩子/事务门槛）自行决定是否接受降级证明——协议不替消费方做信任裁决（同步面不验签先例的同族分工）。

### 5.2 嵌套组织（成员是组织）的签名

共同体域成员的「组织签名」仍是本规格同一形态——签名者是该成员组织的管理员个人（其在该成员组织内的域身份），roster/policyHash 指向**成员组织**的名册与策略。验证不沿嵌套链下挖：验证上层声明只需直接相邻层策略（orgId 自认证使套娃验证成本与深度无关，产品第四节）。

## 6. 验收向量（登记：`code/spec/vectors/community.json`）

| case 组 | 内容 | 状态 |
| --- | --- | --- |
| `orgSigSet.anyAdmin` | 固定名册/策略/subject → 分量载荷逐字节 + sig 固定值；单管理员签名包验证通过 | 已产出（生成器自产） |
| `orgSigSet.mOfN` | 2/3 多签：两有效分量通过；单分量不足阈值必败；非 admin signer 必败；重复 signer 只计一次 | 已产出 |
| `orgSigSet.tamper` | 篡改 subject/policyHash/memberSetHash/signedAt 各必败（分量载荷绑定） | 已产出 |
| `rosterCommit` | 固定名册 → memberSetHash 固定值（排序口径） | 经 orgSigSet 组间接覆盖（分量载荷逐字节 + tamper 用例钉住 memberSetHash 排序口径；未单独产出） |
| `legacyDegraded` | legacy orgId 验证结果标注 `degraded` 的判定用例 | 已产出（生成器自产，含创世哈希型对照组） |
