# 补充建议与技术依赖

> 状态：持续更新（随实现进展同步）
> 关联：[聊天核心](chat.md)、[链接预览](link-preview.md)、[通知与组织单聊](notifications.md)
>
> 本文档是原 `ui-messages.md` 拆分篇，汇总补充建议、技术依赖清单与未决问题。

---

## 1. 补充建议

以下内容属于消息功能的常见必要能力，标注实现状态：

| # | 功能 | 状态 |
|---|------|------|
| 1 | **消息撤回**：发送后 2 分钟内可撤回，撤回后显示系统提示 | ✅ 已实现 |
| 2 | **消息转发**：支持逐条转发、合并转发 | 🔲 未实现 |
| 3 | **引用回复**：回复某条消息时附带原消息片段 | ✅ 已实现 |
| 4 | **草稿**：退出聊天时自动保存未发送文本，会话列表显示"[草稿]" | ✅ 已实现 |
| 5 | **未读汇总**：文档标题 + 系统任务栏/Dock 徽标显示总未读数 | ✅ 已实现 |
| 6 | **离线消息**：组织内 1:1 离线消息经组织网关暂存转发（见 [notifications.md](notifications.md)）。个人空间 1:1 私信**不提供离线投递**：对方离线时消息在本地标记为待发送，双方同时在线后自动送达。前端在仅本地网络时显示提示条 | ✅ 提示条已实现 |
| 7 | **语音/视频通话**：设计为内置功能，放到下一期实现；聊天头部有占位按钮（点击提示"下一期实现"） | 🔲 占位 |
| 8 | **输入状态**：显示"对方正在输入…"，可选，依赖实时 P2P 通道 | 🔲 未实现 |
| 9 | **新设备历史同步**：新设备自动同步从加入起的消息并展示同步进度；更早历史按需手动拉取（见 [notifications.md](notifications.md) 方案 B） | 🔲 未实现 |
| 10 | **应用会话（服务号模型）**：插件消息推送通道，支持 iframe 卡片富渲染与原生摘要降级 | ✅ 已实现 |
| 11 | **应用会话屏蔽**：本地持久化屏蔽状态，抑制未读角标与聚合 | ✅ 已实现 |
| 12 | **联系人资料卡**：聊天气泡头像/聊天头部点击弹出资料卡抽屉 | ✅ 已实现 |
| 13 | **组织邀请确认**：系统会话中的 spark-org-invite:// 链接弹出确认抽屉 | ✅ 已实现 |
| 14 | **多选消息**：批量转发/删除 | 🔲 未实现 |

---

## 2. 技术依赖清单

### 前端（已实现组件）

| 组件/模块 | 文件 | 说明 |
|-----------|------|------|
| MessagesPage | `pages/MessagesPage.vue` | 消息页：桌面三栏 / 移动端导航栈 |
| ConversationList | `components/messages/ConversationList.vue` | 会话列表：搜索、分组、右键菜单 |
| ChatView | `components/messages/ChatView.vue` | 聊天区：消息流、时间分隔、应用消息分流 |
| ChatHeader | `components/messages/ChatHeader.vue` | 聊天头部：状态标签、更多菜单 |
| MessageBubble | `components/messages/MessageBubble.vue` | 消息气泡：文本/图片/文件/语音/链接/引用 |
| MessageInput | `components/messages/MessageInput.vue` | 输入区：多行输入、表情面板、引用回复条 |
| AppMessageView | `components/messages/AppMessageView.vue` | 应用消息：富渲染/摘要降级分发 |
| AppMessageCard | `components/messages/AppMessageCard.vue` | 应用消息卡片 iframe 宿主 |
| messages store | `stores/messages.ts` | 消息数据接入层：响应式缓存、内核水合、P2P 事件订阅 |
| app-conversations store | `stores/app-conversations.ts` | 应用会话辅助：显示名、安装/启用/屏蔽状态 |
| pending-chat store | `stores/pending-chat.ts` | 跨页面打开会话请求 |
| space-notifications store | `stores/space-notifications.ts` | 空间级提醒门面 |

### 后端（内核能力）

- 消息存储模型（个人空间 vs 组织空间 1:1 单聊）。
- 消息同步协议（1:1、离线投递）。
- 已读回执与送达状态（P2P ChatStatus 事件）。
- 链接元数据抓取（壳层 src-tauri 执行）。
- 通知权限与本地推送（规划中）。
- 管理员公告推送机制（系统通知，规划中）。

---

## 3. 未决问题

（暂无）
