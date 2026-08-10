# 插件开发指南

本指南已按主题拆分为独立文档，由 [插件体系 README](.) 统一索引：

- [插件开发入门](plugin-development-guide) —— 开发环境、目录结构、manifest 清单、SDK 接口、同步策略、数据设计
- [插件运行时](plugin-runtime) —— iframe 沙箱、桥握手、调试熔断、应用会话与消息卡片
- [插件发布与分发](plugin-release) —— 仓库锚定、广播索引、打包签名、GitHub Release、安装启停
- [插件后台运行时](plugin-background) —— QuickJS 沙箱、后台 JS API、bot 消息路由

## 最小开发清单

1. 定义 `manifest.json`（id、domain、version、entryView、supportedSpaces、**category**、**requires**（如平台约束）、views——`app` 主视图必填，`message-card` 视图可选、所需高级权限 permissions）与 `spark-plugin.json`；
2. 创建 `plugins/<id>/index.ts` 主入口：`connectPluginBridge` 握手 → SDK 写 `window.__sparkPluginSDK` → 自挂载 `#app`；多视图按 `window.__sparkPluginView` 分发（参考 `spark-example/index.ts`）；
3. **若需后台运行时**：创建 `plugins/<id>/background.ts`，零依赖纯脚本（宿主 eval 执行，无模块解析），编写 bot 消息监听/回复/文档读写逻辑（参考 [后台运行时](plugin-background) 与 `ai-chat` 插件）；
4. 配置 vite 多入口构建（含 `views/background` 入口，参考 `spark-example/vite.config.ts`），产出 `dist/views/main.js` 与 `dist/views/background.js`；SDK 只依赖 `@spark/plugin-sdk`，禁止 import 壳层模块；
5. `sdk.runtime.listMineOrganizations()` 选择组织上下文；
6. `sdk.docs.defineCollection` 声明每个集合的 syncStrategy，再经 `sdk.docs` 读写并附带 `orgId`；
7. 本地草稿类数据加 `__sync` 不同步声明；
8. 需要应用会话时声明 `message:app` 权限，`sendAppMessage` 必带 `summary`；
9. 单测放 `plugins/<id>/tests/`（参考 `spark-example/tests/`），随 `cd code/app && npm run test:unit` 一起执行。

> 详细说明见各子文档：入门见 [plugin-development-guide](plugin-development-guide)、运行时见 [plugin-runtime](plugin-runtime)、发布见 [plugin-release](plugin-release)、后台见 [plugin-background](plugin-background)。
