# 插件体系设计

> 内核不包含任何业务逻辑，所有业务功能均以插件形式存在（消息、通讯录等内置系统功能除外）。本文档描述插件的终局形态：加载隔离、包形态、UI 集成点、应用会话、SDK、权限、分发与信任，并诚实标注"现行为 vs 设计目标"的差距。开发操作细节见 [插件开发指南](plugin_development)。

## 核心定位

- 插件是所有业务功能的载体，运行在**个人空间或组织空间**两种容器之内（个人空间与组织是并列的顶层容器），通过标准化 SDK 调用底层能力；
- 插件按容器隔离运行；同一插件在个人空间与不同组织中是相互独立的实例，插件只能读写自身域的数据，无法访问其他插件、其他容器的数据；
- 默认策略：每个空间内的插件数据通过**声明式 API（`declareCollection`）**显式声明同步属性（`scope`/`accounts`/`devices`），不再靠 payload 里有无 `orgId` 自动推导；**个人空间插件数据**在多台个人设备间全量同步；权威说明见 [插件数据 API](plugin-data-api)；
- 插件分发不经过任何中心审核：**开源仓库即插件身份**，市场只是广播索引，信任由仓库声明文件锚定（见「分发与信任」）。

## 终局形态总览

一句话：**去中心化版的"飞书网页应用"平台**——iframe 沙箱 + 编译产物包 + 开源仓库自认证 + 消息卡片级 UI 集成。六块设计：

1. **加载与隔离**：插件视图运行在独立 origin 的 iframe 中，SDK 经 postMessage 桥异步调用；
2. **包形态**：编译产物（ESM 单 bundle + manifest.json + 静态资源），框架自包含、不强制 Vue；
3. **UI 集成点**：`app` 主视图 + `message-card` 消息卡片 + 声明式摘要（资料卡等壳层页面）；
4. **应用会话**：插件即会话（服务号模型），应用消息由本机插件实例本地生成；
5. **权限**：伞权限按容器分解（`member:read` = `member:read:org` + `member:read:personal`），内核中间件逐调用校验；
6. **分发与信任**：插件 id = 开源仓库地址，仓库声明文件为信任锚点，市场为广播索引。

## 加载与隔离（iframe 沙箱）

- 插件视图运行在 iframe 中，**origin 与壳层不同**（自定义 scheme 或独立端口）。跨 origin 带来两个收益：浏览器站点隔离在支持的平台（WebView2、新版 WebKit）会把插件 iframe 放进独立进程（OOPIF），插件卡死时壳层仍存活；localStorage/IndexedDB 按 origin 天然隔离。
- **壳层分配挂载区域**：插件只能在壳层给定的矩形内渲染，覆盖层（全屏预览、全局模态）一律经 SDK 请壳层代理，防止插件伪装系统 UI。
- CSP 禁止远程 `script-src`：插件所有依赖必须打进 bundle，不允许运行时从 CDN 拉取任何代码。
- 已知边界：Android WebView 与 Linux WebKitGTK 拿不到 OOPIF，插件卡主线程时壳层一起冻结，靠熔断与壳层可恢复性兜底（见下）。

### 熔断与治理

- **心跳 watchdog**：壳层经桥定期 ping，超时未响应标记"无响应"，用户可一键关闭该实例（已落地，`plugin-watchdog.ts`）；
- **异常上报桥**：插件侧捕获 `onerror`/`unhandledrejection` 经桥 `runtime-error` 事件上行；现行为仅展示计数、**不参与 auto-disable**（防恶意插件自报错误自我 DoS）；加载 ready 握手超时按一次异常计（计入崩溃环）；
- **崩溃环自动停用**：连续异常达到阈值（ready 前错误窗口计数 / 反复无响应），自动停用该容器内的实例，入口置灰并提示，用户/管理员可手动重新启用（已落地，`plugin-disabled.ts`）；
- **壳层可恢复**：UI 是无状态壳，会话/草稿/消息均在内核持久化，即使渲染进程整体被杀，重启损失接近零。

## 后台运行时（QuickJS 沙箱）

> 已落地（ai-chat 已迁移，后台 iframe 视图/presence/长轮询中继已删除）：内核 runtime（`core/src/plugin/` + `kernel/plugin_ops.rs`）、壳层编排（`app/src-tauri/src/plugin_runtime.rs`：manifest `background` 入口解析复用 `plugin_src` fail-closed 管线；启动/启用禁用/卸载/登录后对账）。参考实现：spark-example 回声 Bot、ai-chat `background.ts`。

插件的常驻逻辑（bot 消息监听、定时任务、长连接）**不依赖任何 UI 视图**，由内核承载：

- **一插件一线程一实例**：内核为每个启用后台的插件拉起专用 OS 线程，内含独立 QuickJS 实例（rquickjs，纯 C 嵌入，二进制增量约 1~2MB——选型时排除了 deno_core/V8：40~60MB 增量违背内核小巧原则）；
- **边界原则**：内核不认识 AI/CLI 等任何具体业务，只提供「运行插件代码 + 白名单能力」的抽象，JS 引擎对内核而言是通用基础设施（地位等同网络栈）；
- **熔断三件套**（引擎级能力）：堆上限 64MB、栈上限 1MB、单次回调 5s 超时经 interrupt handler 强制中断；停机请求同走 interrupt handler，JS 死循环中的线程也可退出；
- **崩溃隔离**：脚本异常/超时只终止本插件线程，按启动世代号自注销（崩溃线程不会误删同名插件的新一轮启动句柄）；崩溃重启的退避策略待 supervisor 完善；
- **事件模型**：内核 → 插件为 mpsc 事件入队（会话消息 / 异步能力结果 / 宿主查询）；插件 → 内核为同步 host 调用（`__spark_host_call` 分发 capability）；长时能力（sys.exec/fetch）启动即返、结果经事件队列回流兑现 JS Promise；
- **bot 消息路由**：归属判定取会话落库的权威 `peerId`（`bot:{pluginId}:{botId}` 前缀），发送者即 bot 本人的消息不回投（防 echo 自激）；两条到达路径——本机发送在 `message_send_text` 显式 dispatch（该路径不发广播），多设备回同步 echo 由路由任务订阅 ChatReceived 广播转发；
- **bot 在线状态的权威来源** = 后台运行时是否存活（`plugin-background-running` 命令）；
- **能力安全**：`message.reply` 的 bot 身份由会话权威 `peer_root_id` 推导（插件不可伪造），且强制会话归属校验（`bot:{pluginId}:` 前缀），等价于桥层的 `assertOwnsContact`；docs 能力的域恒为插件自身域（唯一兼容口：`plugin:{pluginId}` 根域——壳层 UI 桥历史数据面——可读写；空间根域、他插件域、组织域一律拒绝。ai-chat 曾享有的 `ai_chat_bots` 空间根域只读白名单已于 2026-10-10 退役：存量文档由内核一次性迁移器在插件后台启动前搬入插件自身域并删除旧档，见 `core/src/plugin/host_env/docs.rs` LEGACY_DOC_MIGRATIONS）；
- **宿主反向查询**：`plugin_host_query`（2s 超时）→ 插件 `spark.onQuery(kind, fn)`，用于删除联系人守卫等「问插件」场景。

**后台 JS API**（`PRELUDE` 注入，`spark-example/background.ts` 与 `ai-chat/background.ts` 为参考）：`spark.onMessage` / `spark.onQuery` / `spark.reply` / `spark.replyStream{Start,Chunk,End}`（流式回复） / `spark.ensureBot` / `spark.log` / `spark.docs.{get,put,delete,query,defineCollection}` / `spark.sys.{exec,fetch}`（Promise）+ `spark.sys.{execStream,fetchStream}`（流式变体，逐块经事件回流）/ **`spark.feed.{deliver,pull,onReceive}`**（社交定向投递，与 iframe 侧 `sdk.feed` 同构；权限映射 `feed.deliver→feed:deliver`、出站 topic 前缀校验、onReceive 经 FeedReceived 按 topic 前缀过滤派发，见 [social-feed](social-feed) S9），`console.*` 映射宿主日志。

**脚本约束**：宿主直接 eval 脚本，**无模块解析**——后台入口必须是零依赖纯脚本（vite lib 模式多入口会把共享代码切 chunk，后台入口不得 import 任何运行时模块；`import type` 可用）。

**与 iframe 视图的关系**：UI 视图（app 主视图、消息卡片）仍走 iframe + postMessage 桥，不变；后台运行时只承载无界面逻辑。同一插件的两侧经内核数据（会话/消息/联系人/docs）天然一致。SDK 的 `messages.waitForMessage`（长轮询）已随迁移下线。

## 包形态

`.spkg` 容器格式不变（JSON + 逐文件 sha256 + base64），内容约定：

```
manifest.json          ← 唯一事实源（含全部文件哈希）
views/main.js          ← 主视图 bundle（ESM 单文件）
views/card-task.js     ← 消息卡片视图（可选）
assets/icon.svg        ← 静态资源
```

- **manifest.json** 为声明式 JSON（不再是 TS）：`id`（= 开源仓库地址，见「分发与信任」）/ `name` / `version` / `description` / `supportedSpaces` / `category` / `requires`（可选，如 `platforms` 平台约束）/ `permissions`（按 view 声明）/ `views` / `sdkVersion` / `minHostVersion`；
- **bundle 为 ESM 单文件**，导出 `definePlugin({ setup(ctx) { return { mount(el), unmount() } } })`；壳层握手后交付挂载点与 SDK 客户端，控制挂载/卸载生命周期。多视图插件（主视图 + 消息卡片视图）为**入口 bundle + 共享 chunks**（如 `views/main.js` + `views/post-card.js` + `chunks/*.js`，共享框架代码自动切 chunk 随包分发）；
- **现行为 vs 设计目标（视图加载）**：设计目标是壳层按 view 直载 `views/<viewId>.js`；当前壳层固定加载 `views/main.js`，视图分发在插件入口内完成（按宿主注入的 `__sparkPluginView` 动态 import 对应视图 bundle）——这是现实约束下的 workaround，按 view 直载是后续演进方向（spark-example 的 post-card.js 已按直载形态独立产出）；
- **框架自包含**：框架运行时打进插件自己的 bundle，插件间版本互不干扰；官方提供 Vue 组件库（可选）保证视觉一致，CSS 天然隔离无需 shadow DOM；插件负责适配壳层主题（明暗色经 ctx 注入，变更走事件）；
- 市场侧设体积上限（建议 5MB）。

## UI 集成点

插件在 manifest 的 `views` 数组登记槽位渲染件，第一版三种集成点：

| 集成点 | 形态 | 说明 |
| --- | --- | --- |
| `app` 主视图 | 全页 iframe | 插件的主场，唯一复杂界面 |
| `message-card` 消息卡片 | 聊天内限定区域 iframe | 插件消息类型的渲染件；高度经桥申请、壳层封顶；能力面按 view 裁剪（无网络、无签名） |
| 声明式摘要 | 壳层原生渲染 | 资料卡等壳层页面只接受数据与"摘要 + 跳转"，不接受插件 UI；仅显示查看方已启用插件的内容，超量折叠 |

原则：**执行代码只在插件自己的 iframe 里跑；壳层页面只收数据，不收插件 UI。** 壳的系统设置不开放注入，插件设置入口放在应用列表/插件详情页（settings 槽位后续开放）。

## 应用会话（服务号模型）

- **插件即会话**：每个已启用的插件在消息列表拥有应用会话（`app:{pluginId}`，按空间隔离），头像=插件图标，消息带"应用消息"标识，未读数正常聚合；
- **本地生成**：插件数据已经同步链路在本机，应用消息由本机插件实例从本机数据算出并写入本机会话，零网络开销、离线可生成；无中心 bot 服务器；
- **双向**：应用→用户为通知/卡片（卡片按钮点击经桥回调插件，已落地）；用户→应用可发文本指令，经事件桥路由给插件（**未实现**：当前输入区禁用「应用会话不支持回复」，待专项）；
- **消息自描述（协议级约定）**：每条应用消息/卡片**必须携带纯文本摘要字段**。装了插件富渲染；没装插件时壳层原生渲染摘要 + "安装插件查看完整内容"。组织公告等场景因此全员可达——数据经 org 同步到达所有成员设备，可达性不依赖成员是否安装插件代码；
- **骚扰治理**：不启用就没有会话；发消息是独立权限 `message:app`；壳层限流（超限丢弃并计入熔断）；用户可免打扰/屏蔽单个应用会话；
- 隐私红线：插件**不可读人际会话**，只能读写自己的应用会话——桥协议层面就不提供该接口。

## 统一 SDK

插件仅能通过 SDK 调用系统能力。iframe 形态下 SDK 为 **postMessage 双向 RPC 桥**：call/response + 事件订阅，握手时协商协议版本（manifest `sdkVersion`，不兼容拒绝加载）。开发者使用 npm 包 `@spark/plugin-sdk`（含类型），打包进 bundle。

| SDK 模块 | 核心接口 | 当前实现 |
| --- | --- | --- |
| 存储模块 | 集合声明 + 文档 CRUD + blob + 订阅变更；权威说明见 [插件数据 API](plugin-data-api) | ✅ `sdk.docs`（旧通道，defineCollection + syncStrategy）已实现；声明式 `spark.data.*`（declareCollection/save/delete/get/query/saveBlob/readBlob/onChange）**personal scope 已落地**（QuickJS host + iframe 桥双通路，2026-08-10），org 轴随 orgsync O2 启用后将取代旧通道（[组织数据同步](../sync/org-data-sync)） |
| 身份模块 | 当前域身份、`sign()`、`verify()` | ✅ `sdk.identity`（sign 高级权限；verify 纯函数免权限） |
| 存证模块 | 链头哈希、校验记录、导出存证包 | ⚠️ `sdk.evidence`（headHash/verify 已开放；导出包未实现） |
| 网络模块 | 广播消息、网络状态（含副本进度 m/n） | ✅ `sdk.p2p`（start/stop/broadcast，broadcast 高级权限） |
| 运行时模块 | 根身份状态、我的空间列表、主动同步 | ✅ `sdk.runtime`（listMineOrganizations 等；`sdk.space` 上下文已实现（type/id/orgId，见 [空间与插件](spaces-and-plugins) 9.2）） |
| 事件模块 | 订阅/取消订阅系统事件 | ✅ `sdk.events`（subscribe/unsubscribe，桥事件通道已落地） |
| 消息模块 | 应用会话读写、卡片交互回调 | ✅ `sdk.messages`（sendAppMessage/listAppMessages/markRead/onCardAction + 卡片侧 triggerCardAction/requestCardHeight；`message:app` 高级权限，内核限流 10 条/60s） |
| 系统代理模块 | 内核代理执行外部命令 / HTTP 请求（含流式） | ✅ `sdk.sys`（exec/fetch 整包 + fetchStream 流式——iframe 桥通路，五层管道见 [插件流式输出管道](plugin-streaming)；`system:exec` / `network:fetch` 高危权限，desktop 限定；QuickJS 后台侧整包与流式均已实现：`spark.sys.exec/fetch` + `spark.sys.execStream/fetchStream`，见 `core/src/plugin/runtime_data_hooks.rs`） |
| 社交投递模块 | 定向投递、订阅收件、补读收件箱 | ✅ `sdk.feed`（deliver/onReceive/pull；`feed:deliver` 高级权限，内核限流 10 次/60s；接收侧 onReceive/pull 免权限）——权威设计见 [social-feed](social-feed) |
| 通讯录只读模块 | 读通讯录（朋友/分组/标签） | ✅ `sdk.contacts`（listFriends/listGroups/listTags；映射 `contact:read` 高级权限，使用时询问）——为朋友圈「谁可以看」选择器等服务 |

安全说明：`sign()` 使用域身份私钥，由内核从根种子即时派生，**永不离开内核**；插件与渲染层拿不到任何私钥。跨节点验签时把 `publicKey` 与 `signature` 随业务数据一起存储/同步，其他成员用 `verify()` 校验。

## 权限模型

- **声明**：manifest 统一声明、按 view 分列。权限为**伞权限按容器分解**：`member:read` ≡ `member:read:org` + `member:read:personal`。声明伞权限表示两种容器都需要；只声明带后缀的细分权限则仅在对应容器生效。授权 UI 按当前容器过滤呈现（伞权限显示为当前容器对应文案）。
- **授权人**：个人空间=用户本人；组织空间=管理员在启用时代表组织授权，成员安装时如实展示组织已授权项。
- **运行时强制**：内核中间件逐调用校验。SDK 调用经桥到达时携带来自 iframe origin 绑定的身份三元组（插件 id + view type + spaceId），按「已授权 ∩ view 裁剪 ∩ 当前空间」三重过滤。
- **使用时再询问**：仅 `identity:sign` 与 `contact:read` 两项高危权限首次使用时弹确认，名单刻意保持短。
- **限流与熔断**：`message:app`、`network:broadcast` 带速率上限，超限丢弃并计入熔断计数。
- **权限变更**：插件升级新增权限时升级挂起，待授权人确认后生效。
- **权限回收**：用户/管理员可随时停用；停用即关闭桥，数据保留。

当前权限表（持续扩充）：

| 权限 | 级别 | 能力 |
| --- | --- | --- |
| `storage:read` / `storage:write` | 基础 | 自身域数据读写 |
| `org:read` / `proof:verify` / `identity:verify` | 基础 | 读组织列表、存证核验、验签 |
| `org:sync` | 高级 | 主动同步 |
| `network:broadcast` | 高级 + 限流 | 广播 |
| `message:app` | 高级 + 限流 | 应用会话读写、卡片回调 |
| `feed:deliver` | 高级 + 限流 | 社交定向投递（sdk.feed.deliver / spark.feed.deliver），内核限流 10 次/60s |
| `identity:sign` | 高级 + 使用时询问 | 域身份签名 |
| `contact:read` | 高级 + 使用时询问 | 读通讯录（sdk.contacts.listFriends/listGroups/listTags） |
| `system:exec` | 高级 | 内核代理执行外部命令（`sys.exec`，desktop 限定） |
| `network:fetch` | 高级 | 内核代理 HTTP 出站（`sys.fetch` / `sys.fetchStream` 流式共用此权限位） |

## 分发与信任

设计：协议无中心节点，发送侧无集中过滤位置；以 PoW 抬高洪泛成本，内容判断与过滤在接收侧本地执行。

### 开源仓库即插件身份

- **插件 id = 规范化开源仓库地址**（支持 GitHub / GitLab / Gitee 前缀），全局唯一、人类可读、点开即可审代码；抢注概念消失（URL 无法抢注）。显示名只是提示。
- **monorepo 支持（一个仓库多个插件）**：id 可带子路径，形如 `github.com/owner/repo/<子目录>`。单插件仓库 id 到仓库根；多插件仓库每个插件一个子目录，各放各的 `spark-plugin.json`；release tag 按插件加前缀（`<插件名>-v0.2.0`）、发布资产按插件命名（全仓库共享唯一的 "latest" 指针，资产 URL 一律用 `/releases/download/<tag>/<asset>` 固定形式）。注意：**信任根是整个仓库的写权限**——同仓库任何插件发布新版，都代表信任该仓库的全体维护者，多人协作时需意识到这一点。
- **仓库访问控制即签名密钥**：谁能推代码、发 release，谁就能签发这个插件——托管平台的账号体系（2FA、org 角色）就是密钥管理基础设施，开发者无需自行保管签名私钥。
- **升级信任 = 仓库连续性**：同一仓库发布的新 release 即被信任，替代密钥钉住（TOFU）。
- 可选增强层：官方插件与高价值插件可额外挂 Ed25519 签名（现有 `.spkg` 签名链保留），不作为生态门槛。

### 仓库声明文件（信任锚点之一）

仓库根目录及 release 资产中放置 `spark-plugin.json`：插件 id（**必须等于本仓库地址**）、名称、图标、简介、分类、版本、release 资产命名规则、权限声明、镜像地址（可选多个，应对单平台不可达/被封）。

验证逻辑（展示前必过）：

1. 从广播索引拿到 id（仓库地址）；
2. 经可达路径（直连或镜像中转）**从该仓库**取到声明文件（KB 级，优先 release 资产；整包下载留到安装时）；
3. 声明文件中的 id 与仓库地址一致 → 验证通过。

注意：包内 manifest 是自证的，不能单独作为验证依据——恶意广播者可以打一个写着别人仓库地址的包。真正的锚是**内容来自 id 指向的仓库**：只有仓库写权限持有者才能放置声明文件与 release 资产。

### 市场 = 广播索引

- 开发者向 Spark 网络广播声明（独立 topic `spark/plugin-announce/1.0.0`），内容含 id（仓库地址）、名称、图标（≤20KB base64）、简介、分类、最新版本、release 地址、时间戳、PoW；
- 客户端本地维护索引并缓存摘要，**市场页从本地索引即时渲染**，与 GitHub 可达性解耦；
- **索引是提示层，不可信也不需要可信**：展示与安装前客户端按上面的验证逻辑核查仓库声明文件，不一致即拒。

### 镜像中转（不可信，仅作通路）

- raw 文件与 release 资产可经公共代理（gh-proxy 系）或 jsDelivr（按 tag 取仓库文件）获取；不依赖 GitHub 网页 HTML——机器可读信息全部走 raw 与 release 资产；
- **镜像不可信，兜底三层**：包哈希必验；重要文件可走两个独立镜像交叉比对，不一致即拒；官方/高价值插件挂 Ed25519 签名时，镜像最坏导致"下不到"，不能导致"下到假"；
- 最稳的镜像是**原生多托管**：声明文件支持列多个镜像地址（GitHub / Gitee / GitLab），国内插件可直接托管 Gitee，无需中转。

### 垃圾洪泛防线（五层）

1. **信道卫生**：gossipsub peer scoring + 中继前廉价校验（结构/签名/PoW/TTL）+ 逐 peer 限流（复用 dm §19 限流模式）；转发无效消息的对等节点扣分断连，洪水最多传一跳；
2. **单条成本**：每条声明附 hashcash 式 PoW（中档手机秒级），洪泛成本线性放大；续期重算；
3. **relay 资历制（greylisting）**：新接入 peer 的声明**只收不转**，连续在线且行为正常、熬过资历期（数天）后才获得转发权。诚实开发者的代价只是首发传播慢几小时（插件发布非时效敏感）；spammer 则须为每个 Sybil 养号数日才能灌一次，即发即走式洪泛被根除；
4. **懒惰核查 + 验证门槛**：仓库侧的拉取校验**不在转发时做**（防中继节点成为请求放大器、防地区可达性差异阻断传播），而在消费侧后台逐个核查；**只有验证通过的条目才进入市场视图**，验证暂时不可完成的（仓库不可达、内容对不上）不展示。垃圾无注意力收益，spam 的经济动机归零，剩余 DoS 动机被前三层压制在极低速率。核查顺带以仓库自声明信息校正名称图标；
5. **本地节制**：声明 TTL 30 天（开发者定期重新广播续期，死插件自然淡出）；本地索引限量 + LRU；单 id 只留最新有效一条。

### 演进方向：聚合器（pull 模型）

push 的宿命是垃圾送达所有人；pull 模型里没人问的垃圾哪儿也去不了。后续可演进为"聚合器"形态：网关/志愿者/官方节点收集声明并提供列表，用户自选信任的聚合器（类似选 RSS 源）——这是注意力层的可插拔选择而非信任层中心化（验证锚仍是仓库），探索页枚举由聚合器喂养后，广播通道本身可以退役。第一版不做。

### 市场展示与排序

- **默认视图 = 收录层**：官方收录 + 组织白名单 + 联系人使用信号（web-of-trust）；
- **"探索"页 = 已验证的全网广播**：**随机排序 + 刷新按钮**（每次刷新洗牌，无稳定位置即无可抢位置）；搜索框始终精确直达，随机只影响浏览；
- 举报降权只作用于排序层，不影响可达性；
- **网络差降级**：如实显示仓库地址与包哈希，用户自行访问下载，支持手动导入 `.spkg` 侧载（显示哈希供核对）。

### 组织内分发（路线图）

管理员设备上的插件包可随 org 同步链路传播给成员，离线社区也能铺开插件——"一键安装"不依赖外网。

### 迁移路径（三步，不推倒重来）

1. **发布前**：统一项目方密钥对、更新内置公钥（遗留决策点）；
2. manifest 增加开发者签名字段（可选层），客户端同时认项目方密钥（官方插件）与仓库锚定（第三方）；
3. 市场切换为广播索引形态，仓库锚定验证、TTL、镜像中转生效。

> 现状：第 2、3 步已落地——市场已切换为「仓库锚定 + 广播索引」形态（仓库锚定安装、广播发布声明、懒惰核查、侧载均已可用，见「现行为 vs 设计目标」），官方签名链作为增强层并行保留；第 1 步（密钥对统一）仍为遗留决策点。

### 平台限制

iOS 受 App Store 2.5.2 限制，市场动态加载插件降级为"官方审核后随版本内置"；Android/桌面不受影响。

## 打包与签名（现有实现）

- 插件包 `.spkg` 为 JSON：`{pluginId, domain, version, files:[{path, sha256, size, contentBase64}]}`；
- 配套产物：`update-manifest.json`（版本/资产/哈希/大小）、`update-manifest.sig`（Ed25519 detached 签名，base64）、`update-manifest.pub.pem`、`plugin-checksums.txt`；
- 打包脚本 `code/plugins/scripts/build-example-package.mjs`；签名私钥取 `SPARK_PLUGIN_SIGNING_PRIVATE_KEY` 环境变量或本地 `.secrets/` 文件（不入库）；
- 发布由 GitHub Actions（`release-plugin-spark-example.yml`）在 Release 发布时自动打包、签名、上传资产。

## 市场信任链（Rust 市场服务，现有实现）

市场服务（`code/app/src-tauri/src/market/`）对齐主程序 updater 的信任模型：

1. **清单解析优先级**：本地 `dist-market/plugins/<id>/`（清单 + 签名齐备）优先 → 否则目录声明的远端 URL；`file://` 与绝对路径按本地文件读；`http://` 一律拒绝；其余按 https 下载（系统信任库）；
2. **验签**：先验 `update-manifest.sig`（Ed25519 detached，复用内核 `verify_ed25519_signature` 原语），再下载插件包逐文件校验 sha256 与 size；
3. **信任公钥**：内置默认公钥；`SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 可整体覆盖，`@@` 分隔多枚，任一通过即可——支持公钥轮换；
4. **安装落库**：`grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)`，状态存 `plugin-market-state.json`；
5. **启动对账（reconcile）**：本地 bundle 验签通过 → 已安装；否则插件源码目录（含 manifest）→ 标记 `bundled-dev-source`。

> ⚠️ 已知待办：当前内置公钥与本机 `.secrets` 签名私钥**不对应**，本地验证需经环境变量注入信任钥；正式发布前须统一密钥对并更新内置公钥（见 [开发计划·遗留决策点](development_plan)）。

## 现行为 vs 设计目标

| 维度 | 设计目标 | 现行为 | 差距与计划 |
| --- | --- | --- | --- |
| 视图加载 | iframe 沙箱运行时动态加载，跨 origin | ✅ 已落地（`plugin://` 源服务 + srcdoc 沙箱 iframe + postMessage 桥握手；spark-example 全面迁移，iframe 为唯一加载路径；市场安装 .spkg 经源服务动态加载） | 「内置 dist 兜底」为源码树耦合，已在 [彻底解耦](plugin_decoupling) 中移除，改为纯 `.spkg` 动态加载 |
| 权限强制 | 内核中间件逐调用校验 + origin 身份三元组 | ✅ 已落地（桥分发器三重过滤：grantedPermissions ∩ view type 裁剪 ∩ 当前 space；桥绑定身份三元组，不信插件自报；identity:sign 使用时询问） | 权限变更事件（运行中回收即时生效、grantedPermissions 为桥建立时快照）待做 |
| 业务数据同步 | 旧通道：`syncStrategy` + 带 orgId 自动同步（`sdk.docs`）；新设计：`declareCollection` 声明式同步（scope/accounts/devices/merge），设计定稿，实现中 | ✅ 旧通道已实现（含双 kernel 对跑验证）；新 API 随 orgsync 落地 | — |
| 应用会话 | 插件即会话、消息带摘要、原生降级渲染 | ✅ 已落地（内核 message 模块应用消息 §20 + SDK messages 域 + 应用会话 UI 分组/未读/屏蔽/降级摘要 + 系统通知样板 app:system） | 用户→应用文本指令未实现（输入区禁用，双向指令待专项） |
| 集成点 | app / message-card / 声明式摘要 | ✅ 已落地（app 主视图 iframe；message-card 轻量宿主 AppMessageCard + 卡片 action 路由 + viewId manifest 校验；声明式摘要 = sendAppMessage 强制 summary 的原生降级渲染） | settings 槽位等更多集成点后续开放 |
| 分发与信任 | 开源仓库锚定 + 广播索引 + PoW/TTL | ✅ 已落地（仓库锚定安装 plugin-dist §1–7 + 广播索引 §8：PoW/TTL/relay 资历制/懒惰核查 corrected 校正 + 市场收录/探索分区 + .spkg 侧载；官方 Ed25519 签名链保留为增强层） | repo 插件更新通路（checkForUpdates/upgrade 只认内置目录）在 [彻底解耦](plugin_decoupling) §4.5 改为基于已安装状态探测；聚合器 pull 模型为演进方向（第一版不做） |
| 存证导出 | SDK 导出存证包 + 独立核验工具 | ❌ 未实现 | 验证里程碑随投票插件交付 |
| 后台运行时 | 插件常驻逻辑跑在内核 QuickJS 沙箱线程，不依赖 UI | ✅ 已落地（ai-chat 已迁移；后台 iframe 视图/presence/长轮询中继已清理；能力面 log/ensureBot/reply/docs.*/sys.exec/sys.fetch/onQuery） | 待做：崩溃退避重启（supervisor 完善）、插件 JS 日志汇聚到前端日志面板 |

未落地遗留汇总（按优先级见 [开发计划](development_plan)「当前待办」）：

- 用户→应用文本指令（应用会话双向设计中的上行半侧）；
- repo 插件更新通路（仓库锚定/侧载安装的升级探测）；
- 权限变更事件（运行中权限回收对已开 tab 即时生效，桥失效重建）；
- theme-changed 事件推送（`ctx.theme` 目前为握手时快照）；
- 聚合器 pull 模型演进（广播通道退役方向，见「演进方向：聚合器」）。

## 默认快捷入口插件（basePluginDomain）

- `basePluginDomain` 为**可选**的组织默认快捷入口插件：创建组织时可选填，内核不做强制校验；
- 已设置时组织卡片显示"打开默认应用"；未设置时显示"进入组织"并展示应用列表；现有组织的 `basePluginDomain` 继续保留，作为该组织的默认应用；
- 语义对齐 [空间与插件](spaces-and-plugins) 9.1 节与 [空间导航 UI 定稿](space-navbar) 创建组织对话框（"基础插件（可选）"）。
