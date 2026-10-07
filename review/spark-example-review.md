# spark-example 评审报告

> 日期：2026-10-07
> 对象：`code/plugins/spark-example`（组织微博 / 插件开发参考样例，0.1.3，已上架应用市场）
> 评审方式：设计 review（不改代码）；依据为插件源码、`code/packages/plugin-sdk`、壳层桥分发器与权威文档。同时对照演化设计稿 `wiki/product/bootstrap-plugins/forum.md` 评估其复用结论是否现实。

## 1. 插件概况

- manifest：`plugins/spark-example/manifest.json` — id `spark-example`，domain `plugin:spark-example`，version `0.1.3`，category `social`，supportedSpaces `["org","personal"]`（manifest.json:10），views = `default`（app）+ `post-card`（message-card），`background: views/background.js`（manifest.json:15），permissions 六项：`storage:read/write, org:read, org:sync, message:app, identity:sign`（manifest.json:16）。
- 形态：iframe 桥插件，`index.ts:35-49` 经 `connectPluginBridge` 握手、SDK 写 `window.__sparkPluginSDK` 后自挂载 `#app`；按 `__sparkPluginView` 分发主视图 / 卡片视图（index.ts:57-62）。`post-card.ts` 为独立 vite 入口的卡片引导。
- 结构：model.ts（纯函数与类型，260 字约束、签名载荷、评论树）、service.ts（SDK 调用集中层，328 行）、ExampleView.vue（857 行主视图）、PostCard.vue（轻量卡片）、background.ts（QuickJS 回声 Bot 教学演示）、tests/ 三个单测文件。
- 数据面：旧通道 `sdk.docs.defineCollection` + `syncStrategy`（service.ts:43-47）：`weibo_org_config`（lww）、`weibo_posts` / `weibo_comments`（append-only）；组织数据带 `orgId` 经 org 快照同步（开发指南 §7 旧通道）。
- 仓库声明：`spark-plugin.json`（category `foundation`，与 manifest.json 的 `social` 不一致，见问题 S3）。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性

**结论：总体一致，是开发指南的基准样例；两处文档与现实脱节（版本、supportedSpaces）。**

- catalog 登记「基础协作与插件开发参考样例，已上架应用市场」（`docs/product/plugins/catalog.md:60`）——与 manifest description（manifest.json:7）一致；但 catalog 标「0.1.0 预发布」而实际已 0.1.3 上架，登记过期（问题 S1）。
- catalog 里程碑一「论坛/讨论板——计划（可由 spark-example 演化）」（catalog.md:23）——演化设计稿 forum.md 存在且以本插件 0.1.3 源码为基线（forum.md:5），链路完整。
- 开发指南 §3 目录结构、§4 manifest 示例、§6 集合声明模式均以本插件为范例（`docs/dev/plugin-development-guide.md:35-50, 82-106, 147`）——实现与文档逐点吻合（入口契约 index.ts、ensureCollectionsDeclared service.ts:105-112）。
- 指南 §4 示例 manifest 写 `supportedSpaces: ["org"]`（plugin-development-guide.md:91），实际 manifest 为 `["org","personal"]`（manifest.json:10）——指南自身的示例与实物不一致（问题 S2 的一部分）。
- 指南 §8「权限控制在业务层实现」——符合：`canPublishPost`（model.ts:59-61）+ service 层硬校验（service.ts:241-243）；§8「先签名再写入」——符合（service.ts:254-258）。

### 2.2 manifest 声明与权限最小化

**结论：权限最小化达标（六项均有真实消费点）；supportedSpaces 多声明 personal 是唯一实质性过度声明。**

- 六项权限消费点齐备：storage ↔ sdk.docs 读写（service.ts）；org:read ↔ `listMineOrganizations`、org:sync ↔ `syncOrganizationData`（ExampleView.vue:372）；identity:sign ↔ 发帖签名（service.ts:140-151）；message:app ↔ 双路径通知（service.ts:176-238）。其中 storage:read/write 与 org:read 属基础权限、恒授予（`app/src-tauri/src/market/permissions.rs:49-55`），声明冗余但与指南 §4 示例口径一致，不算缺陷。
- `supportedSpaces: ["org","personal"]`：业务完全是组织域（组织选择器 + orgId 数据，ExampleView.vue:35-46），个人空间容器没有对应语义——与 moments.md 红线「信息流不跨容器混排」（`wiki/product/moments.md:33`）相悖；forum.md 演化稿已计划收敛为 `["org"]`（forum.md:107, 147）。**不合理**（U1）。
- `background` 回声 Bot（background.ts:33-38）是纯教学演示，与「组织微博」产品语义无关；且 `background` 字段未出现在开发指南 §4 的字段说明中（plugin-development-guide.md:108-115 只列 supportedSpaces/category/requires/window/views/permissions/sdkVersion）。教学意图与产品形态混杂（U2，轻）。
- manifest.json `category: "social"`（manifest.json:8）与 spark-plugin.json `category: "foundation"`（spark-plugin.json:5）不一致——两份声明文件分叉（S3）。

### 2.3 数据模型（集合命名 / 存储键 / 同步语义）

**结论：weibo_* 沿用与「不兼容升级」口径已如实文档化；同步策略选型与理由规范。**

- 集合命名：`weibo_org_config / weibo_posts / weibo_comments`（service.ts:28-32）。头注明确说明：沿用 weibo_* 只是减少 churn，存储键含插件域段（`doc:<domain>:<collection>:<id>`），域已从 weibo-core 更名为 spark-example，属**不兼容升级、旧数据不迁移**，且注明「正式版本若再更名/改域必须提供迁移或兼容层」（model.ts:7-11）；ExampleView.vue:6-7 同步注明。**现状如实文档化**，口径诚实。
- 跨版本兼容纪律「只加可选字段」（model.ts:12-14，`WeiboPost.signature?` model.ts:40-41）——可作为插件演进范式。
- 同步语义：配置型 lww / 内容型 append-only 的选型理由写在 WEIBO_COLLECTION_SCHEMAS 注释（service.ts:34-47），与指南 §6 策略语义一致；通知去重台账用 localStorage 并论证「消息本地生成本地消费，去重只需本机状态」（service.ts:62-69）——论证正确。
- 文档 id `post_<ts>_<rand>`（service.ts:58-60）符合指南 §8「全局唯一且可重建」。
- 弱点：`loadPosts`/`loadComments` 硬上限 500/2000 无分页（service.ts:309-327），示例规模可接受（S4）。
- 惯例漂移：新数据 API 要求集合前缀 == 插件 id（spark-moments model.ts:11 注明「内核强制」），旧 docs 通道无此约束，weibo_* 不带域前缀——旧通道下合法，但作为「参考样例」未提示两套命名惯例的差异（S5）。

### 2.4 SDK 使用与解耦

**结论：合规，是边界纪律的正面样本。**

- SDK 调用集中 service 层、视图不直接碰 sdk.docs（service.ts:4-6 自述并执行）；视图仅调 runtime/messages 属记录在案的例外（service.ts:9）。
- 依赖只有 SDK 包相对路径 + vue/element-plus（index.ts:16-23），无壳层 import；符合指南 §1「边界双向收敛」（plugin-development-guide.md:12）。
- 卡片 data 只放引用 `{postId, orgId}`、正文经 docs 查询（service.ts:166-169，post-card.ts:36）——符合「消息本地落库不更新、数据会演进」的纪律。
- 签名降级、消息限流降级、localStorage 降级均有 try/catch 不阻断主流程（service.ts:144-150, 191-194, 76-97），与指南 §8 降级口径一致。
- background.ts 零依赖、纯脚本 eval 约束（background.ts:8-12）符合 QuickJS 后台形态。

### 2.5 安全面（XSS / 消息卡片注入）

**结论：干净；验签实现正确且对剩余缺口诚实标注。**

- 全插件无 `v-html` / `innerHTML` / `eval`（grep 全仓无命中）；帖子/评论/作者字段全部 Vue 插值转义（ExampleView.vue:106-109、PostCard.vue:24-27）。XSS：**安全**。
- 消息卡片注入：cardData 仅 `{postId}`（post-card.ts:36），无 HTML 载体；卡片能力面按 view 裁剪为只读 + 免权限验签（PostCard.vue:4-8）；回调 `triggerCardAction` 经壳层归属校验路由（PostCard.vue:111-115）。**安全**。
- 验签为「重算后比对」而非回放随帖 payload（service.ts:280-291），载荷绑定 orgId+postId+作者+内容哈希四元组（model.ts:94-103），防剪贴重放与作者字段替换——实现正确。
- 诚实标注的剩余缺口：未校验 `signature.publicKey` 与 `authorRootId` 的绑定（service.ts:275-278）。对演示插件可接受，但该缺口必须在演化产物中补齐或继续显著标注（见 §4 与问题 S6）。

## 3. 问题清单

**硬伤**：无阻断性硬伤。

**不合理**：

- U1｜`supportedSpaces` 含 `personal` 与组织微博定位不符（manifest.json:10；对照 moments.md:33 红线与指南示例 plugin-development-guide.md:91）。个人空间实例语义模糊，也是 moments/example 边界上唯一的模糊点。
- U2｜QuickJS 回声 Bot 属教学演示却随产品形态分发（manifest.json:15，background.ts:33-38），forum.md 已明确论坛不继承（forum.md:119, 165）——作为「参考样例」可解释，但应在文档注明其为教学件而非业务能力。

**建议**：

- S1｜catalog.md:60 版本/状态过期（「0.1.0 预发布」 vs 实际 0.1.3 已上架）。
- S2｜指南 §4 示例 manifest 与实际不一致（supportedSpaces），且 §4 未文档化 `background`、`chrome` 字段（对照 moments manifest.json:15-18 使用的 `chrome.hostTitleBar`，SDK 类型已有定义 `packages/plugin-sdk/src/index.ts:1451-1453`）。
- S3｜manifest.json（social）与 spark-plugin.json（foundation）category 分叉。
- S4｜时间线/评论硬上限 500/2000 无分页（service.ts:313, 323）。
- S5｜样例未提示旧 docs 通道与新数据 API 的集合命名惯例差异（weibo_* 无域前缀 vs 新 API 强制 `插件id:` 前缀）。
- S6｜验签缺口（公钥未绑定作者域身份，service.ts:275-278）若在演化插件中照搬为生产语义，需补「publicKey ∈ 作者域身份集」校验。

## 4. 重设计方案

本插件无需要整体重设计的结构性缺陷；以下为文档级的定向修正方案。

1. **supportedSpaces 收敛**：改为 `["org"]`，同步修订指南 §4 示例使二者一致。个人空间入口自然消失，无需数据迁移（数据本就按 orgId 归属组织域）。
2. **双声明文件归一**：以包内 manifest.json 为唯一事实源，spark-plugin.json 的 category/permissions 由构建脚本从 manifest 生成（或至少加一致性校验），消除 S3 类分叉。
3. **教学件标注**：在 manifest description 或插件 README 明示「background 回声 Bot 为后台运行时教学演示」；中期可把回声 Bot 拆为独立的 `spark-example-background` 教学插件，主样例回归纯组织微博。
4. **验签补强（演化方向）**：生产级插件应在「重算比对 + 密码学验签」之外补一步公钥归属校验（查询域身份目录）；内核/SDK 尚无该 API 前，沿用诚实标注即可，但论坛等演化产物的验收标准应把「签名=作者本人」列为依赖项。
5. **forum.md 演化现实性评估（对照源码逐项核验）**：
   - §5「可直接复用」清单与源码核对全部属实：`buildPostSignPayload`（model.ts:101）、`verifyPostSignature`（service.ts:280）、`ensureCollectionsDeclared`（service.ts:105）、`notifyNewPost`/`notifyTimelinePosts` 双路径 + localStorage 台账 + 限流中止（service.ts:176-238）、`buildCommentThread` 两级树（model.ts:117-139）、`canPublishPost`（model.ts:59）、`WEIBO_MAX_TEXT_LENGTH`（model.ts:17）、iframe 桥分发（index.ts:57-62）、卡片独立 bundle（post-card.ts）——引用准确。
   - §5「需改造」项工作量评估如实：权限反转是 service 层一处校验的反转 + 板块配置字段；三层数据结构与 20000 字长文意味着**实质是以 example 为模板新写插件**（新域 `plugin:spark-forum`、新集合 `forum_*`、明确不迁移，forum.md:40, 104），而非原地演化——这一定性 forum.md 自身已承认，评估诚实。
   - 结论：**演化方案现实**。MVP 全部落在已生效能力面内（六项权限均已生效，权限模型见 permissions.rs:49-82），跨插件契约等未落地依赖全部按降级形态设计（forum.md:117-118, 207）。两个需在演化时收紧的点：① 验签缺口（S6）不应带进生产语义；② 20KB 主题帖写入 append-only 集合的单文档尺寸上限未见论证（待核）。

## 5. 待核事项

1. 壳层 message-card 视图能力裁剪是否确切放行 `docs.query`（PostCard.vue:88-92 用 query 计评论数，注释称允许 docs.get/query）——需对照桥 dispatcher 的 view 裁剪表核实。
2. catalog 版本号是否由发布流程自动回填，还是手工维护（决定 S1 的修法）。
3. 论坛 20000 字主题帖 + append-only 链式存证的单文档/集合尺寸上限（forum.md §3）在旧 docs 通道是否有内核限制。
4. 回声 Bot 背景脚本在市场分发包中的审核口径（教学代码是否应随上架包分发）。
