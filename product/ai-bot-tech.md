# AI 聊天机器人（AI Bot）—— 技术规格

> 产品设计见 [ai-bot-design](ai-bot-design)

## 架构

```
┌──────────────────────────────────────────────────────────┐
│  插件层 (iframe)                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ ai-chat 插件                                        │  │
│  │                                                     │  │
│  │  每个 Bot 实例独立路由：                              │  │
│  │  ┌────────────┬────────────┬────────────┐          │  │
│  │  │ bot-001    │ bot-002    │ bot-003    │          │  │
│  │  │ CodeBuddy  │ CodeBuddy  │ OpenAI     │          │  │
│  │  │ CLI        │ CLI        │ API        │          │  │
│  │  └─────┬──────┴─────┬──────┴─────┬──────┘          │  │
│  │        │             │             │                 │  │
│  │   sdk.sys.exec()   sdk.sys.exec()  sdk.sys.fetch()   │  │
│  │                                    .fetchStream()   │  │
│  └────────┼─────────────┼─────────────┼────────────────┘  │
│           │ postMessage │             │                    │
├───────────┼─────────────┼─────────────┼────────────────────┤
│  SDK 层   │  @spark/plugin-sdk                             │
│           │  sdk.sys.exec() / sdk.sys.fetch()              │
│           │  sdk.sys.fetchStream()（流式，已落地）           │
│           │  sdk.bot.create() / sdk.bot.list()             │
├───────────┼────────────────────────────────────────────────┤
│  内核层   │  spark-core                                    │
│           │  BotInstance 注册表（插件管理的 bot 实例列表）    │
│           │  不感知 AI，不定义 AI trait                      │
├───────────┼────────────────────────────────────────────────┤
│  壳层     │  Tauri Command                                  │
│           │  sys_exec / sys_fetch / sys_fetch_stream       │
│           │  + bot 实例管理                                  │
└───────────┴────────────────────────────────────────────────┘
```

> 实施注记：Bot 实例管理实际未建内核注册表——实例由插件侧 docs 集合自管，
> 并经 `sdk.messages.registerAsContact` 注册为 bot 联系人（`bot:{pluginId}:{botId}`），
> 权限名以 `plugins/ai-chat/manifest.json` 为准（`system:exec` / `network:fetch`）。
> 下文 `sdk.bot` 一节为原设计稿，保留作演进参考。

## Bot 实例数据模型

```rust
// code/core/src/bot/types.rs

/// 插件创建的一个 Bot 实例
pub struct BotInstance {
    /// 全局唯一 ID := "{plugin_id}:{instance_id}"
    pub id: String,
    /// 所属插件
    pub plugin_id: String,
    /// 显示名称
    pub name: String,
    /// 头像 URL（可选）
    pub avatar_url: Option<String>,
    /// 系统提示词（可选）
    pub system_prompt: Option<String>,
    /// 后端配置 —— 插件自己定义的任意 JSON
    /// 内核不理解其含义，透传给插件
    pub backend_config: serde_json::Value,
    /// 创建时间
    pub created_at: i64,
}
```

`backend_config` 是**不透明 JSON**，完全由插件定义，内核只负责存取和透传：

```json
// CodeBuddy Bot 的 backend_config
{ "type": "codebuddy", "cliPath": "/usr/local/bin/codebuddy" }

// OpenAI Bot 的 backend_config
{ "type": "openai", "apiKey": "sk-xxx", "baseUrl": "https://api.openai.com/v1", "model": "gpt-4o" }

// Ollama Bot 的 backend_config
{ "type": "ollama", "endpoint": "http://localhost:11434", "model": "qwen2.5:7b" }
```

## 内核新增：通用系统能力代理

### `sys_exec` — 执行外部命令

插件调用此能力，壳层代表插件在宿主机上执行指定程序。

```rust
// code/app/src-tauri/src/commands/sys.rs

#[tauri::command]
async fn sys_exec(
    plugin_id: String,
    program: String,
    args: Vec<String>,
    stdin: Option<String>,
    timeout_ms: Option<u64>,
) -> Result<ExecResult, String>;
```

行为：

- **权限校验**：检查该插件是否被授权使用 `sys.exec`（在插件清单中声明 `permissions: ["sys.exec"]`）；
- **路径白名单**（可选扩展）：可限制只允许执行特定程序，防止插件执行任意恶意命令；
- **超时控制**：`timeout_ms` 防止长时间阻塞；
- **返回结构**：`{ stdout, stderr, exit_code }`。

### `sys_fetch` — HTTP 请求代理

插件运行在隔离 origin 的 iframe 中，无法直接跨域请求外部 API。通过此能力代理 HTTP 调用。

```rust
#[tauri::command]
async fn sys_fetch(
    plugin_id: String,
    url: String,
    method: String,
    headers: HashMap<String, String>,
    body: Option<Vec<u8>>,
    timeout_ms: Option<u64>,
) -> Result<FetchResult, String>;
```

行为：

- **权限校验**：检查该插件是否被授权使用 `sys.fetch`；
- **域名白名单**（可选扩展）：防止插件向任意外部地址发送数据；
- **返回结构**：`{ status, headers, body }`。

### `sys_fetch_stream` — HTTP 流式请求代理（已落地）

`sys_fetch` 的流式变体：命令立即返回 `streamId`，响应体文本块经
`window.emit("sys-stream:{streamId}", chunk)` 逐块下行，最后一块 `done=true`。
与 `sys_fetch` 共用 `network:fetch` 权限位与 60s 超时 / 10MB 上限口径。
完整五层管道（内核 → 命令 → 桥事件泵 → SDK → 插件解析）与边界见
[插件流式输出管道](../architecture/plugins/plugin-streaming)。

### 插件清单声明

插件在 `manifest.json` 中声明所需权限。注意 `ai-chat` 不写死任何后端类型，后端配置由用户在创建 Bot 实例时选择。

```json
{
  "id": "ai-chat",
  "name": "AI 聊天",
  "permissions": ["storage:read", "storage:write", "message:app", "system:exec", "network:fetch"]
}
```

未经声明的能力调用将被壳层直接拒绝。

## SDK 暴露

```typescript
// packages/plugin-sdk/src/sys.ts

export interface SysSdk {
  /** 执行外部命令（壳层代理） */
  exec(program: string, args: string[], opts?: ExecOptions): Promise<ExecResult>;

  /** HTTP 请求（壳层代理，绕过 CORS） */
  fetch(url: string, opts?: FetchOptions): Promise<FetchResult>;

  /** HTTP 流式请求：返回 FetchStreamHandle（onChunk 逐块 / done 完成 / cancel 退订） */
  fetchStream(url: string, opts?: FetchOptions): Promise<FetchStreamHandle>;
}

// packages/plugin-sdk/src/bot.ts

export interface BotSdk {
  /** 创建一个 Bot 实例，返回实例 ID */
  create(config: CreateBotConfig): Promise<string>;

  /** 获取当前插件下的所有 Bot 实例 */
  list(): Promise<BotInstance[]>;

  /** 更新 Bot 实例配置 */
  update(instanceId: string, config: Partial<CreateBotConfig>): Promise<void>;

  /** 删除 Bot 实例 */
  delete(instanceId: string): Promise<void>;
}

export interface CreateBotConfig {
  name: string;
  avatarUrl?: string;
  systemPrompt?: string;
  /** 插件自定义的后端配置，内核不透传理解 */
  backendConfig: Record<string, unknown>;
}

export interface BotInstance {
  id: string;
  name: string;
  avatarUrl?: string;
  backendConfig: Record<string, unknown>;
  createdAt: number;
}
```

## ai-chat 插件示例

核心逻辑：根据消息所属的 Bot 实例，查配置 → 路由到对应的后端 → 写入回复。一个插件处理所有 Bot 实例的消息。

```typescript
// ai-chat 插件

// 记录所有 Bot 实例的运行时配置缓存
const bots = new Map<string, BotInstance>();

// 启动时加载已有实例
for (const bot of await sdk.bot.list()) {
  bots.set(bot.id, bot);
}

// 监听所有应用会话的消息（每个 Bot 实例独立的应用会话）
sdk.messages.onAppMessage(async (msg) => {
  const bot = bots.get(msg.conversationId);  // conversationId = app:bot-{instanceId}
  if (!bot) return;

  const config = bot.backendConfig;

  // 显示"思考中"
  const thinking = await sdk.messages.sendAppMessage(msg.conversationId, {
    card: { kind: "text", content: "思考中..." },
  });

  let reply: string;
  try {
    // 根据后端类型路由
    switch (config.type) {
      case "codebuddy":
        reply = await callCodeBuddy(config, msg.text);
        break;
      case "openai":
        reply = await callOpenAI(config, msg.text);
        break;
      case "ollama":
        reply = await callOllama(config, msg.text);
        break;
      default:
        reply = `不支持的后端类型: ${config.type}`;
    }
  } catch (e) {
    reply = `调用失败: ${e}`;
  }

  await sdk.messages.updateAppMessage(msg.conversationId, thinking.id, {
    card: { kind: "markdown", content: reply },
  });
});

// ── 各后端的调用逻辑 ──

async function callCodeBuddy(config: any, message: string): Promise<string> {
  const result = await sdk.sys.exec(
    config.cliPath ?? "codebuddy",
    ["chat", "--message", message],
  );
  return result.exitCode === 0 ? result.stdout : `错误: ${result.stderr}`;
}

async function callOpenAI(config: any, message: string): Promise<string> {
  const result = await sdk.sys.fetch(`${config.baseUrl}/chat/completions`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${config.apiKey}`,
    },
    body: JSON.stringify({
      model: config.model,
      messages: [{ role: "user", content: message }],
    }),
  });
  const data = JSON.parse(result.body);
  return data.choices[0].message.content;
}

async function callOllama(config: any, message: string): Promise<string> {
  const result = await sdk.sys.fetch(`${config.endpoint}/api/chat`, {
    method: "POST",
    body: JSON.stringify({
      model: config.model,
      messages: [{ role: "user", content: message }],
      stream: false,
    }),
  });
  const data = JSON.parse(result.body);
  return data.message.content;
}
```

## 流式输出（已落地）

`sys.fetchStream` 已按「命令立即返回 streamId + Tauri event 逐块下行」的形态落地，
SDK 侧暴露为 `FetchStreamHandle`（`onChunk` / `done` / `cancel`，非 AsyncIterable）。
ai-chat 插件的 OpenAI（SSE）与 Ollama（JSON-line）后端已接入：插件侧跨块解析、
占位消息原地更新（打字机效果）；CodeBuddy CLI 不支持流式，全文一次性推送，
视图层无感知。非流式 `sys.fetch` 保留为回退路径。

五层管道、BridgeEventPump、占位消息模式与边界（单泵限制、cancel 不中断网络等）见
[插件流式输出管道](../architecture/plugins/plugin-streaming)。`sys.exec` 流式（stdout
逐行）仍未实现。

## 安全性考量

| 风险 | 对策 |
|------|------|
| 插件执行任意恶意命令 | 插件清单权限声明 + `program` 白名单 + 用户安装时提示权限 |
| 插件向任意外部地址泄露数据 | `sys.fetch` 域名白名单 + 用户安装时提示权限 |
| 插件占用系统资源 | `timeout_ms` 超时控制 + `sys.exec` 进程 kill |
| 插件冒充其他插件调用 | `plugin_id` 由壳层注入，插件不可伪造 |
