# spark-verify-hoa 评审报告

> 2026-10-07 ｜ 插件设计 review（设计文档级，不改代码）
> 被评对象：`code/plugins/spark-verify-hoa/`（C11 验证插件参考实现，业主场景）
> 对照权威：`wiki/architecture/community-affairs.md`（§7.1/§7.2/§7.3）、`code/docs/protocol/community/credential.md`（§1–§6）、`wiki/product/community-model.md` §十、`code/docs/product/plugins/catalog.md` 里程碑二「身份认证」行（catalog.md:49）
> 关联评审：`wiki/review/spark-threshold-vouch-review.md`（两插件边界见 §2.6）

## 1. 插件概况

- 定位：验证插件参考示例（「插件是方法、验证人才是信任」）：申请人材料提交引导 + 验证人审核签发业主/居住资格凭证 + 凭证出示/验证演示。自我声明为**演示级**，两处诚实口径写进 README.md:20-38 与 model.ts:46-57：①签名主体是插件域身份而非验证人个人身份；②`HoaCredential` 是演示级线形，与 credential.md §2 协议线形零互操作。
- 形态：iframe 桥插件（index.ts:34-49 `connectPluginBridge` 握手后自挂载），Vue3 + Element Plus；manifest `supportedSpaces: ["org"]`（manifest.json:10）。
- 结构：`model.ts`（纯函数/数据模型，194 行，不依赖 SDK/Vue）、`service.ts`（业务服务层，319 行）、`sdk-credentials.ts`（sdk.credentials 对接层，56 行）、`HoaVerifyView.vue`；测试 3 个文件 677 行（model/service/window-layout）。
- 能力面：docs 四个集合 + `identity:sign` + `sdk.credentials` 只读五方法（listHeld/presentHolderProof/queryVerifiers/verify/queryRevocations）。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性 —— 基本一致（演示级降级均如实标注）

- catalog.md:49「身份认证｜成员/户主资格核验并签发业主凭证（验证插件，"插件是方法、验证人才是信任"）｜计划」——插件定位与该登记逐字吻合，「计划」状态与演示级现状相符。
- community-model.md §十：验证插件=方法、凭证只暴露资格结论（户号）、证据最小披露、凭证不设有效期+验证人主动注销、既往不咎、强制 L1 开源——逐条在 model.ts:5-9 头注与实现中落地（`SENSITIVE_FIELD_KEYS` 禁令 model.ts:92、`assertNoSensitiveFields` 在写同步集合前强制 service.ts:128/203；L1 声明双写 manifest.json:7 与 spark-plugin.json:2，自承「校验在分发/市场侧，插件无法自证」，与 §十 口径一致）。
- community-affairs.md §7.2：`sdk.credentials` 只读、**无签发接口**（签发走验证插件人机流程）——sdk-credentials.ts:25-31 的对接清单与 SDK 实际落地面（`packages/plugin-sdk/src/index.ts:1159-1175` PluginCredentialsAPI 五方法）逐字一致；「无签发接口」的架构约束被遵守（service.ts:173-177 如实说明）。
- credential.md：协议线形（§2）、验证链（§6 第 1–5 步）、注销快照（§3.2）在 sdk-credentials.ts:4-15 与 service.ts:243-284 中准确引用；本插件自产凭证**不过**内核验证链这一点被反复如实标注（README.md:28-38、service.ts:286-318），未冒充协议凭证。
- 偏差（如实声明，非隐瞒）：`HoaCredential` 线形与 credential.md §2 不同（无 credV/canonical credId/trustDecl 绑定），属「评审阻塞 3/4」的降级处理——架构上「签发流程在插件、格式在内核」的分工要求插件能产出协议线形凭证，但 SDK 刻意无签发接口且 `identity:sign` 只有插件域签名面（见 §3 硬伤 H1），插件在当前平台能力下**不可能**产出合规凭证，降级为演示线形是唯一选择，口径诚实。

### 2.2 manifest 声明与权限最小化 —— 通过

- 声明 `storage:read / storage:write / identity:sign / credentials:read`（manifest.json:15），与实际调用面精确对应：docs 读写（storage:*）、签发/注销签名（identity:sign）、credentials 五方法（credentials:read）。无多余声明。
- `identity:sign` 与 `credentials:read` 均为高级权限（`app/src-tauri/src/market/permissions.rs:58-82` ADVANCED_PERMISSIONS），须声明+安装授权，声明正确；`identity.verify` 属基础权限免声明（permissions.rs:49-55），未声明不构成违规。
- `storage:read/write` 本身是基础权限（permissions.rs:49-55 默认授予），声明属冗余但无害，与多数插件惯例一致。
- manifest.json 与 spark-plugin.json 的 permissions 双写一致（spark-plugin.json:15）。

### 2.3 数据模型：凭证签发/担保记录的数据结构、存储键 —— 结构清晰，两处弱点

- 四个集合（service.ts:52-57）：`hoa_applications`（材料**摘要**：标签+FNV 哈希+字节数）、`hoa_materials`（材料原文，doc 级 `__sync:false` 本地留存，service.ts:135-142）、`hoa_credentials` / `hoa_revocations`（演示凭证与注销，append-only）。`__sync:false` 机制经内核真实兑现（`core/tests/unit_org/plugin_docs.rs:38-41` `is_sync_disabled`），非空口约定——证据最小披露落法正确。
- 申请状态不由字段存储，而由凭证/注销记录推导（model.ts:184-194 `deriveApplicationStatus`）——与 append-only 纪律自洽，设计干净。
- 弱点①：内容哈希用 FNV-1a 32bit（model.ts:99-107），且注销签名载荷只绑定 `hashMaterialContent(reason)`（model.ts:177-179）——32 位非密码学哈希，碰撞可构造；作为「材料原文一致性锚」与「注销理由绑定」都偏弱（代码自承演示取舍，model.ts:99）。
- 弱点②：id 为 `Date.now()+随机`（service.ts:67-70），自承演示用途；正式应内容寻址（对齐 credential.md:43 credId = canonical 复算口径）。
- 凭证防篡改面本身设计正确：签名载荷绑定 orgId/credentialId/subject/type/unitNo/method（model.ts:161-174），验签侧重算比对防搬用（service.ts:293-304）。

### 2.4 SDK 使用与解耦 —— 通过（一处注释陈旧）

- 运行时唯一依赖 plugin-sdk（相对路径 `../../packages/plugin-sdk/src`，service.ts:28-37、index.ts:22-23），未 import 壳层任何模块，符合插件边界约定。
- `sdk-credentials.ts` 对五个方法做存在性校验、fail-fast 点名缺失方法（sdk-credentials.ts:38-55），杜绝接口错位被静默吞掉——纪律良好。
- 错误纪律：sdk.credentials 失败一律如实上抛（service.ts:20-21 头注），符合「不按权限降级静默吞掉」的评审整改口径。
- 注释陈旧：`index.ts:13-15` 头注仍写「sdk.credentials 只读**三**方法（listHeld / presentHolderProof / queryVerifiers）」，实际对接面已是五方法（sdk-credentials.ts:25-31），与自身 sdk-credentials.ts 矛盾。

### 2.5 安全面 —— 演示级口径诚实，但流程层缺一道本就可行的闸门

- 伪造面（已如实声明）：签发/注销签名主体是插件域身份（`identity:sign`，SDK index.ts:164-169「签名使用调用方插件域身份」），同一域钥匙不区分验证人；`issuerRootId` 虽取自 `sdk.runtime.currentRoot()`（HoaVerifyView.vue:347-348，是本机真实 root 而非手填），但只是文本字段、无密码学绑定；信任声明绑定、按验证人注销链、既往不咎时间线均不成立（README.md:22-27 自承）。
- **流程层缺口（本评审新增发现）**：`issueCredential`（service.ts:179-211）与 `revokeCredential`（service.ts:214-236）**不查** `queryVerifiers(orgId)`——任何安装本插件的用户可对任何申请签发/注销凭证。插件明明已持有 credentials:read 与 queryVerifiers 能力，却连「当前 root 是否在组织信任声明的验证人集合内、credType/method 是否匹配」这道**软闸门**都没设。软闸门防不了恶意（签名仍是域钥匙），但能防误操作、并让 UI 如实呈现「你不具备验证人资格」，成本极低。
- 演示自查 `verifyCredential`（service.ts:293-318）如实标注 `via:'local-demo'`：不核对签发人信任链、不过内核验证链；返回值结构化带 reason，不冒充内核裁决——诚实口径满分。
- 注销无授权绑定：任何人可对任何 credentialId 写注销记录（revokedBy 自报），演示级可接受，但重设计必须处理（§4）。

### 2.6 与 spark-threshold-vouch 的边界划分 —— 概念划分合理，接口缺失

- 概念上两者分工清晰且符合权威文档：本插件 = 验证插件（准入验证方法 + 签发流程，community-affairs.md §7.3「验证插件」），threshold-vouch = 门槛插件（产出「是否满足门槛」的签名证明，§7.3「门槛插件」，内核只验证产物）。担保链作为业主验证的一种**核验方法**（model.ts:18 `VerificationMethod` 已枚举 `'vouch-2'`），两者是「方法产物 ↔ 签发流程」的上下游关系，而非竞争关系。
- 但接口完全缺失：`'vouch-2'` 目前只是一个**标签**——`issueCredential` 不校验任何担保证明，申请材料结构（model.ts:34-44）也没有放 ThresholdProof 引用（如 linkRef/材料摘要位）的位置；threshold-vouch 侧的 `context` 是自由文本（其 model.ts:20-21），两边没有约定任何契约。选 `vouch-2` 与选 `deed-manual` 在系统行为上毫无差别。
- 结论：**边界划分本身合理，但「担保链作为验证方法」目前停留在枚举值层面，需要一份插件间契约把 ThresholdProof 接进签发前置**（见 §4 与 threshold-vouch 评审 §4）。

## 3. 问题清单

**硬伤**

- H1（平台缺口，非本插件罪过但须登记）：当前平台能力下插件**无法**产出 credential.md §2 协议线形凭证——`sdk.credentials` 刻意无签发接口（community-affairs.md §7.2），`identity:sign` 只有插件域签名面（plugin-sdk index.ts:164-169），拿不到验证人个人身份签名。导致信任声明绑定（credential.md §4）、§6 验证链第 4 步（信任匹配）、既往不咎时间线（§3.2）对本插件产物全部不成立。这是「验证插件」品类能否落地的总开关。
- H2（流程闸门缺失）：签发/注销不查 queryVerifiers，任何人可签发/注销（service.ts:179-236）。即便签名面是演示级，这道软闸门今天就能做而未做。

**不合理**

- U1：FNV-1a 32bit 用作材料内容哈希与注销理由绑定（model.ts:99-107、177-179），非密码学强度；演示可忍，但「材料摘要进同步集合」意味着它是跨节点的一致性锚，应换 SHA-256。
- U2：index.ts:13-15 注释「只读三方法」与实际五方法对接面矛盾——文档漂移。

**建议**

- S1：id 改内容寻址或单调序号（service.ts:67-70 自承）。
- S2：`'vouch-2'` 方法与 spark-threshold-vouch 的 ThresholdProof 建立契约（§2.6）。
- S3：演示自查 UI 已如实标注 local-demo，保持；迁移协议线形后该路径应整体退役，避免两套验证语义长期并存。

## 4. 重设计方案（文档级，不改代码）

分两档：**A 档（平台缺口补齐前，本插件可自行实施）** 与 **B 档（依赖平台能力，登记给主账号/平台层）**。

### A 档：演示线形下的加固

1. **验证人软闸门**：`issueCredential`/`revokeCredential` 前置 `queryVerifiers(orgId)`，要求 `currentRoot()` 的 rootId 命中信任声明 verifiers 且 credType/method 在授权范围内；不命中则拒绝并在 UI 如实呈现「当前身份不在本组织验证人信任声明中」。依据：credential.md §4 trustDecl 语义 + 插件已持 credentials:read。
2. **哈希升级**：材料 contentHash 与注销理由绑定改 SHA-256（内核已有 canonical/SHA-256 口径，credential.md:43）；保留 FNV 仅作演示兼容备注。
3. **方法-证据绑定**：`VerificationApplication` 增 `evidenceRef` 字段（内容哈希引用）；method=`vouch-N` 时必须附 spark-threshold-vouch 产出的 ThresholdProof（proofId + 免权限验签通过），签发前由插件调 `identity.verify` 逐项复算（对面 verifyProof 已是免权限路径）；method=`deed-manual`/`gov-realname` 时附材料摘要清单。签发载荷中追加 evidenceRef 绑定，防「换了方法还沿用旧证据」。

### B 档：迁移协议线形（需平台层先行）

1. **平台能力需求（登记给主账号）**：二选一——
   - 个人身份签名路径：`identity:sign-personal`（个人根钥匙签名，强制用户确认弹窗，权限位单列高级），插件自行组装 §2 线形；或
   - `sdk.credentials.issue` 门面：入参为 §2 字段集，内核负责 canonical、credId 复算、个人钥匙签名、写入 `cred:held:`——签发流程仍在插件人机层，格式与签名在内核，最贴合 community-affairs §7.1「内核管格式、签发归插件」的分工。**推荐后者**。
2. **迁移后的插件形态**：HoaCredential 线形整体替换为 §2（unitNo → `claims.household`，method → `plugin:spark-verify-hoa:<method>`，issuer = 验证人个人身份）；本地演示自查路径退役，验证一律走 `sdk.credentials.verify`（§6 链）+ `queryRevocations`；注销走 §3 验证人签名注销链（每验证人独立 seq/prevHash 链），取代现 revocation 记录结构；既往不咎由 trustDecl `effectiveFrom` 自动承载。
3. **L1 兑现**：维持 manifest+spark-plugin.json 双写声明，待分发/市场侧 L1 校验落地后接入（当前插件无法自证，index.ts:7-11 已如实说明，无需插件侧动作）。

## 5. 待核事项

- 待核1：`hoa_materials` 集合的声明本身写的是 append-only 同步策略（service.ts:63-64 注释自承「不写同步策略语义，文档级 __sync:false 控制」），依赖**每条记录**都带 `__sync:false` 字段才不外泄；需核内核是否对「声明为同步集合但记录级 __sync:false」有兜底之外的语义（如查询/索引面是否也按本地处理）。内核 `is_sync_disabled` 单测存在（core/tests/unit_org/plugin_docs.rs:38-41），记录级控制成立，但集合声明与记录级控制的双轨制本身易误用。
- 待核2：`sdk.runtime.currentRoot()` 返回的 rootId 在 org 空间插件上下文中的语义（个人根身份还是组织域身份）——影响 §4-A1 软闸门比对 trustDecl.verifiers.identity 时的身份口径是否同域。
- 待核3：「评审阻塞 3/4」的原始出处（README 与 model.ts 引用但未给文档链接），需与主账号的历史评审记录对表，确认个人身份签名路径是否已有立项。
