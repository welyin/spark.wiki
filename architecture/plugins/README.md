# 插件体系

> 插件系统的设计文档、开发指南与路线图。提示词见 `.codebuddy/agents/系统架构师.md`。

## 文档索引

| 文档 | 说明 |
|---|---|
| [plugin_system](plugin_system) | 插件体系整体设计（权限模型、核心抽象） |
| [plugin_decoupling](plugin_decoupling) | **插件彻底解耦 + 动态加载 + 官方插件发布**（生产壳层零内置插件知识 + 纯前端 dev 链路 + Android 修复） |
| [plugin-data-api](plugin-data-api) | 插件数据 API 与存储接口 |
| [social-feed](social-feed) | 社交投递层（sdk.feed）与 DM 出站过滤（拉黑/仅聊天）：朋友圈等社交插件的前置架构 |
| [plugin-interop](plugin-interop) | 插件互操作契约 |
| [plugin_development](plugin_development) | **插件开发总入口**：最小开发清单与各子文档导航 |

### 开发指南

| 文档 | 说明 |
|---|---|
| [plugin-development-guide](plugin-development-guide) | 插件开发入门：环境、目录结构、manifest、SDK、同步策略 |
| [plugin-runtime](plugin-runtime) | 运行时：iframe 沙箱、桥握手、事件下行（BridgeEventPump）、调试熔断、应用会话与消息卡片 |
| [plugin-streaming](plugin-streaming) | 流式输出管道：sys.fetchStream 五层数据流、BridgeEventPump、占位消息模式、SSE 跨块解析 |
| [plugin-release](plugin-release) | 发布与分发：仓库锚定、广播索引、打包签名、GitHub Release |
| [plugin-background](plugin-background) | 后台运行时：QuickJS 沙箱、bot 消息路由 |

### 空间与容器

| 文档 | 说明 |
|---|---|
| [spaces-and-plugins](spaces-and-plugins) | 个人空间 + 组织双轨容器模型（核心设计） |
| [spaces-roadmap](spaces-roadmap) | 路线图：已确认决策、实现计划、未决问题 |
