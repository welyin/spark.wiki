# ai-chat 评审报告

> 2026-10-07 · 评审对象：`code/plugins/ai-chat`（v0.1.0）· 评审性质：设计 review，不改代码

## 1. 插件概况

个人空间 AI 对话助手，桌面端限定（`manifest.json:17-20` `requires.platforms=["desktop"]`）。用户创建多个 Bot 实例，各自绑定一种 AI 后端：CodeBuddy CLI（本地命令行，走 `system:exec`）、OpenAI 兼容 API（`network:fetch`）、Ollama（`network:fetch`）。Bot 注册为联系人（`bot:ai-chat:{botId}`），消息监听与回复在内核 QuickJS 后台运行时（`background.ts`，一插件一线程一实例）；插件内另有独立聊天视图（`ChatView.vue` + `service.ts`，iframe 桥 SDK）。

文件构成：`manifest.json` / `spark-plugin.json`（市场声明）、`index.ts`（UI 入口）、`background.ts`（622 行，QuickJS 后台，零依赖内联实现）、`service.ts`（981 行，UI 侧服务层）、`model.ts`（类型 + Markdown 渲染器）、`ChatView.vue`（2027 行）、`ui-layout.ts`、4 个测试文件。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性

- **catalog.md:62** 与 **development_plan.md:57** 均定性 ai-chat 为「**个人空间** AI 对话助手（当前桌面端）」，但 `manifest.json:10` 与 `spark-plugin.json:21` 声明 `supportedSpaces: ["personal", "org"]`——**不一致**，且 org 声明直接制造安全问题（见 §2.3 / 问题 H2）。
- QuickJS 后台运行时形态与 development_plan.md:57（阶段④「内核级 QuickJS 后台运行时沙箱，ai-chat bot 已迁移」）一致；`background.ts` 使用的能力面（onMessage/onQuery/reply/ensureBot/docs.*/sys.*）均在 plugin_system.md:53 公布的后台 JS API 清单内。
- 「AI Bot 与其他业务插件地位相同，不享有内核特权」（catalog.md:62）：插件侧成立（只用标准 manifest 权限与公开 host 能力），但**内核侧不成立**——`core/src/plugin/host_env/docs.rs:34` 硬编码 `SPACE_DOMAIN_READABLE_COLLECTIONS = ["ai_chat_bots"]`，为 ai-chat 一家开了空间根域只读白名单（见问题 U1）。
- `plugin_system.md:110` 称「QuickJS 后台侧仅非流式 exec/fetch」，实际 `core/src/plugin/runtime_data_hooks.rs:244-268` 已实现 `fetchStream`/`execStream` 且 ai-chat 已依赖（`background.ts:432,369`）——**文档过时**（wiki 侧问题，非插件问题）。

### 2.2 manifest 声明与权限最小化

`manifest.json:16` 权限：`storage:read` / `storage:write` / `message:app` / `system:exec` / `network:fetch`。逐项核对均有真实用途：storage（bot 配置与聊天历史，`service.ts:590,667`）、message:app（注册 bot 联系人 `service.ts:970`、后台回复 `background.ts:599`）、system:exec（CodeBuddy CLI `background.ts:369,400`）、network:fetch（OpenAI/Ollama `background.ts:432,449,475,491`）。**无多余权限**。

- `network:fetch` / `system:exec` 均为 plugin_system.md:138-139 定义的高级权限、desktop 限定，与 `requires.platforms=["desktop"]` 自洽；内核 host 侧逐能力强制鉴权（`core/src/plugin/host_env/mod.rs:374-375,145-151`），未授权调用以错误回流 JS，不 panic。
- `requires.capabilities: ["system:exec"]`（manifest.json:18）在 plugin-development-guide.md §4 中无此字段定义——**待核**该字段是否有内核消费方，若无则为死声明。
- `spark-plugin.json` 与 `manifest.json` 的 permissions / supportedSpaces / window 口径一致（spark-plugin.json:12-22）。

### 2.3 数据模型（重点：API key 存放）

两个集合（`model.ts:16-19`）：`ai_chat_bots`（lww）、`ai_chat_messages`（lww）。**API key 的结论如下，整体不合格：**

- **key 明文存于同步集合**：`backendConfig.apiKey` 作为 bot 文档的普通字段写入 `ai_chat_bots`（`service.ts:576-585` wrapBotDoc 原样透传；`ChatView.vue:878-884` buildBackendConfig 收集）。该集合走旧 docs 通道 lww 策略；按 plugin-data-api.md:159 旧通道映射，个人空间插件数据默认 `scope: "sync"`，即**随 pdsync 在自设备间全量同步**——key 会明文出现在用户每一台设备的 sled 库中。sled 无落盘加密层（身份文件才有 scrypt 加密，见 agent-prompts.md:352；插件文档存储未见加密），**静态明文**。
- **SDK 无替代品**：plugin-sdk 全文无 secret store / keychain 类 API（仅 credentials 资格凭证模块，语义无关），新数据 API（`declareCollection`，dev guide §6）已提供 `scope: "local"`（plugin-data-api.md:60「local 的精确语义 = 数据不离开本机」）——**插件本可以声明 local 而没有**。
- **日志泄露（两处实锤）**：`service.ts:170` `console.log(ctx.config=${JSON.stringify(ctx.config)})` 在每次 codebuddy 调用时打印完整配置；`ChatView.vue:900` 保存 bot 时打印完整 `buildBackendConfig()`——两者均含明文 apiKey。
- **传输面**：baseUrl 无协议校验，`http://` 地址会让 `Authorization: Bearer <key>` 走明文 HTTP（`background.ts:449-452`、`service.ts:270-273`）。Ollama localhost 场景需要 http，但 OpenAI 类后端不应放行。
- **org 空间放大**：supportedSpaces 含 org；org 空间插件数据默认同步到组织成员（plugin-data-api.md:48「同步到自设备间还是组织内由内核按插件运行空间自动处理」）——org 内创建 OpenAI bot 意味着 **apiKey 明文扩散给全部组织成员设备**。
- 正面项：`ChatMessageRecord.streaming` 运行时标记落盘前剥离（`service.ts:700-701`）符合规范；消息长度校验（`model.ts:377-395`）；bot 会话消息存内核消息存储而非插件私库，跨端一致性由内核保证。

### 2.4 SDK 使用与解耦

- QuickJS 后台只用了 PRELUDE 公布的能力（`runtime_data_hooks.rs`），**无越界调用**。后台显式传 domain 的 docs 调用（`background.ts:110-132` 四域探测）经内核 `resolve_doc_domain` 收窄：自身域/`plugin:{id}` 根域可读写，空间根域仅白名单集合只读，其余域拒绝（`docs.rs:41-69`）——插件读不到他插件数据。
- UI 侧经标准桥握手（`index.ts:32-37`），权限三重过滤由壳层执行（plugin-development-guide.md:140）。
- **解耦瑕疵**：UI 侧（service.ts）与后台侧（background.ts）是两套独立的后端调用实现（SSE/Ollama/Codebuddy 解析器各写一份，`background.ts:14-17` 注释自承「零依赖约束故内联」），口径靠注释约定「保持一致」，无机制保证——已出现实际漂移（见问题 U2）。

### 2.5 安全面

- **远程 prompt injection → 本地 exec 的面：个人空间不成立（有实证）**。bot 会话只收本人消息：`inbound_dm/chat.rs:186-194` 对端（from≠我）消息无 convId、一律按 from 推导会话落库，外部好友无法向 `bot:ai-chat:*` 会话投递；后台回复前内核校验会话归属（`message_ops/send.rs:107-126` require_owned_bot_conv）。剩余注入面 = 用户本人输入 + AI 回显。codebuddy 后端把用户消息置于 `--` 之后传参（`background.ts:366,396`），CLI flag 注入已防。org 空间下其他成员能否触达 bot 会话——**待核**（若可，则是对 bot 宿主机 codebuddy workdir 的远程驱动面）。
- **渲染安全合格**：`renderMarkdown` 先 HTML 转义再做行内替换（`model.ts:192-227`），`v-html` 渲染的是插件自产 HTML（`ChatView.vue:128`），AI 输出中的原始 HTML/脚本不会执行；流式中为纯文本插值（`ChatView.vue:123-124`）。消息卡片 summary 为纯文本（`model.ts:153-170`）。
- **API key 泄露面**：见 §2.3——静态明文 + 同步扩散 + 日志打印 + 可选明文 HTTP，四路叠加，是本插件最大安全问题。
- AI 生成内容不会被插件回执为工具调用（插件只渲染文本），codebuddy 自身的 agent 能力（读写 workdir）是 CLI 固有行为，插件层 workdir 未配置时继承宿主 cwd（`service.ts:163-165` 注释自认「不可控」）——建议项。

### 2.6 明显不合理的设计

见 §3 问题清单 H1/H2/U1/U2，重设计见 §4。

## 3. 问题清单

### 硬伤

- **H1 · API key 明文存储且随同步外泄，另有日志打印实锤**。`backendConfig.apiKey` 明文入 `ai_chat_bots`（lww，个人空间默认自设备间同步）：`service.ts:576-585`、`ChatView.vue:878-884`、`background.ts:425`；落盘 sled 无加密层；`service.ts:170` 与 `ChatView.vue:900` 两处 `console.log` 直接打印含 key 的完整配置；baseUrl 不强制 https（`background.ts:449`）。SDK 已有 `scope:"local"` 可用而未用。依据：plugin-data-api.md:48,60,159；dev guide §6。
- **H2 · supportedSpaces 声明 org，与权威文档矛盾且构成 key 扩散 + 潜在注入通道**。`manifest.json:10`、`spark-plugin.json:21` vs catalog.md:62、development_plan.md:57（均为「个人空间」）。org 空间下 bot 配置（含 key、cliPath）默认同步给组织成员（plugin-data-api.md:48）。

### 不合理

- **U1 · 内核硬编码 ai-chat 专属集合名，违反「不享有内核特权」**。`core/src/plugin/host_env/docs.rs:34` `SPACE_DOMAIN_READABLE_COLLECTIONS = ["ai_chat_bots"]` 为 ai-chat 一家开空间根域只读白名单；`background.ts:110-132` 的四域探测把壳层历史缺陷（UI 桥曾绑错域）的兼容成本永久固化在插件与内核两侧。与 catalog.md:62 的定位声明直接冲突。
- **U2 · 双份后端实现 + 记忆行为三口径漂移**。background.ts 与 service.ts 各自内联 SSE/Ollama/codebuddy 解析与调用；同一 bot：主聊天窗口 openai/ollama 只传 system+最后一条（无记忆，`background.ts:505-514`）、codebuddy 靠 session resume 有记忆（`background.ts:322-338,354-357`）、插件内聊天发全量历史（`service.ts:882-902`）。用户在两个入口与同一 bot 对话得到不同记忆行为，且两侧解析器无共享测试锚定一致性（tests/ 只覆盖 background 侧）。

### 建议

- **S1** 孤儿 bot 警告日志带完整消息内容与发送者（`background.ts:558-561`），收敛为摘要。
- **S2** codebuddy workdir 未配置时继承宿主 cwd 不可控（`service.ts:163-165`），建议未配置时拒绝调用或默认空 workdir 并提示。
- **S3** 主聊天窗口路径不做消息长度校验（`validateMessage` 只在插件内聊天用，`model.ts:383`；后台 `background.ts:587` 直接透传，仅受内核 16KiB 上限约束）。
- **S4** wiki 文档还债：plugin_system.md:110「后台侧仅非流式」已过时；`manifest.json:18` `requires.capabilities` 字段未见权威定义（待核后补定义或删除）。
- **S5** `establishedSessions` 仅进程内（`background.ts:329`），重启后重复 `--session-id` 依赖 codebuddy 幂等——行为正确但脆弱，建议落盘或改为「先 resume 失败再 establish」。

## 4. 重设计方案（文档级）

### R1 · API key 存放重构（对应 H1，最高优先级）

1. **字段分离**：bot 文档拆为非机密配置（name/avatar/backendType/systemPrompt/baseUrl/model/endpoint，留 sync 集合，享受多端同步）与机密配置（apiKey，独立集合 `ai_chat_secrets`，经新数据 API 声明 `scope: "local"`——plugin-data-api.md:60「数据不离开本机」，personal scope 已全链落地，dev guide §6）。插件 desktop 限定，local 不产生跨端功能损失。
2. **读取路径**：后台 `getBot` 后按需从 secrets 集合取 key 合并进调用参数（background.ts 与 service.ts 同一口径）；UI 表单编辑时 key 留空 = 不修改，显示「已保存」占位，避免回显。
3. **存量迁移**：插件启动一次性把 `ai_chat_bots` 文档中的 apiKey 字段搬到 secrets 集合并从原文档删除，写迁移完成标记。
4. **日志纪律**：删除 `service.ts:170`、`ChatView.vue:900` 两处配置打印；立规「凡含 secret 字段的对象不整体进日志」。
5. **传输加固**：OpenAI 类后端 baseUrl 强制 https，`http://` 仅放行 localhost/127.0.0.1/::1（Ollama 场景）。
6. **长期（平台级建议，非本插件独责）**：SDK 增加内核加密 secret 存储能力（插件持引用、内核保管明文、使用时内核注入请求头），ai-chat 作为首个消费方；落地前以 1–5 兜底。

### R2 · supportedSpaces 收敛（对应 H2）

改为 `["personal"]`，与 catalog.md:62、development_plan.md:57 对齐；spark-plugin.json 同步。若未来需要 org 版 AI bot，须先立项回答「key 共享模型」（每成员自配 key / 组织级 key 走 encrypted 集合 + data-accounts），不随本插件现状默认放开。

### R3 · 内核白名单退役（对应 U1）

将 `docs.rs:34` 的 `ai_chat_bots` 空间域白名单改为**一次性迁移**：插件启动（或内核升级迁移器）把 `space:personal`/`space:org`/`plugin:` 根域下的存量 bot 文档搬入插件自身域并删除旧文档，完成后移除硬编码白名单与 `background.ts:110-132` 的四域探测，恢复「域恒为插件 id」的纯净模型，兑现「不享有内核特权」。

### R4 · 双实现收敛与记忆口径统一（对应 U2）

1. 后台侧为主路径：插件内聊天改为复用 bot 会话（收发都走内核消息），service.ts 的 provider 注册表退役，消除双份解析器。
2. 主聊天窗口路径从内核会话历史取最近 N 条构建 messages 上下文（bot 会话历史内核已有），使 openai/ollama 与 codebuddy（session resume）记忆行为对齐；codebuddy 长期改为显式传历史、退役对 CLI session 文件的依赖（同时消化 S5）。

## 5. 待核事项

1. **org 空间下其他成员能否向 bot 会话发消息**——个人空间已证不可（inbound_dm/chat.rs:186-194），org 空间会话模型未逐行核实；若可，codebuddy 后端构成对 bot 宿主机的远程 prompt-injection→exec 驱动面，H2 升级为更高级别。
2. **旧 docs 通道（lww）在个人空间是否确已并入 pdsync 全量同步**——依据 plugin-data-api.md:159 映射表推断为「会」，未逐行核实 pdsync 对 `doc:plugin:` 旧键的处理；若实际不同步，H1 的「同步外泄」降级为「单机明文+日志泄露」，其余结论不变。
3. **`spark.log` / 渲染端 console 输出的去向**——是否落持久日志文件/前端日志面板，决定 H1 中两处 console.log 的实际暴露半径。
4. **sled 存储是否存在全局落盘加密层**——未见，推断为明文；若内核有计划中的静态加密，R1 的紧迫度可重估。
5. **`requires.capabilities` 字段是否有内核消费方**——manifest.json:18 声明了 `["system:exec"]`，plugin-development-guide.md §4 未定义该字段。
