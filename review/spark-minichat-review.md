# spark-minichat 评审报告

> 2026-10-07 ｜ 插件设计 review（设计文档级，不改代码）
> 被评对象：`code/plugins/spark-minichat/`（第三方最小聊天插件示例）
> 对照权威：`code/docs/architecture/community/communication.md` §六（验收）、`code/docs/product/plugins/catalog.md`、`code/docs/protocol/foundation/p2p/p2p-dm.md`、`wiki/product/development_plan.md` 阶段④、`code/plugins/README.md`

## 1. 插件概况

- 定位：**communication §六的验收样例**——「第三方最小聊天插件安装后读写同一消息数据（换前端数据原样在）」。manifest.json:7 与 index.ts:1-7 头注均自明此身份；plugins/README.md:25 登记一行。**插件自身无 README**，定位说明只有 manifest 描述与 plugins/README 一行。
- 形态：iframe 桥插件，刻意最小——全部数据面只有 `sdk.messages` 四个调用（conversations/list/send/onNewMessage，sdk-access.ts:1-4）；UI 为原生 CSS 单文件（MiniChatApp.vue），不引 Element Plus，bundle 仅 136 KB（vite.config.ts:2-3,17）。
- 非内置：`app/src-tauri/resources/builtin-plugins/` 只有 spark-chat / spark-contacts 两个 spkg，minichat 不预装，走第三方安装路径。
- 验收承载：`app/src/tests/renderer/builtin-chat-data-sharing.test.ts:1-9` 双桥双向断言（minichat 发的消息 spark-chat 水合可见，反之亦然，同一 sled 数据）。
- manifest：仅声明 `messages:read` / `messages:write`（manifest.json:17-20），`supportedSpaces: [personal, org]`。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性 —— 定位一致，登记有缺口

- communication.md §六验收口径与插件实现逐字吻合：四调用最小面、读写同一消息数据、示例定位。✓
- 与内核 message 模块 / spark-chat 的关系**清晰且无重复造轮子**：minichat 不实现任何消息逻辑（无协议、无存储、无状态机），只是 sdk.messages 的最薄 UI；消息收发、E2E、离线补投、撤回全部在内核（p2p-dm.md §19 + development_plan.md:53 阶段④），spark-chat 是功能全量的默认内置，minichat 是证明「可替换」的对照件。两者的「重复」仅在 UI 层，且是验收目的的刻意为之。
- **登记缺口**：catalog.md「已有可复用插件」表（catalog.md:58-67）登记了 spark-example / spark-moments / ai-chat，**未登记 spark-minichat**；wiki 全文无任何 minichat 提及（grep 无命中）。它目前只在 communication.md §六与 plugins/README.md:25 出现。作为验收件可以不进 catalog 产品行，但身份（验收样例、不上市场、不作产品演进）应在某份权威文档钉死，否则后来者无法判断它是产品插件还是测试夹具。

### 2.2 manifest 声明与权限最小化 —— 通过

- `messages:read` 覆盖 conversations/list/onNewMessage，`messages:write` 覆盖 send（bridge-dispatcher.ts:94-96 权限表），声明面与调用面精确一一对应，无一多余。
- 未声明 storage/network/feed 等任何其他权限，代码中也无对应使用（grep 无 localStorage/fetch/getUserMedia/invoke）。最小化范本。

### 2.3 数据模型与内核边界 —— 通过

- 无任何插件侧持久化：`conversations`/`activeMessages`/`activeConvId` 均为内存 ref（sdk-access.ts:36-40），变更后重读内核收敛（refreshConversations/openConversation/sendText 全部是「写后重读」）。数据所有权完全在内核，换插件数据原样在——这正是它要证明的命题，自身实践一致。

### 2.4 SDK 使用与解耦 —— 通过（全部插件中最干净）

- 运行时只依赖 `@spark/plugin-sdk`（index.ts:9-10）；vite alias 仅锚定 vue（vite.config.ts:17），无 Element Plus/jsQR 等额外依赖。host-types 双写问题不存在（直接用 SDK 类型，sdk-access.ts:7-12）。

### 2.5 安全面 —— 通过

- 消息渲染全部走 `{{ }}` 插值（MiniChatApp.vue:55-59），无 v-html，对端自报内容无注入面。
- 无网络/系统权限；`messages:write` 为高危确认位，作为第三方插件走正常安装授权流程，无特权。
- 发送失败路径：`sendText` 的 `messages().send` 异常未捕获（sdk-access.ts:54-60）——Promise 拒绝会冒泡为未处理异常，UI 无提示。示例级可接受，但作为「第三方参考样例」会误导照抄者。

### 2.6 明显不合理的设计 —— 无硬伤；三处「示例纯度」问题

作为验收样例其设计是自洽的；问题在于它同时被当作「第三方插件参考样例」的潜在事实来源，以下三处会被照抄：

1. **打开会话不清未读**：未调 `markConversationRead`（sdk-access.ts:48-51 只 list），会话列表未读角标在 minichat 里永不收敛。
2. **不订阅 `onStatus`**：撤回/已读/投递失败的状态流转不实时反映，需手动重进会话（sdk-access.ts:63-73 只订 onNewMessage）。
3. **发送失败静默**：见 2.5。

## 3. 问题清单

### 硬伤

无。

### 不合理

| # | 问题 | 依据 |
|---|---|---|
| U1 | 身份未登记：catalog.md 已有可复用插件表无 minichat，wiki 零提及，「验收件 vs 产品插件」身份无权威出处 | catalog.md:58-67；wiki 全文 grep 无命中；仅 plugins/README.md:25 一行 |
| U2 | 无插件 README：定位、验收方法、「不要照抄的省略项」均无随包说明 | plugins/spark-minichat/ 目录无 README.md |

### 建议

| # | 问题 | 依据 |
|---|---|---|
| S1 | 补 `markConversationRead`（打开会话时）或在代码/文档明示「刻意省略，正式聊天插件必须做」 | sdk-access.ts:48-51 |
| S2 | 补 `onStatus` 订阅或同口径注释 | sdk-access.ts:63-73 |
| S3 | `sendText` 捕获发送异常并提示（样例即规范） | sdk-access.ts:54-60 |
| S4 | UI 标注样例身份（如标题栏「最小聊天·验收样例」已有，可再加「不作为产品聊天应用维护」） | MiniChatApp.vue:13 |

## 4. 重设计方案（文档级）

本插件**不需要重设计**——最小面正是其验收价值所在。建议的处置是「钉死身份 + 补齐样例注释」而非加功能：

1. **身份钉死**：在 catalog.md「已有可复用插件」表下方加一行说明（或在 plugins/README.md 升格为短节）：spark-minichat = communication §六验收样例，不上市场、不进里程碑、不作产品演进；功能聊天需求一律演进 spark-chat。防止它日后被误当「轻量聊天产品线」与 spark-chat 形成事实竞争。
2. **随包 README**：写明四调用清单、验收测试位置（builtin-chat-data-sharing.test.ts）、刻意省略项（markRead/onStatus/失败处理/分页）及各自在正式插件中的正确做法——让样例「最小但不误导」。
3. **若要升级为「第三方聊天插件参考实现」**（可选，非必须）：补齐 markConversationRead/onStatus/resend 三件套并改名分档（minichat 保持最小，参考实现另起），此时才涉及代码演进。

## 5. 待核事项

1. minichat 是否曾以真实 .spkg 安装包走完「市场/侧载安装 → 读写同一数据」的端到端验收——目前证据只有渲染进程双桥单测（builtin-chat-data-sharing.test.ts），§六「安装后」字面的整链路验收记录未见。
2. minichat 是否有打包脚本入口（plugins/scripts/ 下未见 minichat 专用 copy/build 脚本，build-plugin-package.mjs 是否通用支持待核）。
3. `supportedSpaces: ["personal", "org"]` 下组织空间会话（组织成员单聊）在样例 UI 的展示是否经过实机走查。
