# spark-chat 插件评审报告

> 日期：2026-10-07
> 对象：`code/plugins/spark-chat`（内置聊天应用，「内置（插件化重构中）」状态）
> 评审方式：设计 review（不改代码）；依据为插件源码、`code/packages/plugin-sdk`、壳层宿主代码与权威文档。

## 1. 插件概况

- manifest：`plugins/spark-chat/manifest.json` — id `spark-chat`，category `social`，supportedSpaces `["personal","org"]`，permissions `storage:read/write` + `messages:read/write`，单视图 `default`（type app），`sdkVersion: "1"`。
- 形态：iframe 桥插件（`index.ts:26-33` 经 `connectPluginBridge` 握手，`bindPluginRuntime` 注入 SDK/上下文后自挂载）。宿主为 `sandbox="allow-scripts"` 单标志沙箱 iframe（`code/app/src/components/plugin/PluginIframeHost.vue:11`）。
- 结构：壳层消息 UI 功能对等迁移 —— `src/store.ts`（864 行，会话/消息响应式缓存 + 全部写操作）、`src/sdk-host.ts`（139 行，壳层宿主接口 → `sdk.messages` 同签名适配）、`src/filter-rules.ts`（§4.3 个人过滤规则）、`src/host-types.ts`（DTO 本地同形拷贝）、组件 8 个、测试 5 个。
- 数据面：消息/会话经 `sdk.messages`（内核 message 模块为唯一真源）；过滤规则存插件数据域集合 `spark-chat:filter-rules`（scope local，`filter-rules.ts:31`）。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性

**结论：定位符合，且与「记录在案的 v1 缺口」基本对齐；但存在一处文档声称等价、实际不等价的功能断裂（见硬伤 H1）。**

- catalog 定位「会话列表与消息界面；可整体替换的独立插件，不享有内核特权；内置（插件化重构中）」（`docs/product/plugins/catalog.md:63`）——与实现一致：数据全走 SDK，无任何内核特权通道。
- communication §4.2 目标设计「数据归属不变：消息在 sled，插件经 §4.1 API 访问——换插件数据原样还在」（`docs/architecture/community/communication.md:49`）——实现符合（`store.ts:1-15` 头注、`sdk-host.ts:55-91` 全方法直通 `sdk.messages`）。
- §4.2 壳层保留面「应用会话列表挂载区」v1 仍在壳层（`communication.md:50`，缺口清单 `communication.md:28`）——插件侧对应为适配层过滤 `app:` 前缀会话（`sdk-host.ts:66-68`）与整族桩实现（`sdk-host.ts:85-89`），与记录在案的缺口一致。
- §4.3 个人过滤规则（`communication.md:54-56`，A20 落地记录 `communication.md:30`）——实现符合：纯本地渲染前过滤、内核零改动、存插件数据域 scope:local、JSON 导入导出（`filter-rules.ts:1-14, 152-258`）。
- 协议面：插件未引入任何协议变更，纯 `/spark/dm/1.0.0` 数据消费方；与 `docs/protocol/foundation/p2p/p2p-dm.md` / `p2p-app-messages.md` 无冲突。
- development_plan 阶段④（`wiki/product/development_plan.md:49-57`）确认消息为内核能力 + `messages.*` 命令域、聊天应用插件化属 A19/A20 专项——与本插件状态吻合。

### 2.2 manifest 声明

**结论：权限最小化达标；两处声明缺失建议补齐。**

- 权限四项全部有真实消费点：`messages:read/write` ↔ `sdk.messages` 全数据面（`sdk-host.ts:60-91`；权限语义见 `packages/plugin-sdk/src/index.ts:305-306`）；`storage:read/write` ↔ 过滤规则 `sdk.data`（`filter-rules.ts:56-66, 76-78`；桥 dispatcher 强制，`packages/plugin-sdk/src/bridge/client.ts:611`）。未声明多余权限，**最小化达成**。
- `messages:read/write` 为高危确认位（`plugin-sdk/src/index.ts:305`），聊天应用属本职必需；壳层事件面按市场授权清单门控推送（`PluginIframeHost.vue:388-408, 431-458`），声明—授权—推送链条完整。
- category `social`：在合法枚举内（`'ai-assistant'|'social'|'tool'|'game'|'foundation'`，`plugin-sdk/src/index.ts:1405`）。聊天归 social 可接受；若后续把「默认内置基础应用」单列语义，可考虑 `foundation`——建议级。
- 未声明 `requires`：`platforms` 缺省 = 全平台（`plugin-sdk/src/index.ts:1411-1412`），但「移动端壳层导航栈语义不接」是记录在案的 v1 缺口（`communication.md:28`）。插件内虽已有 `isMobileLayout` 分支（`ChatApp.vue:7-24`），声明与能力现状不完全对齐——建议级。
- `package.updateManifestUrl` 为空串（`manifest.json:25`）：内置插件随壳层升级可解释，但与 ai-chat/spark-moments 均填了仓库清单 URL 的惯例不一致——建议级/待核。

### 2.3 数据模型与同步语义

**结论：边界正确（消息数据零越权），但同步语义有系统性弱点，另有一处空间键污染缺陷。**

- 边界：插件不持有任何本应内核管的数据——会话/消息仅内存响应式缓存（`store.ts:141-161`），过滤规则属插件私域（§4.3 明确归插件）。集合命名 `spark-chat:filter-rules` 含插件域段，符合存储键约定（development_plan.md:57 对 spark-example 的同款说明）。**越权持有：无。**
- 同步纪律为「本地同步更新 + fire-and-forget 落内核，静默 catch 不回滚」（`store.ts:11-12` 自述，实现如 `store.ts:621-665` 的 togglePin/toggleMute/clear/deleteConversation）。后果：内核写失败时本地与内核持久分歧——删除会话内核失败，下次水合 merge「保留本地新建」逻辑（`store.ts:187-189`）会把会话静默复活；置顶/免打扰/草稿漂移无提示。**不合理**（U1）。
- `ConversationsSynced` 事件处理硬编码 `hydrateConversations('personal')`（`store.ts:248`），而适配层忽略 spaceKey 实参、恒取桥绑定空间（`sdk-host.ts:66-69`）：组织空间实例收到同步事件时，会把组织空间会话水合进 `'personal'` 桶（脏数据、当前不显示但常驻内存），且本空间的会话列表反而不会刷新。**不合理**（U2）。
- 消息 id 由前端生成（`m${Date.now()}-${seq}`，`store.ts:106-107, 698`）并透传内核落库。SDK 明确认可该等语义口径（`plugin-sdk/src/index.ts:316-319`），故不算违规；但 `seq` 每页面会话复位，多设备同毫秒并发发送存在理论碰撞（内核按 id 幂等去重，碰撞即丢消息）。建议级。
- 撤回 2 分钟窗口：插件本地判定（`store.ts:744-753`、`ChatView.vue:120, 234-237`）只是 UX 层；内核 `message/service.rs:488` 有权威 `RECALL_WINDOW_MS` 校验、入站强制撤回有归属校验（`service.rs:495-498`）。安全上无缺口。

### 2.4 SDK 使用与解耦

**结论：合规，是插件边界纪律的正面样本；仅构建期耦合建议收敛。**

- 运行时只依赖 `@spark/plugin-sdk`（相对路径 `../../packages/plugin-sdk/src`）+ vue/element-plus；全仓 grep 无 `__TAURI__` / `invoke(` / 壳层 `app/src` 任何 import（`plugins/spark-chat/src` 全量）。符合 plugins/README.md「禁止 import 壳层任何模块」的边界约定。
- 宿主 DTO 采用本地同形拷贝而非跨包引用（`host-types.ts:1-18`），类型源头仍是 SDK 的 `PluginConversation/PluginChatMessage`（`host-types.ts:9-15`），方向正确。
- 适配层「等语义直通、无行为加工」纪律（`sdk-host.ts:55-59`）执行到位。
- 擦边项（构建期，非运行时）：`vite.config.ts:9, 22-24` 与 `package.json:8-10` 直接锚定 `../../app/node_modules` 内部路径（含 `@vitejs/plugin-vue` 的 `dist/index.mjs` 深路径）。monorepo 现状可接受，但 app 依赖升级会静默击穿所有插件构建。建议级。

### 2.5 安全面

**结论：渲染侧 XSS 干净；但链接卡片的 URL 未消毒是真实攻击面（对端可控），叠加沙箱无弹窗能力形成「安全与功能双输」。**

- XSS：全仓无 `v-html` / `innerHTML` / `eval` / `new Function`；消息文本、引用块、卡片标题/描述全部走 Vue 插值转义（`MessageBubble.vue:22, 33, 42-43, 57, 72, 87-90`）。消息渲染 XSS：**安全**。
- 链接卡片 URL：`:href="message.link.url"` 无 scheme 校验（`MessageBubble.vue:77-91`），`onLinkClick` 只拦截 `spark-org-invite://`（`MessageBubble.vue:168-180`），`buildLinkPreview` 仅解析域名不校验协议（`store.ts:128-137`）。而 `link` 元数据由**发送方**构造随消息携带（`store.ts:17-20` 自述）——即对端完全可控，可投递 `javascript:` / `data:` URL。当前因沙箱仅 `allow-scripts`（无 `allow-popups`）被浏览器拦截而未引爆，但这是依赖宿主打补丁而非自身设防。**硬伤**（H2）。
- 同一沙箱缺 `allow-popups` 的副作用：正常 http/https 链接卡片同样点不开——§6 链接预览能力在插件版实质失效（见 U3 关联）。
- 权限滥用：未发现；事件/调用面均被壳层按授权清单门控（`PluginIframeHost.vue:344-458`）。
- 隐私：消息明文经桥进入插件（ChatReceived 事件载荷含明文，`PluginIframeHost.vue:385-399` 注）——聊天插件本职所需，属设计内暴露面；插件自身无外发通道（无 `network:fetch` 声明），无泄漏通路。
- 杂项：`ChatView.vue:140, 207` 残留 `console.log`，把会话 id、消息计数打进 webview 控制台——调试残留 + 轻微隐私噪音，建议级。`navigator.clipboard` / Blob 下载在仅 `allow-scripts` 沙箱下的可用性存疑（`FilterSettings.vue:117` 注释断言「Blob 下载在沙箱内可用」未经证实，Chrome 系需 `allow-downloads`）——待核。

### 2.6 明显不合理的设计

此处只列条目，方案见第 4 节：

- **H1（硬伤）**：`friendOf` 桩恒返回 `undefined`（`contacts.ts:13-15`），而消费方以「`undefined` 即已删除」判定（`ChatView.vue:147-153`、`ChatHeader.vue:124-128`）→ 所有单聊 `contactDeleted` 恒真 → 输入框被 `:disabled="... || contactDeleted"` 永久禁用（`ChatView.vue:61-65`）、聊天头恒显示「此人已删除」。桩注释自称「不误判已删除（v1 不禁止发送）」（`contacts.ts:1-7`），与消费方语义恰好相反。**插件版聊天的核心功能（发消息）整体不可用**；且该断裂不在 `communication.md:28` 记录在案的缺口清单内（该清单声称各桩「不影响消息/通讯录数据面等价」）。
- **H2（硬伤）**：链接卡片 URL 无 scheme 白名单（见 2.5）。
- **U1（不合理）**：写路径 fire-and-forget 静默失败，本地缓存可与内核持久分歧且删除类操作会「复活」（见 2.3）。
- **U2（不合理）**：`ConversationsSynced` 硬编码 `'personal'` + 适配层吞 spaceKey → 跨空间桶污染/本空间不刷新（见 2.3）。
- **U3（不合理）**：未读徽标双通道失效——`document.title` 写的是 iframe 内文档标题（用户不可见），`systemApi()` 恒 `undefined`（`store.ts:854-863`、`sdk-host.ts:100-103`）。§7.1 设计的「标题前缀 + 系统徽标」在插件版归零，且未列入缺口清单。
- **U4（不合理）**：应用会话整族为不可达死代码——适配层过滤列表 + `appList` 桩恒 `[]`（`sdk-host.ts:85-89`），使 `store.ts` 的 `appMessages` 桶、`ingestAppMessage`、`mergeAppMessages`、`getAppMessages`、`lastAppSummary`、`sendAppMessageLocal`（`store.ts:484-573`）全部无调用方（仅测试触及 `onChatReceived` 等）；其中 `sendAppMessageLocal` 还整份复刻了内核校验规则（summary ≤200、pluginId 正则、限流 10/60s，`store.ts:521-560`），内核规则演进即漂移。

## 3. 问题清单

### 硬伤

| # | 问题 | 依据 |
|---|---|---|
| H1 | 桩契约与消费方语义相反：全部单聊输入永久禁用、头部恒显「此人已删除」，插件版无法发消息 | `contacts.ts:13-15` × `ChatView.vue:147-153, 64-65` × `ChatHeader.vue:124-128`；桩意图 `contacts.ts:1-7` |
| H2 | 链接卡片 `:href` 渲染对端可控 URL，无 http/https 白名单，`javascript:`/`data:` 可达渲染层（现靠宿主沙箱无 allow-popups 兜底） | `MessageBubble.vue:77-91, 168-180`；`store.ts:17-20, 128-137`；`PluginIframeHost.vue:11` |

### 不合理

| # | 问题 | 依据 |
|---|---|---|
| U1 | 写路径 fire-and-forget + 静默 catch：内核失败无提示、不回滚；水合 merge「保留本地新建」使失败删除静默复活 | `store.ts:11-12, 187-189, 621-665` |
| U2 | `ConversationsSynced` 硬编码 `hydrateConversations('personal')`；适配层忽略 spaceKey 实参 → 组织空间实例污染 `'personal'` 桶且本空间不刷新 | `store.ts:248`；`sdk-host.ts:66-69` |
| U3 | 未读双通道（标题前缀 + 系统徽标）在插件版均失效且未记录在案 | `store.ts:854-863`；`sdk-host.ts:100-103` |
| U4 | 应用会话整族不可达死代码 + 内核校验规则双份拷贝（限流/200 字/pluginId 正则） | `sdk-host.ts:85-89`；`store.ts:484-573`（`sendAppMessageLocal` 无插件内调用方） |

### 建议

| # | 问题 | 依据 |
|---|---|---|
| S1 | 消息 id 前端生成（`m{ts}-{seq}`），多设备同毫秒碰撞会被内核幂等去重丢消息 | `store.ts:106-107, 698`；SDK 口径 `plugin-sdk/src/index.ts:316-319` |
| S2 | `requires.platforms` 未声明（缺省全平台）与「移动端导航栈不接」记录在案缺口不一致 | `manifest.json`；`communication.md:28` |
| S3 | `package.updateManifestUrl` 空串，与其他插件惯例不一致 | `manifest.json:24-27`；对照 ai-chat/spark-moments manifest |
| S4 | 构建链锚定 `../../app/node_modules` 深路径，app 升级静默击穿插件构建 | `vite.config.ts:9, 22-24`；`package.json:8-10` |
| S5 | `console.log` 调试残留（会话 id/消息计数进控制台） | `ChatView.vue:140, 207` |
| S6 | `resetMessagesCache`/`resetFilterRulesCache` 运行态无调用方（仅测试引用），跨账号缓存清理依赖壳层重建 iframe；`store.ts:164-167` 注释仍写壳层语境的「RootGate 登出时调用」 | `store.ts:168-176`；`filter-rules.ts:49-52`；全仓 grep 仅 tests 引用 |
| S7 | 打字机索引键 `${convId}${messageId}` 无分隔符，理论可撞键 | `store.ts:305-307` |
| S8 | category 用 `social` 可考虑内置基础应用语义归 `foundation`（枚举存在） | `manifest.json:8`；`plugin-sdk/src/index.ts:1405` |

## 4. 重设计方案（文档级，不改代码）

### R1（对应 H1）：修复「已删除联系人」判定的桩契约断裂

- **改什么**：`contacts.ts` 桩与 `ChatView.vue`/`ChatHeader.vue` 的消费语义对齐。
- **为什么**：桩承诺「不禁止发送」，消费方却以其返回值 `undefined` 判定「已删除 → 禁发」，组合结果是核心功能不可用，且游离在记录在案的缺口清单之外。
- **怎么改**（两条路线，推荐前者）：
  1. **接 SDK 通讯录只读面**：manifest 增 `contact:read`（SDK 已有最小只读摘要 `PluginFriendSummary`，`plugin-sdk/src/index.ts:385-394`，spark-moments 已持该权限先例），`friendOf` 改为查询 `sdk.contacts` 列表 + `onChanged` 订阅失效缓存。语义与壳层完全对齐，代价是权限多一项（只读、非高危写）。
  2. **过渡保守口径**：v1 不接通讯录时，`contactDeleted` 恒 `false`（头部不显示「已删除」、输入不禁用），并在缺口清单中如实登记「已删除联系人禁发语义暂缓」——与 `contacts.ts` 自述口径一致。
- **验收**：单聊可发消息；删除联系人场景两条路线各自行为符合文案。

### R2（对应 H2 + U3 关联）：链接卡片 URL 消毒与打开通道

- **改什么**：渲染层 scheme 白名单 + 外链打开通道。
- **为什么**：`link.url` 是对端可控输入，当前无任何消毒；同时沙箱无 `allow-popups` 使正当链接也点不开——安全与功能双输。
- **怎么改**：
  1. 在 `buildLinkPreview`/消息水合处统一校验：仅放行 `https?://`；`spark-org-invite://` 走既有拦截分支；其余 scheme 降级为纯文本展示（不出卡片）。
  2. 打开通道不进插件沙箱：经桥新增（或复用既有）壳层系统面 `openExternal(url)`（壳层侧同样做 scheme 白名单后调系统浏览器），插件只发意图不持能力。沙箱保持 `allow-scripts` 单标志不变——不因功能需求放松沙箱。
- **验收**：`javascript:alert(1)` 构造消息在接收端不渲染可点链接；正常 https 链接可经系统浏览器打开。

### R3（对应 U1）：写路径收敛为「内核确认优先」

- **改什么**：store 写方法的成败语义。
- **为什么**：当前「本地先改、内核静默失败」使插件缓存与内核 sled 可持久分歧，且水合 merge 规则会把失败删除复活——数据面等价（A19 验收口径）在失败路径上不成立。
- **怎么改**：
  1. 破坏性/状态类写（deleteConversation、clear、togglePin、toggleMute、setDraft、markRead）改为 `await` 内核确认：失败时回滚本地态并 `ElMessage.error` 提示；乐观更新仅保留在 sendText 这类有 `failed` 终态语义的路径。
  2. 水合 merge 规则改为「内核快照为权威」：水合后以内核列表为准覆盖，本地-only 条目只保留「本地已发但内核尚未确认」（有进行中标记的）条目，而非无条件保留。
  3. 上述纪律写进 `store.ts` 头注，替换现行「静默 catch 不回滚」自述。
- **验收**：断网/内核写失败注入下，删除会话不复活、置顶/免打扰状态与内核一致。

### R4（对应 U2）：空间键单一事实源

- **改什么**：store 的空间分桶与事件路由。
- **为什么**：实例已被桥按空间绑定，适配层又忽略 spaceKey 实参——多桶结构在插件内只剩污染面（`'personal'` 硬编码）。
- **怎么改**：
  1. 插件实例内废弃多空间桶：`ensureSpace` 固定使用 `boundSpaceKey()`；store 对外签名保留 spaceKey 形参但内部断言等于绑定值（不匹配即开发者错误，测试期抛错）。
  2. `ConversationsSynced` 处理改用绑定 key 调 `hydrateConversations`。
  3. 中期可把 spaceKey 形参从 store 公开签名中整体移除（组件全部走 `boundSpaceKey()`），消除「自报空间」概念。
- **验收**：组织空间实例收到 `ConversationsSynced` 后本空间列表正确刷新，无跨空间数据落入 `'personal'` 桶。

### R5（对应 U3）：未读聚合面上移壳层

- **改什么**：未读角标/标题的职责归属。
- **为什么**：iframe 内写 `document.title` 不可见、`systemApi` 恒 undefined——§7.1 双通道在插件版归零；徽标本就是壳层职责（`sdk-host.ts:100-103` 注释也承认），插件内残留半条通道是迁移碎片。
- **怎么改**：
  1. 壳层基于内核会话快照（`messages.*` 命令域已有的会话列表/未读字段）自行聚合未读并维护徽标与标题——不依赖任一聊天插件在场，换插件角标语义不变。
  2. 插件内删除 `watch(totalUnread)` 的 `document.title`/`systemApi` 残留（`store.ts:854-863`），`totalUnread` 计算保留供插件内列表 UI 使用。
  3. 在缺口清单补记迁移期角标行为差异，直至壳层面落地。
- **验收**：启用插件版后系统徽标/标题前缀与旧内置 UI 行为一致。

### R6（对应 U4）：应用会话死代码清算

- **改什么**：`store.ts` 应用消息整族与 `app-conversations.ts` 桩。
- **为什么**：不可达代码 + 内核校验规则双份拷贝是纯负债（漂移风险 + 审阅噪音）。
- **怎么改**：
  1. v1 清算：删除 `appMessages` 桶、`ingestAppMessage`、`mergeAppMessages`、`getAppMessages`、`lastAppSummary`、`sendAppMessageLocal` 及配套限流记账；`HostMessagesApi` 的 `app*` 四桩一并移除，适配层过滤逻辑保留。
  2. 终态按 communication §4.2 把应用会话列表真正迁入聊天插件（届时需 SDK 补 `appList/appMarkRead/appDeleteConversation` 数据面——当前 SDK 的 `listAppMessages` 等只服务「本插件自己的服务号」，不服务「聊天应用代管全部应用会话」场景，属 SDK 面设计缺口，立项时先补 SDK 契约再迁 UI）。
- **验收**：插件内无不可达代码路径；§20 应用消息渲染仍由壳层挂载区承载，行为不变。

## 5. 待核事项

1. **沙箱下 Web 平台能力实测**：仅 `allow-scripts` 的 iframe 中，`navigator.clipboard.writeText`（`ChatView.vue:252`、`FilterSettings.vue:129`）与 Blob `anchor.download`（`FilterSettings.vue:116-125`）在 Tauri WebView2（Windows）/ WKWebView（macOS）下的实际行为；`FilterSettings.vue:117`「沙箱内可用」的注释断言需实测背书。
2. **账号切换的插件实例生命周期**：壳层登出/切换账号时是否保证销毁全部插件 iframe——若是，`resetMessagesCache`/`resetFilterRulesCache` 无运行态调用方不构成跨账号泄漏；若否，则为跨账号消息缓存残留（隐私问题，需升硬伤）。
3. **灰度并行期角标**：插件版与旧内置 UI 并存灰度期间（`builtin-apps.ts` 开关），壳层自身是否仍有独立的未读徽标聚合路径（决定 U3 在用户侧是否可感知）。
4. **`updateManifestUrl` 空串的发行口径**：内置插件是否约定随壳层升级、不走插件自更新通道（若约定如此，S3 降级为无需处理）。
5. **多设备消息 id 碰撞的内核行为**：内核幂等去重对「同 id 不同内容」的处理（丢弃后者 / 拒绝 / 覆盖），决定 S1 的实际危害等级。
6. **category 语义约定**：`foundation` 分类的预期用途文档未在本次引用文档中查到明确定义，S8 需待分类体系文档确认。
