# org-genesis（创世策略记录与新 orgId / 域类型 / 成员 kind）

> 状态：**C1 已线上实现**（2026 接线补完）：创建路径一律创世哈希型 orgId、
> 创世记录落 `org:genesis:{orgId}` 并随 orgsync（org:structure@v1）全员流动、
> domainType 全链路贯通（UI → IPC → 内核 → 记录）；入站合入侧执法已接线
> （创世三重校验写一次不可变、trustDecl 经 OrgSigSet 五步链合入、名册
> kind/成环硬规则合入时剔除违规条目）。剩余缺口：跨组织加入的网关邮箱
> accept 流（加入时验证目前落在合入侧）。新策略修订按 §5 收集签名并经治理窗后追加。依据：[总体方案](../../architecture/community-affairs) §4、§6 方案 C（决策点 1 已定 **C1**）。
> 通用编码约定见 [community 总约](README)。
>
> 成员种类由目标组织创世记录的 `acceptedMemberTypes` 声明。缺省时用创建模板推断，leaf 接受个人，community 接受组织。组织身份与个人身份沿各自的签名和加入流程验证。

## 1. 创世策略记录线形

新创建组织一律携创世策略记录出生：

```json
{
  "genesisV": 1,
  "name": "阳光小区",
  "description": "……",
  "domainType": "community",
  "rootPublicKey": "<b64 32B 组织根公钥>",
  "orgAddress": "<55 字符 base32>",
  "signingPolicy": { "kind": "any-admin" },
  "transition": { "kind": "delayed-veto", "delayMs": 259200000, "vetoThreshold": { "count": 1 }, "whenMembersExceed": 1 },
  "createdBy": "<64hex rootId>",
  "createdAt": 1720000000000,
  "sig": "<b64 64B>"
}
```

| 字段 | 约束 |
| --- | --- |
| `genesisV` | 恒 1 |
| `name` / `description` | 同 [org-record](../org/org-record) §3.1 归一化口径（trim + 连续空白归一） |
| `domainType` | 创建模板，取 leaf 或 community，创建后固定。 |
| `acceptedMemberTypes` | 可选的非空成员种类数组，元素为 person 或 org，种类不可重复。显式数组按原次序参与创世签名和 orgId 哈希。创建后固定。键缺失时保留原始签名字节，按创建模板推断。 |
| `rootPublicKey` | 组织根 Ed25519 公钥（`org-address`（已迁 code 仓库 docs/protocol/community/org/） §15 同一密钥体系） |
| `orgAddress` | **互绑（C1）**：必须等于 §15 公式对 rootPublicKey 的派生值（`base32(sha256(pub)‖checksum)`）——创世记录与组织地址记录互相锚定：创世含 orgAddress，地址记录的 `orgId` 字段（`org-address`（已迁 code 仓库 docs/protocol/community/org/） §16.1）必须等于本记录算出的新 orgId |
| `signingPolicy` | 组织签名策略：`{ "kind": "any-admin" }`（默认，任一现任管理员签）\| `{ "kind": "m-of-n", "m": <int>, "n": <int> }`（1 ≤ m ≤ n）。求值规则见 [org-signature](org-signature) §4 |
| `transition` | 单人→集体决策过渡声明（产品「创建者默认值」）；默认：成员数超过 1 后策略修改改走 delayed-veto。可为 `null`（创建者即集体——如 m-of-n 创世） |
| `createdBy` | 创建者个人 rootId；创建者自动为首任 admin（既有约束不变） |
| `sig` | **组织根私钥**对 `canonical(剔除 sig 的全部字段)` 的签名 |

## 2. 新 orgId

```
orgId = "org_" + sha256hex(normalizeObject(创世策略记录剔除 sig))   // "org_" + 64 hex = 70 字符
```

- **自认证**：orgId 由创世记录（含组织根公钥与初始策略）哈希承诺——验证上层声明只需直接相邻层策略，套娃验证成本与深度无关（产品第四节）；
- **双形态并存（C1 已定）**：
  - legacy：`org_<16hex>` 随机（[org-record](../org/org-record) §3.1 现状），保留不变；
  - 新形态：`org_<64hex>` 创世哈希；
  - 识别规则 = 长度判别：`^org_[0-9a-f]{16}$`（legacy）/ `^org_[0-9a-f]{64}$`（创世哈希型）；两者之外的 orgId 一律非法。

### 2.1 既有线形变更与兼容策略（登记）

| 变更点 | 现状 | 处置 |
| --- | --- | --- |
| `org-address`（已迁 code 仓库 docs/protocol/community/org/） §16.3 第 3 步 | orgId 校验 `^org_[0-9a-f]{16}$` | 放宽为双形态正则 `^org_([0-9a-f]{16}|[0-9a-f]{64})$`；地址记录线形本身不变 |
| org 记录/邀请/成员各键中的 orgId 槽位 | 隐含 16 hex | 同样按双形态接受；所有新校验点一律用双形态正则 |
| 创世策略记录的存放 | 无 | 新键 `org:genesis:{orgId}`（单记录，写一次不可变），并入 org:structure@v1 键域全员流动（变更注记见 [org-orgsync](../org/org-orgsync) §20.2.3） |
| 旧端行为 | 只认 16 hex | **如实降级**：旧端拒绝新形态 orgId 即不与其互通——创世哈希型组织要求全新端，不做旧端兼容（新组织形态，无存量数据，无迁移义务）；legacy 组织的全部既有行为一字节不变 |

### 2.2 legacy 组织加入共同体（降级如实标注）

存量 `org_<16hex>` 组织可加入共同体，但其 orgId 无自认证性：组织签名验证依赖名册快照的**传输层可信锚**（sync-evidence §6 锚记录面），验证方须如实标注降级（总体方案 §4.3）。legacy 组织可自愿发布创世策略记录（`org:genesis:` 键同样承载）以公开其 signingPolicy——**orgId 不变**，记录仅作策略公开锚，不产生自认证性。

## 3. 域类型与成员 kind 扩展

### 3.1 OrganizationRecord 扩展（org-record §3.1 追加字段）

```
domainType?: 'leaf' | 'community'    // 缺省 'leaf'（向后兼容：存量记录无此键即叶组织）；创建时确定、不可变更
```

- 新组织（创世哈希型）**必须**显式携带且与创世策略记录一致；不一致 = 创世无效；
- 变更注记已落 [org-record](../org/org-record) §3.1 表下。
- 删除守卫（2026-09-08 A13 修订）：**全部域类型**不可删除（[community-model](../../product/community-model)：域不可解散，只可退出——全员退出后为空域只读历史档案）；删除通路已整体移除（前端/壳层/kernel/service 公开入口全拆），仅存 `core/src/org/service/create.rs::delete_organization_impl` 全域守卫 fail-closed 兜底（`CommunityDomainNotDeletable`）；成员自退出走 `leaveOrganization`（最后一名成员退出即成空域）。

### 3.2 OrganizationMember 扩展（org-record §3.1 OrganizationMember 追加字段）

```
kind?: 'person' | 'org'              // 缺省 'person'（向后兼容）
orgBinding?: { orgId?: string,      // opt-in 公开 orgId 绑定（可见性策略，产品第三节；缺省不公开）
               orgAddress?: string }
```

- 加入、邀请与名册合入共享同一准入判定。显式声明优先；不在声明内的成员拒收。组织成员仍须通过各自的身份验证及成环检查。
- `kind: 'org'` 时：成员条目的 `rootId` 槽位承载该组织**在本域的域身份 id**（§4 派生，`^[0-9a-f]{64}$` 不变）——orgId 不直接出现在成员关系中；`nodeInfo` 语义变为「该组织的数据账号/网关账号端点集」（经该组织自己的网关发布解析获得，复用 `org-address`（已迁 code 仓库 docs/protocol/community/org/） §16 组织地址记录），不内嵌个人 rootId；
- `orgBinding` 为成员自写字段（仅本人可改，同 accessKey 口径）；公开 orgId 属可见性策略；
- 旧端读到含未知字段的成员条目按既有「忽略未知键」行为解析（nodeInfo 端点化先例，org-orgsync §20.8.1）——但**共同体域整体要求全新端**（§2.1），混端运营不做承诺。

### 3.3 禁止成环（系统底层不可变规则）

- 成员关系必须保持 **DAG**：A 加入 B 之后，B 不得再加入 A；任何组织策略不得覆盖本条；
- 实现口径：加入验证时在目标域的公开成员关系图（成员=组织，关系公开于该域名册）上纯逻辑 DFS——若「待加入组织」已出现在目标域的**可达祖先集**中（含目标域本身），成环即拒绝；
- 线上实现：`core/src/org/genesis.rs` `membership_would_cycle`（纯逻辑，上级域闭包由调用方注入）+ `core/src/org/service/community.rs` `OrganizationService::validate_org_join`（存储接线：名册 `orgBinding.orgId` 反查上级域；未公开绑定不进图，如实不承诺）；
- 图无单父约束（一个组织可加入多个共同体）。

## 4. 组织域身份派生（org-as-member）

组织根密钥对是裸 Ed25519 密钥（无 SLIP-0010 链码），域派生另行定义（个人侧 `identity`（已迁 code 仓库 docs/protocol/foundation/） §4 路径不变）：

```
domainSeed = HMAC-SHA512(key = 组织根私钥 32B 原始字节,
                         data = utf8("spark:org-domain:") ‖ utf8(domain))[0:32]
keypair    = ed25519 fromSeed(domainSeed)        // 与 identity §3 同方式
identity id = sha256hex(domainPublicKey)
```

- 共同体成员身份域串：`community:{communityOrgId}`（跨域不可关联，orgId 不出现在成员关系中）；
- 事务表态身份域串：`affair:{affairId}`（同个人上下文身份域串约定，`affair`（已迁 code 仓库 docs/protocol/affairs/） §2.2）；
- 组织根私钥不出本机/不进快照的红线不变（org-address §15）；域私钥按需派生，不独立存储。

## 5. 组织策略文档与修订链

组织签名验证需要「签名时刻的策略」（[org-signature](org-signature) §2 policyHash 回指）。策略文档线形：

```json
{
  "policyV": 1,
  "orgId": "org_<…>",
  "seq": 1,
  "prevPolicyHash": "<64hex>",
  "signingPolicy": { "kind": "m-of-n", "m": 2, "n": 3 },
  "updatedAt": 1720000000000,
  "governance": { "affairId": "<64hex>", "rulesHash": "<64hex>", "anchors": [] },
  "sigSet": { "…": "OrgSigSet，按 prevPolicyHash 对应策略签名" }
}
```

- **seq 0 = 创世策略记录**（§1），`policyHash₀ = sha256hex(normalizeObject(创世剔除 sig))`——即新形态 orgId 的哈希部分；
- 修订 = 追加记录：`prevPolicyHash` 指向前版，签名集合按**修订前**策略求值（含 transition 生效后的集体决策约束；单点禁令不可关闭——`affair`（已迁 code 仓库 docs/protocol/affairs/） §5.3 硬校验同源）；
- `policyHash = sha256hex(normalizeObject(策略文档剔除 sigSet))`；验证方按签名包内 policyHash 定位版本，沿 prevPolicyHash 链可溯至创世；
- 存放：策略修订记录入 `org:genesis:{orgId}` 同域的追加键 `org:policy:{orgId}:{seq:06}`，并入 org:structure@v1 键域（同 §2.1 变更注记）。

新修订的 `governance` 在旧策略签名前固定。它包含治理事务、提案所据规则版本、签名时组织已知的完整节点签名锚集，以及当时名单中身份、角色、进社时间和根签发域公钥绑定的最小快照。接收节点仍须与本地权威名册或此前观察的快照比对。线上锚集至少一条，逐条检查所属组织、签名、名册身份和时间，并以整组复算签名包承诺的锚根。节点后续刷新链头仍可重验原始载荷。旧向量继续使用其原始字段和哈希。

修订含已有预算授权时，`governance.budgetGrants` 按字典序承诺其完整已联署记录哈希。后加入的节点可用之后已经核验的修订确认旧预算在换版前存在，再按原策略复验其签名和历史名册。旧策略签名的未承诺包在新节点保持待验，直到取得可核验的承诺。

每条通过复验的修订使用 `org:policyproof:{orgId}:{seq}:{policyHash}` 保留原始证明。若同一已授权前序产生同序竞争，以完整连续链上较小的 policyHash 选取同序记录。已签修订先于所据事务到达时进入本地待验区，补齐事务和前序后再试。升级前已有的历史格式修订按原签名及旧策略验证，升级后收到的新修订必须带有效治理依据。

提案引用带 `windowV:1` 的规则，`change` 只含 `orgSigningPolicyRevision`，机制等于被引用版本的 `ruleChange`。已达创世 transition 条件的组织还须满足创世规定的机制、最低延迟和否决门槛。管理员签名在事务多签之前收集。后续签名包的 `subject` 是待写修订剔除 `sigSet` 后的哈希。组织同步接收方重新求值同一事务；请求方仅提供指针。已核验的同一记录可重复应用。

## 6. 决议效力的事先声明记录

组织声明「本域成员/某项规则由某某事务的决议决定」（产品「效力来源是事先声明」）：

```json
{
  "grantV": 1,
  "orgId": "org_<…>",
  "affairId": "<64hex>",
  "scope": "roster" | "policy" | "create" | "budget:<标签>",
  "declaredAt": 1720000000000,
  "sigSet": { "…": "OrgSigSet" }
}
```

- 存放：`org:effectgrant:{orgId}:{affairId}:{scope 安全编码}`，append 语义（撤销 = 新声明记录 `revoked: true` 覆盖同键，历史声明保留在存证链）。**scope 安全编码**（C6 落地登记，实现 `core/src/affair/effect.rs`）：保留 `[a-zA-Z0-9_:-]`，其余字节按 UTF-8 逐字节 `%XX` 大写十六进制转义——`:` 保留原文以维持 `budget:<标签>` 可读（orgId/affairId 均为无冒号 hex，键段结构不受影响）；`%` 必转义，故编码单射、可逆、键注入安全；
- **事先性判定**（C6 治理钩子的线形依据）：声明的存证锚定时刻必须**早于**所引用决议的锚定时刻（严格 `<`，相等不算早）——事后追认无效（防治理偷袭）；声明锚定时刻 = 存证链上 payloadHash 与现行声明记录逐字节一致的最早 put 条目时刻，声明无锚定 → 不产生效力（fail-closed）；
- 决议可以创设组织：新组织的创世策略记录可携带 `bornOf: { "affairId":…, "resolutionId": "<opHash>" }`（可选字段，公开合法性来源——「出生证明」）。

## 7. 验收向量（登记：`code/spec/vectors/community.json`）

| case 组 | 内容 | 状态 |
| --- | --- | --- |
| `orgGenesis` | 固定创世策略记录 → canonical 载荷逐字节 + 新 orgId（`org_`+64hex）+ sig 固定值；orgAddress 互绑复算 | 已产出（生成器自产） |
| `orgDomainIdentity` | 固定组织根私钥 + 域串 → §4 域公钥/身份 id 固定值 | 已产出 |
| `policyChain` | 创世 + 一条修订 → policyHash 链逐字节 | 已产出 |
| `cycleCheck` | 固定成员图 → 成环拒绝/无环放行用例集 | 已产出（生成器自产） |
| `memberKindEnforce` | 缺省声明时两种模板的成员类型判定矩阵 | 保留存量向量 |
| `acceptedMemberTypes` | 两种模板分别配缺省、仅个人、仅组织及混合声明；复算实际接受的成员类型与自认证 orgId | 八种组合 |
