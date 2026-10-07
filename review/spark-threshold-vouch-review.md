# spark-threshold-vouch 评审报告

> 2026-10-07 ｜ 插件设计 review（设计文档级，不改代码）
> 被评对象：`code/plugins/spark-threshold-vouch/`（C11 门槛插件参考实现，担保链）
> 对照权威：`wiki/architecture/community-affairs.md`（§7.3 门槛插件、§8 防水军体系）、`code/docs/product/plugins/catalog.md`、`wiki/product/community-model.md` §十
> 关联评审：`wiki/review/spark-verify-hoa-review.md`（两插件边界见 §2.6）

## 1. 插件概况

- 定位：门槛插件参考示例——被担保人发起请求，N 名已有参与者担保，收齐后组装「是否满足门槛」的签名证明（ThresholdProof）；内核/事务客户端只验证产物，不执行担保流程（community-affairs.md §7.3）。自我声明**演示级**：所有担保与组装签名主体均为插件域身份，不证明担保人个人身份（README.md:14-27）。
- 形态：iframe 桥插件（index.ts:29-48），Vue3 + Element Plus；manifest `supportedSpaces: ["personal"]`（manifest.json:10）——**此点为本评审主要疑点，见 §2.3/§3-H1**。
- 结构：`model.ts`（纯函数，152 行）、`service.ts`（221 行）、`VouchView.vue`；测试 3 个文件 482 行。
- 能力面：docs 三个 append-only 集合 + `identity:sign`（担保/组装签名）+ `identity.verify`（免权限验签产物）。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性 —— 概念一致，消费端缺失

- community-affairs.md §7.3：「门槛插件（担保链/成本类——产出'是否满足门槛'的凭证或签名证明，**内核只验证产物**）」——插件定位逐字吻合：ThresholdProof 是签名证明产物，`verifyProof`（service.ts:184-220）免权限、确定性（任何节点对同一证明同一结论），担保业务语义全在插件侧，协议无地位。
- §8 防水军体系「账龄（内核）+ 凭证/担保/成本（插件）= 成本门槛」——本插件正是「担保」分量的参考实现，位置正确。
- catalog.md 无门槛插件独立登记行（最近邻为 :49 身份认证行），本插件属 C11 参考实现（community-affairs.md:232），登记口径不冲突。
- 缺口：§7.3 的语义是「内核/事务客户端**验证**产物」，但当前没有任何事务客户端/内核路径消费 ThresholdProof——`context` 字段（model.ts:20-21，治理上下文/事务 id）是自由文本，没有事务侧验证钩子。产物可验但无人验，属端到端链路未闭环（演示级可接受，须登记）。

### 2.2 manifest 声明与权限最小化 —— 通过

- 声明 `storage:read / storage:write / identity:sign`（manifest.json:15），与调用面精确对应：docs 三集合读写 + 担保/组装签名。`identity.verify` 属基础权限免声明（`app/src-tauri/src/market/permissions.rs:49-55`），README.md:12「免权限验签」口径与权限表一致。
- `identity:sign` 为高级权限（permissions.rs:61），声明正确。未声明 credentials:read 等无关权限——最小化达标。
- `storage:read/write` 为基础权限，声明冗余但无害（同多数插件惯例）。manifest 与 spark-plugin.json:14 双写一致。

### 2.3 数据模型：担保记录的数据结构、存储键 —— 载荷绑定设计正确，空间选择存疑

- 三个 append-only 集合（service.ts:31-41）：`vouch_requests` / `vouches` / `vouch_proofs`；证明内嵌完整担保集合（model.ts:41-54 ThresholdProof.vouches），产物自包含、可脱离集合独立验签——形态正确。
- 防重放/防搬用设计到位：担保载荷绑定 requestId+context+subject+voucher（model.ts:94-105），担保无法剪贴到别的请求；证明载荷绑定 proofId+requestId+context+subject+担保集合哈希（model.ts:118-133）；组装前置 `assertAssemblable` 拒绝门槛不足与重复担保人（model.ts:139-152）；`isThresholdMet` 排除被担保人自担保、按不同担保人计数（model.ts:107-116）。纯函数层逻辑严谨。
- **空间疑点**：manifest `supportedSpaces: ["personal"]`（manifest.json:10）。SDK 语义下插件 docs 集合「同步到自设备间还是组织内由内核按运行空间处理」（`packages/plugin-sdk/src/index.ts:97`）——个人空间集合只在**同一用户的自设备间**同步。而担保流程天然是跨主体的：请求者、N 个担保人是**不同的人**。集合放个人空间意味着跨参与者的数据没有任何汇聚通道，多方流程在实际拓扑上跑不通；现状能「跑通」恰恰因为担保人 rootId 是手填文本（§2.5-S1），一个人就能演完全部角色。对照 verify-hoa 用 org 空间（其 manifest.json:10）承载多方审核流程，本插件的空间选择与之矛盾。
- 弱点：担保集合哈希用 FNV-1a 32bit（model.ts:60-68 hashText、:126-131 vouchSetHash）——非密码学哈希进签名载荷，碰撞可构造，应换 SHA-256。id 为 Date.now+随机（service.ts:43-46，自承演示）。请求无截止期/无作废路径，担保无撤回路径（append-only 下只能追加，无「撤销担保」记录类型）。

### 2.4 SDK 使用与解耦 —— 通过

- 唯一依赖 plugin-sdk（service.ts:18、index.ts:16-17 相对路径引用），无壳层 import；model.ts 不依赖 SDK/Vue 可单测（model.ts:14 自承，测试佐证）。verifyProof 走 `identity.verify` 免权限纯函数路径（service.ts:178-183 注释与实现一致），符合「产物免权限可验」设计。

### 2.5 安全面 —— 演示级口径诚实，但存在两道**今天就能修**的弱化

- 已声明的伪造面（README.md:14-27）：签名主体是插件域身份，恶意用户可为任意「担保人」伪造担保且验签通过。属实且如实标注。
- **S1（超出诚实口径的实际弱化）**：担保人与被担保人身份是** UI 自由文本输入**——VouchView.vue:38 `subjectRootId` 手填、:67 担保人 rootId 手填、:184-191 `addVouch(request, voucher)` 直接把手填字符串签进载荷。对比 verify-hoa 至少用 `sdk.runtime.currentRoot()` 取本机真实 root（其 HoaVerifyView.vue:347-348），本插件连「担保人 = 当前操作者」这一层都没绑。诚实口径说「rootId 为自报文本」，但实现比口径更弱：不是「自报」，是「代填任何人」。
- **S2（未利用的免费硬化）**：插件域身份按（根身份 × 域串）派生（community-affairs.md §8「域身份派生…跨事务不可关联」；SDK index.ts:164「签名使用调用方插件域身份」）——**不同用户的同一插件域公钥必然不同**。因此每份 Vouch 自带的 `signature.publicKey` 已经是密码学真实的「不同 Spark 身份」证据：按**不同签名公钥**计数即可得到「N 个不同身份担保」的真实语义，无需等待个人身份签名路径。现状却按自报的 `voucherRootId` 字符串计数（model.ts:108-110 `countDistinctVouchers`），一人签 N 份填 N 个字符串即过门槛——主动放弃了域身份派生机制白送的防伪强度。这是本评审认为最典型的「明显不合理」。
- 组装人签名绑定整个担保集合（service.ts:167-171）防组装后偷换——设计正确；`verifyProof` 逐项结构化返回（service.ts:184-220）如实呈现每项检查，不整体报错——纪律良好。

### 2.6 与 spark-verify-hoa 的边界划分 —— 概念划分合理，接口缺失

- 概念分工符合 §7.3 的两类插件定位：本插件 = 门槛方法（产出证明产物），verify-hoa = 验证插件（消费证据、走签发流程）。担保链可以是业主验证的一种核验方法，也可独立服务于其他治理场景（事务门槛），保持独立插件是对的——门槛机制通用，不应焊死在业主场景里。
- 但两边没有任何契约：verify-hoa 的 `VerificationMethod` 枚举了 `'vouch-2'`（其 model.ts:18）却不消费 ThresholdProof；本插件的 `context` 是自由文本，没有约定「作为验证方法证据时 context 填什么、proof 如何被引用」。两边各自诚实、互不认识。
- 结论：**独立成插件的边界划分合理；缺的是一份插件间契约**（ThresholdProof 的引用方式与验签入口），见 §4-A3。

## 3. 问题清单

**硬伤**

- H1（空间选择）：`supportedSpaces: ["personal"]` 使三个集合只在单用户自设备间同步（plugin-sdk index.ts:97），跨主体的担保流程在真实多设备拓扑下无法汇聚数据；门槛插件的「N 名已有参与者」语义要求组织/事务级共享面。要么改 org 空间，要么定义跨节点交换通道（如 messages 定向投递），现状两者皆无。
- H2（端到端无消费者）：§7.3 语义是「内核/事务客户端只验证产物」，但无事务客户端消费 ThresholdProof，`context` 无类型契约——产物可验而无人验，链路未闭环（演示级可容忍，须登记为缺口而非特性）。

**不合理**

- U1（最典型的不合理）：按自报 `voucherRootId` 字符串计不同担保人（model.ts:108-110），而非按签名公钥计数——放弃了域身份派生机制天然提供的「不同公钥 = 不同身份」防伪强度（§2.5-S2）。
- U2：担保人/被担保人身份 UI 自由文本输入（VouchView.vue:38/67/184-191），比自身诚实口径宣称的「自报」更弱（§2.5-S1）。
- U3：FNV-1a 32bit 进签名载荷（vouchSetHash，model.ts:126-131），应换 SHA-256。
- U4：请求无截止期/作废路径，担保无撤回记录类型——append-only 不等于不能表达「撤回」，缺一条 revoke-vouch 记录类型。

**建议**

- S1：id 内容寻址化（proofId 可对 canonical 载荷复算，对齐内核 credId 口径）。
- S2：proof 增导出形态（独立 JSON 文件/复制串），让「免权限验签」在插件外也可复算——verifyProof 逻辑全在纯函数层，导出成本低。

## 4. 重设计方案（文档级，不改代码）

### A 档：演示线形下的加固（插件可自行实施，不依赖平台新能力）

1. **担保人身份绑签名公钥**：`addVouch` 不再接受手填 voucherRootId；担保人身份 = `sdk.runtime.currentRoot()` + `identity.sign` 返回的 `publicKey` 双写，`countDistinctVouchers` 改为按**签名公钥**去重计数（自报 rootId 保留为展示字段）。门槛语义从「N 个字符串」升级为「N 个不同插件域身份（≈N 个不同 Spark 根身份）」——密码学真实、今天可做。UI 同步改：担保操作自动以当前身份签名，删掉担保人输入框。
2. **空间迁移**：`supportedSpaces` 改为 `["org"]`（或 personal+org，以 org 为正典），集合随组织同步面流动，担保人作为组织成员在同一数据面上写入；`context` 约定为 `affair:<affairId>` 或 `org:<orgId>` 的受限词法（校验前缀），替代自由文本。
3. **哈希升级**：vouchSetHash 及一切进签名载荷的哈希改 SHA-256。
4. **生命周期补全**：请求增 `expiresAt`（声明式，过期请求禁止组装）；增 `vouch_retractions` 集合（担保人撤回记录，验签侧按「担保 - 撤回」差集计数），保持 append-only 纪律。
5. **消费契约**：定义 ThresholdProof 的最小消费接口——`{ proof, verify(): structured result }` 可导出 JSON；verify-hoa 侧 method=`vouch-N` 时以 proofId + 免权限验签作为签发前置证据（对侧评审 §4-A3 同一契约的两端）。

### B 档：平台能力补齐后（登记给主账号/平台层）

1. **个人身份签名迁移**：与 verify-hoa 共用同一平台缺口（个人身份签名路径或内核签发门面，见 spark-verify-hoa-review §4-B1）。落地后担保签名主体从插件域身份升级为担保人个人身份，`voucherRootId` 获得密码学绑定，README 诚实口径整段退役。
2. **事务侧验证钩子**：按 §7.3「内核只验证产物」补事务客户端消费点——事务规则声明「参与门槛 = 有效 ThresholdProof（context 匹配、不同签名者 ≥ N）」，客户端验证 = 重算载荷 + identity.verify + 计数，不执行担保流程。本插件只需保证产物线形稳定并冻结版本号（proofV 字段）。

### 边界结论（两插件关系）

维持两个独立插件：门槛担保是通用方法插件（服务业主验证之外的事务门槛场景），verify-hoa 是验证方法+签发流程。需要补的是**契约而非合并**：ThresholdProof 作为验证申请的证据引用（evidenceRef），验签入口复用本插件的免权限纯函数。若未来担保链只服务业主验证一个场景，再评估内联为 verify-hoa 的一个方法模块。

## 5. 待核事项

- 待核1：个人空间插件 docs 集合的实际同步拓扑——「同步到自设备间还是组织内由内核按运行空间处理」（plugin-sdk index.ts:97）是按运行空间整体判定，还是集合级可配？若集合级可配 org 同步，H1 的严重度降级为「声明未配」而非「空间选错」。
- 待核2：域身份派生的具体口径（identity §4）：同一根身份在不同设备上派生的 `plugin:spark-threshold-vouch` 域公钥是否恒定？§4-A1 的「按公钥计数」依赖此恒定性；多设备同一人会贡献多个公钥还是同一个？
- 待核3：ThresholdProof 是否已有计划中的事务客户端消费点（C11 之后的波次），还是纯演示终点站——影响 H2 的定性（临时缺口 vs 永久演示）。
- 待核4：`context` 若约定为 `affair:<id>`，事务 id 的词法与存在性校验应由谁做（插件侧只能做词法，存在性需 sdk.affairs 读面，本插件当前未声明 affairs:read——引入校验会扩大权限面，需权衡）。
