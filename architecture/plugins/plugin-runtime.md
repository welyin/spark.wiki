# 插件运行时：iframe 沙箱与应用会话

## iframe 沙箱形态

- 插件视图运行在 **srcdoc 沙箱 iframe**（宿主组件 `app/src/components/plugin/PluginIframeHost.vue`，srcdoc 由 `app/src/plugin-source.ts` 的 `buildPluginHostSrcdoc` 生成）中，iframe 为 **opaque origin**，与壳层站点隔离（支持 OOPIF 的平台插件进独立进程）；localStorage/IndexedDB 按 origin 天然隔离；
- 插件资源经 **plugin:// 源服务**加载：生产为 `src-tauri/src/plugin_src.rs`（macOS/Linux `plugin://localhost/<pluginId>/<path>`；Windows 经 `http://plugin.localhost/<pluginId>/<path>` workaround）；纯浏览器 dev 为 vite 中间件 `/plugin/<pluginId>/<path>`（`app/vite.config.ts`，只读内置 `code/plugins/<id>/dist`）；
- 源定位：已安装市场包（.spkg）优先、内置 dist 兜底；安装包定位只信市场状态 `packagePath`（fail-closed）；CSP（源服务响应头 + srcdoc meta 双重施加）与路径穿越防护在源服务侧强制，CSP 禁止远程 `script-src`，插件依赖必须全部打进 bundle；
- CSP 同时禁外联：默认仅放行插件源 origin（script/style/connect/img/font），插件无任意网络访问。

## 桥握手与运行上下文

握手协议见 SDK 包 `bridge/protocol.ts`（信封版本 `v: 1`）：

1. 插件侧 `connectPluginBridge` 发 `hello`（携 `sdkVersion` / `pluginId` / `viewId`——viewId 以宿主注入的 `window.__sparkPluginView` 为准，插件自报不作数）；
2. 宿主回 `ready` 并下发 `PluginContext`，或回 `error`（SDK 契约版本不兼容，拒绝加载）；
3. 之后 SDK 调用走 `call`/`result`，事件走 `subscribe`/`event`，心跳走 `ping`/`pong`，卡片回调走 `action`。

`PluginContext`（ready 下发）字段：

| 字段 | 说明 |
| --- | --- |
| `pluginId` / `viewId` / `domain` | 桥绑定身份（宿主侧认定，插件无法伪造） |
| `space` | 运行容器：`{ type: 'personal' \| 'org', id }`（个人空间 id 为 `'personal'`，组织空间为 orgId） |
| `theme` | 壳层当前主题（`'light' \| 'dark'`）；**握手时快照**，theme-changed 事件推送待做（壳层切换主题不实时同步已开插件） |
| `mount` | 挂载信息：`viewType`（`'app' \| 'message-card'`），message-card 视图另有 `cardId` / `cardData`（应用消息 `card.data` 透传） |

### 宿主 → 插件的事件下行

握手后宿主经 `host.pushEvent(event, payload)` 向插件推事件（桥 `event` 信封；**仅当插件已 `sdk.events.subscribe` 该事件名才下发**，host 按订阅集合过滤）。当前事件源：

- **内核 p2p-event 转发**：如 `PluginDataChanged`（远端合入本插件集合时，按 pluginId 过滤后推送）；
- **桥事件泵（BridgeEventPump）**：`bridge-dispatcher.ts` 持有的模块级注入点，`PluginIframeHost` 握手后注入、销毁时清除——把壳层 `listen` 到的 Tauri 事件二次路由进插件 iframe。当前唯一生产消费者是 `sys.fetchStream` 的 `sys-stream:{streamId}` 流式块（五层管道详见 [插件流式输出管道](plugin-streaming)）；注意单泵限制（后挂载的宿主覆盖前者），多插件并发流式待治理。

## 调试

- **热更新**：插件以 dist 产物运行，改源码后 `cd code/plugins && npm run build:example` 重新构建，重开插件视图即生效（dev 中间件直读 dist，无需重启壳）；
- **DevTools**：插件 iframe 是独立浏览上下文，在 DevTools 的上下文选择器中切到插件 iframe（或对其右键检查）即可断点/查看 console；桥消息与 SDK 调用错误（权限不足、未注入等）以明确文案抛在插件 iframe 的控制台；
- **权限排错**：调用被拒抛 `Access denied` 类错误——先查 manifest `permissions` 声明，再查安装授权（grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)），最后注意 view 裁剪（message-card 视图无 messages 写、无签名、无网络）。

## 熔断行为

- **心跳 watchdog**（`app/src/plugin-watchdog.ts`）：ready 后每 5s 经桥 ping，连续 3 次超时标记「无响应」，宿主显示覆盖层，用户可一键关闭该实例；
- **崩溃环自动停用**（`app/src/plugin-disabled.ts`）：实例 60s 窗口内 ready 前错误 ≥3（握手超时/加载异常按一次计），或无响应累计 ≥3 次 → 自动停用当前 space 的实例，应用列表入口置灰并显示「已停用」徽标，用户可手动重新启用（停用状态当前存 localStorage `spark:plugin-disabled`，待内核实例状态接口）；
- **错误上报**：插件侧 `onerror`/`unhandledrejection` 经桥 `runtime-error` 事件上行，现行为仅展示计数、**不参与自动停用**（防恶意插件自报错误自我 DoS）。

---

## 应用会话与消息卡片

应用会话为「服务号模型」（协议规格见 [p2p 消息规格](../../protocol/p2p/) §20）：每个已启用的插件在消息列表拥有应用会话（`app:{pluginId}`，按空间隔离），应用消息**本地生成、本地消费**（status 恒 `'local'`，零网络开销），未装插件的设备以摘要降级渲染，可达性不依赖成员是否安装插件代码。

### 发送应用消息

```typescript
await sdk.messages.sendAppMessage(
  { summary: buildPostSummary(post.content), postId: post.id, orgId: post.orgId },
  { viewId: 'post-card', data: { postId: post.id } }   // 可选卡片
);
```

- **`summary` 强制**：`payload.summary` 必须为非空字符串（trim 后 ≤200 字符，超限拒绝）——它是未装插件设备上壳层原生渲染的降级文本，消息自描述是协议级约定；
- **card 可选**：`{ viewId, data }`，`viewId` 必须是 manifest 中声明为 `message-card` 的视图（壳层渲染前校验 manifest，未声明一律降级摘要）；
- 权限：高级权限 `message:app`（manifest 声明 + 安装授权），内核限流 10 条/60s，超限丢弃并计入熔断；
- pluginId/space 由桥按绑定身份注入，插件只能读写自己的应用会话；桥协议层面不提供人际会话接口（隐私红线）。

### 降级摘要规则

| 查看方状态 | 渲染 |
| --- | --- |
| 已安装并启用插件，消息带 card 且 viewId 经 manifest 校验通过 | `AppMessageCard.vue` 轻量 iframe 宿主富渲染卡片 |
| 未装插件 / 未声明该卡片视图 / manifest 读取失败 | 壳层原生渲染 `summary` + 「安装插件查看完整内容」跳市场 |

组织公告等场景因此全员可达：数据经 org 同步到达所有成员设备，摘要文本随消息存储。

### message-card 视图开发

卡片视图是普通插件视图，运行在自己的 iframe（`viewType: 'message-card'`），与主视图共用 `views/main.js` 入口、按 `window.__sparkPluginView` 分发（建议按需动态 import 卡片 bundle，避免主视图体积拖累消息流）：

- `ctx.mount.cardId`：壳层分配的卡片 id（动作回调与归属校验的凭据）；`ctx.mount.cardData`：应用消息 `card.data` 透传；
- `sdk.messages.triggerCardAction(actionId, data?)`：按钮回调上行 → 壳层归属校验（cardId 必须为该插件在架卡片）→ 路由给本插件**主视图实例**的 `onCardAction`；主视图实例未运行时 action 直接丢弃（设计允许，可靠投递待专项）；
- `sdk.messages.requestCardHeight(height)`：申请卡片高度，壳层封顶 400px（默认 180px）；
- 能力面按 view 裁剪：卡片视图**无 messages 写、无签名、无网络**（docs 只读可用，如 spark-example 卡片按 postId 回读帖子 + 免权限验签徽标）；
- 主视图侧经 `sdk.messages.onCardAction(handler)` 注册回调（返回注销函数），spark-example 主视图收到「去评论」后定位该帖并展开评论区高亮。

### 系统通知样板

壳层内置 system 应用会话（`app:system`，按空间隔离）：壳层经 `src/app-messages.ts` 以 pluginId=`'system'` 写应用消息，当前已接「插件安装/升级成功」一条通知源作样板，其余通知源（安全告警、更新提示等）待接。

### 会话治理（壳层侧）

应用会话复用人际会话操作（免打扰/置顶/删除）；屏蔽为壳层本地持久化（`spark:app-conv-blocked`，抑制未读角标与聚合，消息仍写入内核）；用户→应用文本指令未实现（输入区禁用「应用会话不支持回复」）。
