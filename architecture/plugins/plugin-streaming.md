# 插件流式输出管道（sys.fetchStream）

> **状态**：✅ 已落地（iframe 桥通路；ai-chat 的 OpenAI / Ollama 后端已接入）。
> 关联文档：桥握手与事件通道见 [插件运行时](plugin-runtime)；QuickJS 侧能力面（无流式）见 [插件后台运行时](plugin-background)；产品与技术规格见 [AI 聊天机器人](../../product/ai-bot-tech)；bot 消息去气泡的 UI 规格见 [消息（聊天）](../../ui/messages/chat) §3.2。

## 1. 问题定义

**解决**：AI 后端的逐 token 流式响应（OpenAI SSE / Ollama JSON-line）穿过「内核 → 壳层 → 桥 → 插件 iframe」四层隔离边界，在插件主视图内逐字实时渲染（打字机效果），消除「思考中…」长时间白等。

**不解决**（本期明确排除）：

- `sys.exec` 流式（CLI stdout 逐行推送）——仍整包返回；
- QuickJS 后台运行时的流式——后台无 UI，流式无受众，bot 联系人回复仍一次性整段写入；
- 流式取消的链路贯通（`cancel()` 仅前端退订，不中断网络请求，见 §5）。

## 2. 约束（为什么是五层管道）

- **iframe 沙箱 CSP 禁外联**：插件无任意网络访问，HTTP 必须经内核代理——流式是既有 `sys.fetch` 代理通路的延伸，不是新开口子；
- **桥是 postMessage RPC**：`call`/`result` 一次兑现一个 Promise，承载不了「一次调用、N 次部分结果」——下行流必须复用桥事件通道（`subscribe`/`event`），而不是改造调用语义；
- **Tauri 事件是窗口级单向广播**：Rust → 渲染层只能 `emit`，壳层渲染进程 `listen` 后需二次路由进正确的插件 iframe——这催生了 BridgeEventPump 这一注入点。

## 3. 架构：五层数据流

```
┌────────────────────────────────────────────────────────────────────┐
│ ① 内核纯逻辑层  code/core/src/sys.rs                                │
│   fetch_stream / fetch_stream_bounded（reqwest chunk 流 → 回调）     │
│   SysFetchChunk { text, done, status, headers }                     │
├────────────────────────────────────────────────────────────────────┤
│ ② Tauri 命令层  app/src-tauri/src/commands/sys.rs                   │
│   sys_fetch_stream 命令：立即返回 streamId，异步任务逐块              │
│   window.emit("sys-stream:{streamId}", chunk)                       │
├────────────────────────────────────────────────────────────────────┤
│ ③ 壳层桥调度  app/src/plugin/bridge-dispatcher.ts                   │
│   listen("sys-stream:{id}") → BridgeEventPump.pushEvent()           │
│   （pump 由 PluginIframeHost.vue 握手后注入，销毁时清除）             │
├────────────────────────────────────────────────────────────────────┤
│ ④ 桥 / SDK 层  packages/plugin-sdk                                  │
│   postMessage {type:'event', event:'sys-stream:{id}'}               │
│   → FetchStreamHandle（onChunk / done / cancel）                    │
├────────────────────────────────────────────────────────────────────┤
│ ⑤ 插件层  plugins/ai-chat                                           │
│   SSE / JSON-line 跨块解析 → onToken 原地更新占位消息                │
│   → ChatView 纯文本 + 闪烁光标（完成切 Markdown）                     │
└────────────────────────────────────────────────────────────────────┘
```

### 3.1 内核纯逻辑层（`core/src/sys.rs`）

- `SysFetchChunk { text, done, status, headers }`：逐块透传响应体文本；**最后一块 `done=true`（空 text）携带 status/headers 标记完成**；
- `fetch_stream` / `fetch_stream_bounded`：reqwest chunk 流逐块回调；资源上限与 `fetch` 同口径——`FETCH_TIMEOUT` 60s、`FETCH_MAX_BODY` 10MB（Content-Length 预检 + 累计字节截停）；
- **边界**：内核不感知 SSE / JSON-line 语义，只透传文本块；协议解析全部在插件层（内核无 AI 概念的原则不变）。

### 3.2 Tauri 命令层（`commands/sys.rs`）

- `sys_fetch_stream(url, options) -> streamId`：立即返回流 ID（进程内递增计数），实际请求在 `spawn` 的异步任务中执行，逐块 `window.emit("sys-stream:{streamId}", chunk)`；
- **错误下行约定**：请求失败时补发 `{ text: 错误消息, done: true, status: 0, headers: {} }` 终止块——`status=0` 是「传输层失败」哨兵（合法 HTTP 状态不可能为 0，不会与真实响应混淆）；SDK 侧据此 reject；
- 命令层不做鉴权（与 `sys_fetch` 同边界）：权限校验在桥调度层。

### 3.3 壳层桥调度（`bridge-dispatcher.ts`）—— BridgeEventPump

- 新增 `BridgeEventPump` 接口（`pushEvent(event, payload)`）与 `setBridgeEventPump()` 注入点；`PluginIframeHost.vue` 在桥握手后注入（转发进本实例的桥 host），销毁时清 `null`；
- `sys.fetchStream` handler：发命令拿 `streamId` → `listen("sys-stream:{id}")` → 每块经 pump 转发为桥 event；**收到 done 块后 `unlisten()` 释放 Tauri 监听**；
- 权限：`sys.fetchStream` 与 `sys.fetch` 共用 **`network:fetch`** 权限位（不新增权限项）；message-card 视图裁剪表不含 `sys.*`，卡片视图不可用流式；
- 桥 host 的 `pushEvent` 自带订阅过滤（仅当插件 `subscribe` 过该事件名才下发），流块不会被未订阅的插件收到。

### 3.4 SDK 层（`packages/plugin-sdk`）

```typescript
// PluginSysAPI 新增
fetchStream: (url: string, options?: SysFetchOptions) => Promise<FetchStreamHandle>;

interface FetchStreamHandle {
  streamId: string;
  /** 终止块到达时 resolve；status=0（传输失败）时 reject(Error(text)) */
  done: Promise<SysFetchChunk>;
  /** 注册块回调（每个文本块到达时调用，含终止块） */
  onChunk: (handler: (chunk: SysFetchChunk) => void) => void;
  /** 退订桥事件（不中断网络请求，见 §5） */
  cancel: () => void;
}
```

- 桥事件键与 Tauri 侧同名：`sys-stream:{streamId}`；`onChunk` 即对该键的 `events.subscribe`；
- 发起调用走 120s 长超时档（`SYS_CALL_TIMEOUT_MS`，与 `exec`/`fetch` 同档，AI 外呼不适用普通 call 的 10s 默认超时）。

### 3.5 插件层（`plugins/ai-chat`）

**跨块解析**——HTTP chunk 边界与行边界不对齐，解析器内置 buffer：`buffer += chunkText` → `split('\n')` → **末行（可能不完整）留待下块拼接**：

- `createSSEParser`（OpenAI）：取 `data:` 前缀行，`[DONE]` 哨兵与 JSON 解析失败行跳过，token = `choices[0].delta.content`；
- `createOllamaStreamParser`：每行一个完整 JSON，token = `message.content`。

**占位消息模式（placeholder + onToken）**：

1. ChatView 发送时即创建 `streaming: true`、空 content 的占位 assistant 消息并上屏；
2. `processChat(docsApi, bot, content, placeholder)` 复用**同一对象引用**，`onToken(token, accumulated)` 回调原地写 `assistantMsg.content = accumulated`，Vue 响应式逐字刷新；
3. 流毕 `streaming=false`，**一次性持久化**——每轮对话只写两次存储（用户消息 + 最终回复），流式过程零存储写。

**渲染约定**：`streaming` 中渲染纯文本 + 闪烁光标（`█`，0.8s 闪烁动画）；完成后切 Markdown 渲染（`.bot-msg-content`）。

**非流式回退**：`ctx.onToken` 缺省时走原 `sys.fetch` 整包；CodeBuddy CLI 后端本身不支持流式，由 `callBackend` 统一把全文一次性推给 `onToken`——视图层无需区分后端是否真流式。

## 4. 主聊天窗口：AI 消息去气泡渲染约定

bot 联系人（`bot:{pluginId}:{botId}`）的消息在人际会话中**不用气泡**：

- `MessageBubble.vue` 新增 `isBot` prop，为真时渲染 `.bot-msg-content` 纯文本块（无背景/无边框/无阴影/无三角尾巴，ChatGPT/Claude 风格）；
- 判定收敛在 `ChatView.vue`：`senderId.startsWith('bot:')`；样式在 `app/src/styles/pages/messages.css`；
- UI 细节规格归 [消息（聊天）](../../ui/messages/chat) §3.2，本篇只记录与插件体系相关的约定入口：**`bot:` 前缀 senderId = 去气泡渲染的契约判据**。

## 5. 边界与做不到的部分（诚实清单）

| 边界 | 现状 | 治理方向 |
| --- | --- | --- |
| **单泵全局注入** | `_eventPump` 是模块级单例，后挂载的 iframe 宿主覆盖前者。「A 插件流式中、用户又打开 B 插件视图」时 A 的后续块会被泵到 B 的宿主、被订阅过滤丢弃（A 的流表现为中断）。当前按「同一时刻只有一个流式消费者」（ai-chat 主视图）成立 | pump 改为按 pluginId/viewId 的注册表定向路由 |
| **cancel 不中断网络** | `cancel()` 只退订桥事件；Rust 侧 HTTP 请求继续读到 EOF / 10MB 上限 / 60s 超时。AI token 流体量小，浪费可忽略 | abort 信号沿命令层下传到 reqwest（待立项） |
| **无背压** | 块经 Tauri event → postMessage 逐块直推；AI 生成速率（几十 token/s）远低于通道上限 | 不引入背压协议（有意决策） |
| **事件键弱隔离** | `sys-stream:{id}` 名空间不带身份，streamId 为递增计数可猜。实际暴露面小：渲染进程内 listen 由壳层代码发起，插件只能经桥 subscribe 事件名，且有单泵 + 订阅过滤 | streamId 随机化（UUID） |
| **仅 iframe 通路** | QuickJS 后台运行时能力面只有非流式 `sys.fetch`——用户不在插件视图时，联系人会话里的 bot 回复不逐字（整段写入） | 后台流式需先论证受众与落库语义，未立项 |

## 6. 安全与权限

- 复用桥调度层既有三重过滤（grantedPermissions ∩ view 裁剪 ∩ 当前 space）：`sys.fetchStream` → `network:fetch`；内核侧不鉴权（单一实现下沉内核，鉴权在调用方），与 `sys_fetch` 同边界；
- 资源上限：60s 超时 + 10MB 累计截停，慢速无限流被截停（同 `sys_fetch` 口径）；
- 长时占用：发起调用立即返回，流式期间不占桥调用通道（块走事件通道），不会阻塞插件的其他 SDK 调用。

## 7. 实施拆分

**已交付（本次改造）**：

| # | 层 | 内容 | 涉及文件 |
| --- | --- | --- | --- |
| 1 | 内核 | `SysFetchChunk` + `fetch_stream`/`fetch_stream_bounded` | `core/src/sys.rs` |
| 2 | 命令 | `sys_fetch_stream` 命令 + `sys-stream:{id}` 事件下行 + status=0 错误哨兵 | `app/src-tauri/src/commands/sys.rs` |
| 3 | 桥 | `BridgeEventPump` + `fetchStream` handler（listen→pushEvent，done 释放） | `app/src/plugin/bridge-dispatcher.ts`、`PluginIframeHost.vue` |
| 4 | SDK | `FetchStreamHandle` + `PluginSysAPI.fetchStream` | `packages/plugin-sdk/src/index.ts`、`bridge/client.ts` |
| 5 | 插件 | SSE / JSON-line 跨块解析器 + 占位消息模式 | `plugins/ai-chat/service.ts`、`ChatView.vue`、`model.ts` |
| 6 | 主窗口 | bot 消息去气泡渲染 | `MessageBubble.vue`、`ChatView.vue`、`messages.css` |

**后续（未立项）**：

- pump 注册表：按插件实例定向路由，解除单泵限制（前置：多插件并发展开的真实需求）；
- cancel 链路贯通：abort 下传到 reqwest；
- `sys.exec` 流式：CLI stdout 逐行推送（复用本管道的「命令立即返回 + 事件下行」模式）；
- 后台运行时流式：需先论证受众与落库语义。
