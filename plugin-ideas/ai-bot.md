# AI 聊天机器人（AI Bot）

> 插件创意：在去中心化架构下，让插件通过内核暴露的通用系统能力代理，自行编排与任意 AI 后端的交互，在 Spark 内实现 AI 聊天体验。

## 设计原则

**内核不定义 AI，只暴露原子能力。** 内核/壳层不需要知道 CodeBuddy、OpenAI 或任何具体 AI 后端的存在，只需向插件提供 `exec`（执行命令）和 `fetch`（HTTP 请求）两种通用能力代理。AI 业务逻辑完全由插件层自行编排。

## 对照飞书

飞书 AI 机器人 = 中心服务器调用 LLM API，通过 webhook 收发消息。Spark 没有中心，AI 机器人拆为两层：

- **内核层**：只提供 `sys.exec` / `sys.fetch` 原子能力代理，附带插件权限校验；
- **插件层**：插件自行决定对接哪个 AI 后端、如何调用、如何解析返回结果，并通过已有的应用会话（服务号模型）写入回复。

## 核心模型：插件 vs Bot 实例

**插件和能力绑定，Bot 实例和配置绑定——一个插件可以创建多个 Bot。**

```
  插件                      Bot 实例                    消息列表
┌──────────┐           ┌──────────────┐           ┌──────────────┐
│          │  创建     │ CodeBuddy-工作 │─────────▶│ app:bot-001  │
│ ai-chat  │─────────▶│ (CLI, 本地)    │  应用会话   │              │
│  插件    │           └──────────────┘           └──────────────┘
│          │  创建     ┌──────────────┐           ┌──────────────┐
│          │─────────▶│ CodeBuddy-家  │─────────▶│ app:bot-002  │
│          │           │ (CLI, 本地)    │  应用会话   │              │
│          │           └──────────────┘           └──────────────┘
│          │  创建     ┌──────────────┐           ┌──────────────┐
│          │─────────▶│ GPT 助手      │─────────▶│ app:bot-003  │
│          │           │ (OpenAI API)  │  应用会话   │              │
└──────────┘           └──────────────┘           └──────────────┘
```

- **插件**：一个通用 AI 聊天插件（如 `ai-chat`），只定义"怎么聊"的通用逻辑——接收消息、调用后端、渲染回复。**插件不做配置选择。**
- **Bot 实例**：插件的具象化。用户安装插件后可以创建多个 Bot，每个 Bot 独立配置 AI 后端、名称、头像、系统提示词等。
- **每个 Bot 实例 = 一个独立的应用会话**（`app:bot-{instanceId}`），在消息列表中各自展示，互不干扰。

### 典型场景

| 场景 | Bot 实例配置 |
|------|-------------|
| 工作时问 CodeBuddy | #1: CodeBuddy CLI, 名称 "CodeBuddy-工作" |
| 在家也问 CodeBuddy（不同设备） | #2: CodeBuddy CLI, 名称 "CodeBuddy-家" |
| 日常问 GPT | #3: OpenAI API (gpt-4o), 名称 "GPT 助手" |
| 本地跑模型 | #4: Ollama (qwen2.5), 名称 "本地模型" |
| 同一个插件创建了 4 个 Bot，配了 3 种不同的后端 | |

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
│  │   sdk.sys.exec()   sdk.sys.exec()  sdk.sys.fetch()  │  │
│  └────────┼─────────────┼─────────────┼────────────────┘  │
│           │ postMessage │             │                    │
├───────────┼─────────────┼─────────────┼────────────────────┤
│  SDK 层   │  @spark/plugin-sdk                             │
│           │  sdk.sys.exec() / sdk.sys.fetch()              │
│           │  sdk.bot.create() / sdk.bot.list()             │
├───────────┼────────────────────────────────────────────────┤
│  内核层   │  spark-core                                    │
│           │  BotInstance 注册表（插件管理的 bot 实例列表）    │
│           │  不感知 AI，不定义 AI trait                      │
├───────────┼────────────────────────────────────────────────┤
│  壳层     │  Tauri Command                                  │
│           │  sys_exec / sys_fetch + bot 实例管理             │
└───────────┴────────────────────────────────────────────────┘
```

### Bot 实例数据模型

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

### 插件清单声明

插件在 `manifest.json` 中声明所需权限。注意 `ai-chat` 不写死任何后端类型，后端配置由用户在创建 Bot 实例时选择。

```json
{
  "id": "ai-chat",
  "name": "AI 聊天",
  "permissions": ["sys.exec", "sys.fetch", "bot", "message.app"]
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

### 用户操作流程

```
1. 安装 ai-chat 插件
       │
2. 进入插件设置 → "新建 Bot"
       │
3. 填写配置：
   ├── 名称: "CodeBuddy-工作"
   ├── 后端类型: CodeBuddy CLI
   └── CLI 路径: /usr/local/bin/codebuddy（默认）
       │
4. 保存 → 消息列表出现 "CodeBuddy-工作" 会话
       │
5. 再次"新建 Bot":
   ├── 名称: "GPT 助手"
   ├── 后端类型: OpenAI
   ├── Base URL: https://api.openai.com/v1
   ├── API Key: sk-xxx
   └── 模型: gpt-4o
       │
6. 保存 → 消息列表出现第二个会话 "GPT 助手"
       │
7. 两个 Bot 并行使用，各自独立对话
```

## 流式输出（进阶）

`sys.exec` 和 `sys.fetch` 当前以完整结果返回。流式输出需额外设计流式传输协议，暂不列入第一期范围。大致方向：

- 壳层暴露 `sys.execStream` / `sys.fetchStream`，通过 Tauri event 逐片推送 stdout / SSE chunk；
- SDK 端暴露为 `AsyncIterable<string>`，插件逐 token 更新消息卡片，实现打字机效果。

## 安全性考量

| 风险 | 对策 |
|------|------|
| 插件执行任意恶意命令 | 插件清单权限声明 + `program` 白名单 + 用户安装时提示权限 |
| 插件向任意外部地址泄露数据 | `sys.fetch` 域名白名单 + 用户安装时提示权限 |
| 插件占用系统资源 | `timeout_ms` 超时控制 + `sys.exec` 进程 kill |
| 插件冒充其他插件调用 | `plugin_id` 由壳层注入，插件不可伪造 |

## 演进顺序

1. **第一期**：内核新增 `sys.exec` + `sys.fetch` 两个能力代理，SDK 暴露对应接口；
2. **第二期**：内核新增 Bot 实例注册表（插件创建/管理多个 Bot 实例），SDK 暴露 `sdk.bot` 接口；
3. **第三期**：开发 `ai-chat` 参考插件（多后端路由），验证端到端链路；
4. **第四期**：流式输出（`execStream` / `fetchStream`），打字机效果；
5. **第五期**：对话上下文管理、多轮对话、系统提示词配置、Bot 创建 UI（插件设置页内嵌配置表单）。

## 与现有能力的关系

| 现有能力 | 关系 |
|----------|------|
| 应用会话（服务号模型） | 每个 Bot 实例 = 一个独立应用会话 `app:bot-{instanceId}`，复用 `AppMessageService` |
| 插件系统 / SDK | SDK 新增 `sdk.sys`（能力代理）+ `sdk.bot`（实例管理），插件通过 postMessage 桥接 |
| 权限体系 | 在现有插件权限模型上扩展 `sys.exec` / `sys.fetch` / `bot` 权限位 |
| 机器人节点（bot.md 形态二） | 可选：将 Bot 实例部署到机器人节点实现 7×24 常驻，但调用链路不变（仍是 `sys.exec` / `sys.fetch`） |

## 与 bot.md（形态一：本地插件型机器人）的区别

| | bot.md 服务号模型（已实现） | ai-bot 多实例模型（本文） |
|---|---|---|
| 实例数量 | 1 插件 = 1 应用会话 | 1 插件 = N 个 Bot 实例 = N 个应用会话 |
| 配置 | 插件级配置 | 实例级配置（每个 Bot 独立） |
| 后端多样性 | 插件写死一种后端 | 同一插件内不同 Bot 可用不同后端 |
| 应用会话 ID | `app:{pluginId}` | `app:bot-{instanceId}` |
| 适用场景 | 单一功能的插件（通知/审批/投票） | 需要多实例、多配置的能力型插件 |
