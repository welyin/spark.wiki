# policy（策略引擎 B1：最小声明式规则集）

> 状态：**C5 纯逻辑已落地**（`core/src/policy/`：策略文档 schema、求值入口、静态分析）。依据：[总体方案](../../architecture/community-affairs) §6 方案 B（决策点 2 = **B1** 自研最小集起步）；产品语义：[共同体模型](../../product/community-model) §九（名册三档、字段级控制、向上开放矩阵）；消费方：[read-gate](read-gate) §4 第 5 步（`policyRef` 求值）。
> 通用编码约定见 [community 总约](README)。

## 1. 定位与升级路径

内核内置**最小声明式规则集**：域边界默认 + 名册可见性三档 + 逐字段掩码 + 向上开放矩阵，一台求值器共用（产品 §九「共用同一台策略引擎」）。策略插件只产出声明式文档，不得在读取执行点运行插件自有代码。

- **schema 预留 `engine` 字段**：当前唯一合法值 `"b1"`；出现真实超表达力需求时以 B2（Cedar）升级——策略文档形态不变、求值器按 `engine` 分派，非 `"b1"` 引擎的文档在 B1 求值器上 **fail-closed 拒绝**（`unsupported-engine`）；
- 纯逻辑：不碰网络与存储，不读本地时钟；求值输入（策略文档、凭证呈现摘要、请求上下文）全部参数注入；
- **与 [org-genesis](org-genesis) §5 组织签名策略文档的区别**：那是 `signingPolicy` 修订链（`policyHash`，组织签名验证用，归 C3）；本文是**读授权/可见性策略文档**（经 `readPolicy.policyRef` 引用，归 read-gate）。两套文档、两个哈希槽位，互不替代。

## 2. 策略文档线形

```json
{
  "policyV": 1,
  "engine": "b1",
  "orgId": "org_<…>",
  "roster": {
    "tier": "org-only" | "representatives" | "public",
    "fields": [ { "field": "phone", "audience": "org-members" } ]
  },
  "upward": [ { "collection": "finance:monthly@v1", "to": "org_<上级域>" } ],
  "updatedAt": 1720000000000,
  "sigSet": null
}
```

| 字段 | 约束 |
| --- | --- |
| `policyV` | 恒 1 |
| `engine` | 恒 `"b1"`（升级路径出口，见 §1） |
| `orgId` | 策略主体组织（数据属主；orgId 双形态，org-genesis §2） |
| `roster.tier` | 名册可见性三档（产品 §九第一层）：`org-only` 仅组织（跨组织只见组织条目、无人员行）/ `representatives` 代表可见 / `public` 名册公开 |
| `roster.fields[]` | 字段级掩码（产品 §九：名册公开不等于手机号公开）：逐字段独立受众；**未声明字段缺省不对外暴露**（fail-closed） |
| `upward[]` | 向上开放矩阵（产品 §三：逐「数据集合 × 上级域」配置）：`collection` 开放的数据集合名，`to` 上级共同体域 orgId——持 `to` 域已验证成员资格凭证者可读该集合；**无条目 = 不向任何上级开放**（fail-closed 缺省） |
| `updatedAt` | 更新时刻（Unix 毫秒，展示/LWW 用，无求值语义） |
| `sigSet` | 可省（缺省键省略）：组织签名包（org-signature §2），保存合入校验归 C3；**求值入口不验签**——文档按哈希自认证（同 credId 先例），`policyRef` 复算即完整性校验 |

```
policyDocHash = sha256hex(normalizeObject(策略文档剔除 sigSet))   // 64 hex 小写
```

`readPolicy.policyRef`（read-gate §2）的值 = 文档的 `policyDocHash`：声明只存哈希槽位，文档本体经声明/同步面送达后由消费方复算比对。

## 3. 受众模型与请求者上下文

受众阶梯（rank 从小到大，静态分析比较用）：

| 受众 | 成员资格（请求者 ∈ 受众 ⇔） | rank |
| --- | --- | --- |
| `org-members` | 是数据属主组织成员 | 0 |
| `representatives` | 是属主组织成员，**或**是属主（共同体）某成员组织的代表 | 1 |
| `public` | 恒真（含无凭证的外部节点） | 2 |

> B1 最小集不设独立的「域成员」受众：共同体成员资格以「呈现凭证 `subjectDomain` 匹配」的形态只出现在向上开放矩阵判定中（§4 第 5 条）。

请求者上下文（求值输入，由数据账号侧在 read-gate §4 第 1–4 步全部通过后装配）：

- `isOrgMember` / `isRepresentative`：请求者与数据属主组织的关系（来自名册视图；关系判定本身不在本模块）；
- `credentials`：已通过验证链的呈现凭证摘要 `[{credType, subjectDomain}]`（credential §6 全链 + holderProof 之后的可信摘要）。

请求分类 `ReadRequest`：`roster-row`（带 `rowIsRepresentative` 行标记）/ `roster-field`（带字段名）/ `collection`（带集合名）。

## 4. 求值语义（`evaluate_read`，fail-closed）

1. **引用绑定**：`policyRef` 复算 ≠ `policyDocHash` → 拒绝（`policy-ref-mismatch`）——文档任何字段被篡改即失配；完整性校验先于引擎分派（篡改文档的 `engine` 字段不可信）；
2. **引擎**：`engine != "b1"` → 拒绝（`unsupported-engine`）；
3. **名册行**（`roster-row`）：`isOrgMember` → 放行（域边界基线：本组织成员总见本名册）；`tier = org-only` → 拒绝（`row-hidden`）；`tier = representatives` → 仅 `rowIsRepresentative` 行放行；`tier = public` → 放行；
4. **名册字段**（`roster-field`）：`isOrgMember` → 放行（基线）；未声明字段 → 拒绝（`field-hidden`）；已声明字段按受众：请求者 ∈ audience → 放行，否则拒绝（`field-hidden`）。字段判定**不回看档位**（档位管行可见性，字段规则管字段，两条正交；行不可见时字段判定无实际意义，矛盾组合已在保存期被 §5 `field-rule-shadowed` 挡下）；
5. **数据集合**（`collection`）：`upward` 存在 `(collection, to)` 条目**且**请求者呈现凭证中有 `subjectDomain == to` 的已验证凭证 → 放行；否则拒绝（`not-covered`）。

拒绝统一由 read-gate 落 `denied: true` 空集应答（read-gate §4）。

## 5. 静态分析（保存策略时，`analyze(doc, prev)`，求值器之外的纯函数）

严重级：**Error 阻断保存**（规则冲突/不可达）；**Warning 需显式确认**（暴露面较上一版扩大）。`prev` = 上一版策略文档（同 `orgId` 链，可选——首版传 `None`）。

| 级别 | code | 触发 |
| --- | --- | --- |
| Error | `invalid-structure` / `unsupported-engine` | 结构校验失败（policyV/orgId 形状/字段名/集合名/`to` 形状） |
| Error | `duplicate-field-rule` | 同名字段规则重复声明 |
| Error | `duplicate-upward-entry` | 同一 `(collection, to)` 重复声明 |
| Error | `field-rule-redundant` | 字段受众 `org-members`——域边界基线已保证成员可见，规则无效 |
| Error | `field-rule-shadowed` | `tier = org-only` 时一切字段规则不可达（行对外全隐） |
| Warning | `roster-tier-raised` | 档位较 `prev` 提高（rank 比较，§3 阶梯序） |
| Warning | `field-audience-widened` | 同名字段受众较 `prev` 放宽 |
| Warning | `field-exposed` | 新增字段规则且受众非 `org-members`（上一版该字段缺省不对外） |
| Warning | `new-upward-entry` | 新增向上开放条目（新「集合 × 上级域」暴露） |

收窄（档位降低、条目/字段移除）不告警。code 逐字稳定（golden vectors 与跨层上报按此对齐）。

## 6. 与 read-gate 的对接（read-gate §4 第 5 步落地口径）

`readPolicy.policyRef` 存在时：数据账号侧载入文档 → 复算 `policyDocHash` 比对 → `evaluate_read(policyRef, doc, requester, request)` → 任一拒绝 = `denied: true` 空集。第 1–4 步（readAuth 结构/验证链/类型匹配/holderProof）通过是前置条件——求值只消费可信凭证摘要，不重复验签。

## 7. 验收向量（登记：`code/spec/vectors/community.json`)

| case 组 | 内容 | 状态 |
| --- | --- | --- |
| `readGate.policyRef` | `policyRef` 求值矩阵：名册三档 × 请求者关系、字段掩码、向上开放矩阵（命中/未覆盖/域不符）、`engine` 不匹配、`policyRef` 篡改；静态分析冲突/扩大告警码 | 已产出（C5 `core/examples/gen_policy_vectors.rs` 自产回填；消费测试 `core/tests/community_policy_vectors.rs`） |
