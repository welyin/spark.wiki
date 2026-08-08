# 插件开发指南

> 面向新 monorepo（[welyin/spark](https://github.com/welyin/spark)）的插件开发指南。设计背景见 [插件体系](plugin_system)；同步策略语义见 [同步与存证](sync-and-evidence)；分发协议见 [插件分发规格](plugin-dist)；应用消息协议见 [p2p-messages](p2p-messages) §20。
>
> **本文档是活体文档**：随插件体系里程碑逐步补全，只描述当前真实可用的能力。iframe 沙箱运行时、应用会话与消息卡片、仓库锚定分发与广播索引均已落地，下文各章即为现状描述。

## 1. 目标与原则

- 插件按容器（个人空间/组织空间）隔离运行，只能访问自身实例的数据；
- 默认策略：同一组织下的插件数据**自动同步**；仅显式声明时某条数据不参与同步；
- 插件只专注业务逻辑——签名、存证、同步、副本都由内核与 SDK 处理；
- **边界双向收敛**：内核代码（App.vue、main.ts 等）不得 import 任何具体插件模块；插件不得 import 壳层（`app/src`）任何模块，只依赖独立 SDK 包 `@spark/plugin-sdk`（`code/packages/plugin-sdk`，monorepo 内相对路径引用）。

## 2. 开发环境

- 依赖：Node.js（>= 18）、Rust 工具链、Tauri 2 系统依赖（见 Tauri 官方文档）；
- 安装与启动：
  ```bash
  cd code/app
  npm install
  npm run dev          # 纯前端预览（浏览器，无内核，mock 数据）
  npm run tauri:mock   # Tauri 窗口 + mock 模式
  npx tauri dev        # Tauri 窗口 + 真实内核（完整链路）
  ```
- 插件构建：插件以 **dist 构建产物** 在 iframe 沙箱内运行，改动源码后需重新构建（以 spark-example 为例）：
  ```bash
  cd code/plugins
  npm run build:example    # vite 多入口构建 → spark-example/dist/
  ```
  dev 链路经 vite 中间件直读 dist，重新构建后重开插件视图即生效，无需重启壳；
- 单测：`cd code/app && npm run test:unit`（vitest 同时收集 `src/**`、`../plugins/**`、`../packages/**` 下的测试，插件测试随 app 工程一起跑）。

## 3. 目录结构与入口契约

插件源码在 `code/plugins/<id>/`（与 `code/app/` 平级），以 spark-example 为例：

```
plugins/spark-example/
  manifest.json      ← 声明式清单（唯一事实源）
  spark-plugin.json  ← 仓库声明文件（分发信任锚点雏形）
  index.ts           ← 主入口：connectPluginBridge 握手 + 按 __sparkPluginView 多视图分发
  post-card.ts       ← message-card 视图引导（独立 bundle）
  ExampleView.vue    ← 主视图（app）
  PostCard.vue       ← 消息卡片视图（message-card）
  model.ts           ← 数据模型与约束（如 260 字截断）
  service.ts         ← 业务逻辑（经 SDK 读写）
  vite.config.ts     ← 多入口构建配置
  dist/              ← 构建产物（gitignored）：views/main.js + views/post-card.js + chunks/ + assets/
  tests/             ← 插件单测
```

入口契约（插件只依赖 SDK 包，**不 import 壳层任何模块**）。iframe 沙箱形态下壳层不再编译期装载插件：插件 bundle 在沙箱 iframe 内经 `connectPluginBridge` 握手拿到 SDK 与运行上下文，写入全局注入点 `window.__sparkPluginSDK` 后**自行挂载**到宿主提供的 `#app` 容器——插件自挂载，宿主只负责握手与容器：

```typescript
// plugins/spark-example/index.ts（精简）
import { connectPluginBridge } from '../../packages/plugin-sdk/src/bridge/client';
import manifestJson from './manifest.json';

const manifest = manifestJson as PluginManifest;

// 宿主 srcdoc 固定加载 views/main.js；所有视图共用此入口，
// 按宿主注入的 window.__sparkPluginView 分发到主视图 / 卡片视图
async function bootstrapMainView(): Promise<void> {
  const { sdk } = await connectPluginBridge({
    pluginId: manifest.id,
    viewId: manifest.entryView,
    sdkVersion: manifest.sdkVersion
  });
  window.__sparkPluginSDK = sdk;
  createApp(ExampleView).mount(document.getElementById('app')!);
}
```

构建约定（参考 `spark-example/vite.config.ts`）：vite lib 模式多入口产出 ESM bundle——`dist/views/main.js` 为固定主入口，`dist/views/<viewId>.js` 为各附加视图（如 post-card.js），共享代码自动切为 `dist/chunks/*.js`；vue/element-plus/SDK 全部打进 bundle（框架自包含，CSP 禁止远程 script-src），无 external。

> 旧编译期加载（`import.meta.glob` + `definePlugin` 注册）已退役，iframe 沙箱是唯一加载路径；市场安装的 .spkg 同样经 plugin:// 源服务动态加载（安装包优先、内置 dist 兜底）。`definePlugin` 契约保留在 SDK 包中作为第三方插件约定。

## 4. 插件清单（manifest.json）

声明式 JSON（不再是 TS），以 spark-example 为例：

```json
{
  "id": "spark-example",
  "domain": "plugin:spark-example",
  "name": "示例插件",
  "version": "0.1.0",
  "entryView": "default",
  "description": "Spark 插件体系参考实现：组织微博（管理员发帖、成员评论），演示存储/签名/应用消息/消息卡片等核心能力。",
  "supportedSpaces": ["org"],
  "category": "tool",
  "requires": {
    "platforms": ["desktop"]
  },
  "views": [
    { "id": "default", "type": "app", "title": "微博" },
    { "id": "post-card", "type": "message-card", "title": "帖子卡片" }
  ],
  "permissions": ["storage:read", "storage:write", "org:read", "org:sync", "message:app", "identity:sign"],
  "sdkVersion": "1",
  "package": {
    "updateManifestUrl": "https://github.com/welyin/spark/releases/latest/download/spark-plugin-spark-example-manifest.json",
    "packageName": "spark-plugin-spark-example-0.1.0.spkg"
  }
}
```

- `supportedSpaces`：插件支持的容器类型（`'personal'` / `'org'`），未声明默认 `['org']`；
- `category`：插件分类，用于市场展示分组，可选值：`"ai-assistant"`（AI 助手）、`"social"`（社交）、`"tool"`（工具）、`"game"`（游戏）、`"foundation"`（基础/框架）。该字段与 `supportedSpaces` 正交——category 决定展示分组，supportedSpaces 决定数据作用域；
- `requires`：运行时平台约束，可选。`requires.platforms` 声明支持的平台列表（`"desktop"` / `"mobile"`），不声明则全平台可用。安装时内核校验：当前平台不在声明列表中则阻止安装；
- `views`：槽位渲染件声明，两种类型均已生效——`app` 主视图（全页 iframe）与 `message-card` 消息卡片（聊天内限定区域 iframe，能力面按 view 裁剪）；`entryView` 必须存在于 `views` 中；
- `permissions`：权限声明，语义见 [插件体系·权限模型](plugin_system)（伞权限按容器分解）。`message:app`（应用会话读写）与 `identity:sign`（域身份签名，使用时询问）均已生效，安装授权后落 `grantedPermissions`；
- `sdkVersion`：SDK 契约版本，桥握手时协商（v1 协议下要求与宿主精确一致，不兼容拒绝加载）；
- `id` 将随分发模型迁移为规范化仓库地址（见 `spark-plugin.json` 的 comment 字段与 [插件分发规格](plugin-dist) §1）。

`spark-plugin.json`（仓库声明文件）是市场广播/验证的信任锚点，字段规范见 [插件分发规格](plugin-dist) §2。

## 5. SDK 接口

视图内从 SDK 包获取实例（桥握手完成时插件入口已把 SDK 写入全局注入点；视图挂载早于握手完成时 `ensurePluginSDK` 挂起等待，超时明确报错）：

```typescript
import { ensurePluginSDK } from '../../packages/plugin-sdk/src';
const sdk = await ensurePluginSDK();
```

- `sdk.domain: string` —— 当前插件域身份；
- `sdk.docs` —— 文档接口（**主用**）：`defineCollection(collection, schema)` / `get` / `put` / `delete` / `query`；
- `sdk.runtime` —— `currentRoot()` / `listMineOrganizations()` / `syncOrganizationData(orgId)`（高级权限 `org:sync`）；
- `sdk.identity` —— `sign(payload)`（高级权限 `identity:sign`，使用时询问；返回 `{domain, domainId, publicKey, signature, payloadHash}`）/ `verify(payload, signature, publicKey)`（纯函数免权限）；
- `sdk.messages` —— 应用会话（高级权限 `message:app`）：`sendAppMessage(payload, card?)` / `listAppMessages()` / `markRead()` / `onCardAction(handler)`，卡片侧 `triggerCardAction(actionId, data?)` / `requestCardHeight(height)`，详见「应用会话与消息卡片」；
- `sdk.p2p` —— `start()` / `stop()` / `broadcast(topic, message)`（高级权限 `network:broadcast`；多数业务不需要，优先用 docs 自动同步）；
- `sdk.evidence` —— `headHash()` / `verify()`（只读核验）；
- `sdk.events` —— `subscribe(event, handler)` / `unsubscribe(event, handler?)`（桥事件订阅）。

`sdk.messages` 与 `sdk.events` 仅 iframe 桥模式注入（`PluginSDK` 上为可选字段）；`sdk.space` 空间上下文属性尚未落地，当前 space 经桥握手 ctx（`PluginContext.space`）注入。

SDK 调用经 postMessage 桥到宿主，再经 invoke 适配层桥到内核；权限过滤在壳层桥分发器逐调用执行（三重过滤：grantedPermissions ∩ view 裁剪 ∩ 当前空间），域隔离与持久化在内核侧，渲染端与插件均无法伪造身份。

## 6. 同步策略声明（必填）

每个集合写入前必须声明 `syncStrategy`，未声明的集合 put/delete 直接被拒：

```typescript
await sdk.docs.defineCollection('weibo_posts', { syncStrategy: 'append-only' });
```

- `append-only`（默认推荐）：仅追加，自动链式存证；远端重复按载荷哈希幂等去重，覆盖/删除被拒；
- `lww`：可覆盖状态（如组织配置 `weibo_org_config`）；
- `governance: true`：治理数据（投票、成员、账目）强制 append-only + 存证，声明 lww 会被拒绝；
- 声明持久化、不可变更、幂等——插件启动时统一声明一次即可（参考 `spark-example/service.ts` 的 `ensureCollectionsDeclared`）。

## 7. orgId 自动同步

组织成员同步组织数据时，系统自动收集满足以下条件的插件文档：

- 文档键属于插件域（`doc:plugin:...`）；
- 文档含 `orgId` 字段且与目标组织一致；
- 未显式声明不同步。

即：**组织作用域数据带上 orgId 就自动同步，无需额外编码。** 本地数据（草稿、临时 UI 状态）需显式标记，支持以下形式之一：`__sync: false`、`__sync: {disabled:true}`、`__sync: {mode:"local"}`、`__sync: {strategy:"local"}`。

## 8. 数据设计建议

- 默认选 append-only，确实需要覆盖语义才声明 lww；
- append-only 集合的文档 id 必须全局唯一且可重建（如 `post_<ts>_<rand>`）；同 id 不同内容会各自保留并告警；
- 组织业务数据必带 `orgId`；不要给组织数据加不同步标记；
- 权限控制在业务层实现（如 spark-example：仅主管理员可发帖，全员可评论，均限 260 字）；
- 防抵赖操作（投票、签名）先 `sdk.identity.sign()` 再写入，签名与公钥随文档存储供跨节点验签（spark-example 发帖签名即此模式，用户拒绝授权时降级不阻断）。

## 9. iframe 运行时与调试

### 沙箱形态

- 插件视图运行在 **srcdoc 沙箱 iframe**（宿主组件 `app/src/components/plugin/PluginIframeHost.vue`，srcdoc 由 `app/src/plugin-source.ts` 的 `buildPluginHostSrcdoc` 生成）中，iframe 为 **opaque origin**，与壳层站点隔离（支持 OOPIF 的平台插件进独立进程）；localStorage/IndexedDB 按 origin 天然隔离；
- 插件资源经 **plugin:// 源服务**加载：生产为 `src-tauri/src/plugin_src.rs`（macOS/Linux `plugin://localhost/<pluginId>/<path>`；Windows 经 `http://plugin.localhost/<pluginId>/<path>` workaround）；纯浏览器 dev 为 vite 中间件 `/plugin/<pluginId>/<path>`（`app/vite.config.ts`，只读内置 `code/plugins/<id>/dist`）；
- 源定位：已安装市场包（.spkg）优先、内置 dist 兜底；安装包定位只信市场状态 `packagePath`（fail-closed）；CSP（源服务响应头 + srcdoc meta 双重施加）与路径穿越防护在源服务侧强制，CSP 禁止远程 `script-src`，插件依赖必须全部打进 bundle；
- CSP 同时禁外联：默认仅放行插件源 origin（script/style/connect/img/font），插件无任意网络访问。

### 桥握手与运行上下文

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

### 调试

- **热更新**：插件以 dist 产物运行，改源码后 `cd code/plugins && npm run build:example` 重新构建，重开插件视图即生效（dev 中间件直读 dist，无需重启壳）；
- **DevTools**：插件 iframe 是独立浏览上下文，在 DevTools 的上下文选择器中切到插件 iframe（或对其右键检查）即可断点/查看 console；桥消息与 SDK 调用错误（权限不足、未注入等）以明确文案抛在插件 iframe 的控制台；
- **权限排错**：调用被拒抛 `Access denied` 类错误——先查 manifest `permissions` 声明，再查安装授权（grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)），最后注意 view 裁剪（message-card 视图无 messages 写、无签名、无网络）。

### 熔断行为

- **心跳 watchdog**（`app/src/plugin-watchdog.ts`）：ready 后每 5s 经桥 ping，连续 3 次超时标记「无响应」，宿主显示覆盖层，用户可一键关闭该实例；
- **崩溃环自动停用**（`app/src/plugin-disabled.ts`）：实例 60s 窗口内 ready 前错误 ≥3（握手超时/加载异常按一次计），或无响应累计 ≥3 次 → 自动停用当前 space 的实例，应用列表入口置灰并显示「已停用」徽标，用户可手动重新启用（停用状态当前存 localStorage `spark:plugin-disabled`，待内核实例状态接口）；
- **错误上报**：插件侧 `onerror`/`unhandledrejection` 经桥 `runtime-error` 事件上行，现行为仅展示计数、**不参与自动停用**（防恶意插件自报错误自我 DoS）。

## 10. 应用会话与消息卡片

应用会话为「服务号模型」（协议规格 [p2p-messages](p2p-messages) §20）：每个已启用的插件在消息列表拥有应用会话（`app:{pluginId}`，按空间隔离），应用消息**本地生成、本地消费**（status 恒 `'local'`，零网络开销），未装插件的设备以摘要降级渲染，可达性不依赖成员是否安装插件代码。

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

## 11. 发布与分发

分发模型为「**开源仓库锚定 + 广播索引**」，协议规格见 [插件分发规格](plugin-dist)（§1–7 仓库锚定安装，§8 广播索引）。三条通路均已落地：

### 仓库声明文件 spark-plugin.json

仓库根目录（monorepo 为插件子目录）放置 `spark-plugin.json`，同内容同时作为 release 资产发布：插件 id（**必须等于本仓库地址**）、名称、图标、简介、分类、版本、release 资产命名规则、权限声明、镜像地址（可选）。字段规范见 [plugin-dist](plugin-dist) §2；当前 spark-example 的 id 仍为短名（comment 字段注明随分发模型迁移为仓库地址），其 `spark-plugin.json` 可直接作模板。

### 按仓库地址安装（仓库锚定）

市场页「按仓库地址安装」入口：输入仓库 id（如 `github.com/owner/repo`）→ 解析声明文件（多源交叉、id 一致性校验）→ 预览名称/图标/简介/权限 → 授权安装。命令 `plugin-market-resolve-repo` / `plugin-market-install-from-repo`，实现 `src-tauri/src/market/repo.rs`。已知限制：仓库锚定安装暂无更新探测通路（`checkForUpdates`/`upgrade` 只认内置目录，升级需重跑 installFromRepo）。

### 广播发布声明（市场页开发者入口）

开发者在市场页点「发布声明（开发者）」：解析 `spark-plugin.json` 预填 → 确认 → 算 PoW（hashcash 前 20 bit）→ 向 gossipsub `/spark/plugin-announce/1.0.0` 广播。客户端本地维护索引（TTL 30 天、限量 + LRU），**懒惰核查**后台逐个 resolve 仓库声明文件，只有 verified 条目进入市场「探索」页（随机排序 + 换一批，搜索直达）。声明到期需重新广播续期。协议见 [plugin-dist](plugin-dist) §8。

### .spkg 侧载（网络差降级）

市场页「导入 .spkg 文件」：inspect 预览名称/版本/权限/**整包 sha256 供核对** → import 复核哈希 + 逐文件 sha256/size 校验 → 落状态 trust=`sideloaded`。命令 `plugin-market-inspect-local` / `plugin-market-import-local`（`src-tauri/src/market/sideload.rs`）。

### 官方插件链路（签名增强层）

官方插件与高价值插件额外挂 Ed25519 签名链（不作为生态门槛），即下面两节的打包签名 + GitHub Release 链路，spark-example 走的就是这条链路。

各环节落点：

| 环节 | 位置 |
| --- | --- |
| 产物构建 | `cd code/plugins && npm run build:example`（vite 多入口 → `spark-example/dist/`） |
| 打包签名脚本 | `code/plugins/scripts/build-example-package.mjs`（`npm run package:example`） |
| 本地发布产物 | `code/app/dist-market/plugins/<pluginId>/`（gitignored） |
| 发布 workflow | `code/.github/workflows/release-plugin-spark-example.yml` |
| 市场服务（Rust） | `code/app/src-tauri/src/market/`（命令层 `commands/market.rs`） |
| 前端适配层 | `code/app/src/api/index.ts` 的 `pluginMarket.*`（从 manifest.json 派生） |

## 12. 打包与签名（官方插件链路）

```bash
cd code/plugins
npm run build:example        # 1) vite 构建 dist（等价 node ../app/node_modules/vite/bin/vite.js build --config spark-example/vite.config.ts）
npm run package:example      # 2) 打包签名（等价 node scripts/build-example-package.mjs）
# 常用参数：--pluginId spark-example --version 0.2.0 \
#           --repository owner/repo --releaseTag v0.2.0 \
#           --outputDir app/dist-market/plugins/spark-example
```

产物（输出到 `app/dist-market/plugins/spark-example/`，gitignored）：

- `spark-plugin-spark-example-<version>.spkg` —— JSON 包 `{pluginId, domain, version, files:[{path, sha256, size, contentBase64}]}`（files 为 dist 全量）；
- `update-manifest.json` —— 更新清单（未传 repository/releaseTag 时资产 URL 为 `file://` 本地路径）；
- `update-manifest.sig` —— Ed25519 分离签名（base64）；
- `update-manifest.pub.pem` —— 签名公钥（核对信任链）；
- `plugin-checksums.txt` —— sha256 清单。

签名私钥按优先级取：`SPARK_PLUGIN_SIGNING_PRIVATE_KEY` 环境变量 → `<workspace>/.secrets/spark-update-signing-private-key.pem` → `<workspace>/desktop/.secrets/...`（旧仓库约定，只读沿用）。

## 13. 发布（GitHub Release，官方插件链路）

`code/.github/workflows/release-plugin-spark-example.yml`，发布全程无需网页操作：

- **触发（主路径）**：推送版本 tag 即发版——`git tag v0.2.0 && git push origin v0.2.0`，流水线自动创建 Release、构建 dist、打包签名、上传资产；
- **防呆校验**：tag 版本号与 `plugins/<id>/manifest.json` 的 `version` 不一致时直接失败（先发版 bump 再打 tag，杜绝 tag/版本脱钩产生非 semver 版本串）；
- **触发（备用）**：`workflow_dispatch` 手动指定 tag/version/pluginId（tag 需已存在 Release）；
- 步骤：checkout → 构建 dist（`build:example`）→ 打包签名（私钥来自仓库 secret `SPARK_PLUGIN_SIGNING_PRIVATE_KEY`）→ 重命名为 `spark-plugin-<id>-manifest.json/.sig/.pub.pem/-checksums.txt` → 上传 Release 资产；
- 上传后远端清单地址即 `.../releases/latest/download/spark-plugin-spark-example-manifest.json`（已写入 manifest 的 `package.updateManifestUrl`，指向 `welyin/spark`）。

## 14. 安装 / 升级 / 启停

前端 AppsPage → `window.electronAPI.pluginMarket.*` → Tauri 命令 `plugin_market_{list, check_updates, install, upgrade, set_enabled}` → Rust 市场服务：

1. 清单解析：本地 `dist-market` 优先 → 远端 URL（`http://` 拒绝，`file://` 本地读，其余 https）；
2. 验签 → 下载/复制 .spkg 到 `<app_data_dir>/plugins/<id>/packages/` → 逐文件校验 sha256/size；
3. 落状态：`grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)`，存 `<app_data_dir>/plugin-market-state.json`；
4. 启动对账：本地 bundle 验签通过 → 已安装；否则源码目录标记 `bundled-dev-source`。

仓库锚定与侧载安装同走此后半段（授权落状态），信任级别分别记为 `repo-anchored` / `sideloaded`（官方签名链为 `signed`）。端到端验证（file:// 真实产物 e2e，含 opt-in 命令）见 [测试体系](testing) §5。

## 15. 发版 checklist

插件版本号有**两处**需同步：

1. `plugins/spark-example/manifest.json` 的 `version` 与 `package.packageName`；
2. `app/src-tauri/src/market/catalog.rs` 的目录条目（`version` / `package.*`）。

（`app/src/api/index.ts` 的 `PLUGIN_CATALOG` 已从 manifest.json 自动派生，无需手改。）

随后 `npm run build:example && npm run package:example -- --version <x.y.z>` 打包，发 Release 触发 workflow 上传。

> 密钥提醒：市场内置公钥与本机 `.secrets` 私钥暂不对应，本地验证安装需注入 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM`（取 `update-manifest.pub.pem` 内容）。正式发布前统一密钥对。

## 16. 最小开发清单

1. 定义 `manifest.json`（id、domain、version、entryView、supportedSpaces、**category**、**requires**（如平台约束）、views——`app` 主视图必填，`message-card` 视图可选、所需高级权限 permissions）与 `spark-plugin.json`；
2. 创建 `plugins/<id>/index.ts` 主入口：`connectPluginBridge` 握手 → SDK 写 `window.__sparkPluginSDK` → 自挂载 `#app`；多视图按 `window.__sparkPluginView` 分发（参考 `spark-example/index.ts`）；
3. **若需后台运行时**：创建 `plugins/<id>/background.ts`，零依赖纯脚本（宿主 eval 执行，无模块解析），编写 bot 消息监听/回复/文档读写逻辑（参考 §17 与 `ai-chat` 插件）；
4. 配置 vite 多入口构建（含 `views/background` 入口，参考 `spark-example/vite.config.ts`），产出 `dist/views/main.js` 与 `dist/views/background.js`；SDK 只依赖 `@spark/plugin-sdk`，禁止 import 壳层模块；
5. `sdk.runtime.listMineOrganizations()` 选择组织上下文；
6. `sdk.docs.defineCollection` 声明每个集合的 syncStrategy，再经 `sdk.docs` 读写并附带 `orgId`；
7. 本地草稿类数据加 `__sync` 不同步声明；
8. 需要应用会话时声明 `message:app` 权限，`sendAppMessage` 必带 `summary`；
9. 单测放 `plugins/<id>/tests/`（参考 `spark-example/tests/`），随 `cd code/app && npm run test:unit` 一起执行。

---

## 17. 后台运行时开发（QuickJS 沙箱）

> 插件常驻逻辑（bot 消息监听、定时任务等）运行在内核级 QuickJS 沙箱线程中，不依赖任何 UI 视图。ai-chat 与 spark-example 的 Bot 均已迁移至此模式。

### 入口契约

后台入口文件为 `background.ts`（与 `index.ts` 平级），必须为**零依赖纯脚本**：

```typescript
// plugins/<id>/background.ts
// 宿主直接 eval 此脚本，无模块解析——不得 import 任何运行时模块（import type 可用）
// vite 构建时建议 lib 模式独立入口
```

### 后台 JS API（PRELUDE 注入）

| API | 说明 |
| --- | --- |
| `spark.onMessage(handler)` | 监听归属 bot 的消息（bot 来消息时回调，`msgBody` / `sessionId` / `senderPeerId`） |
| `spark.onQuery('contact:delete-bot', handler)` | 宿主反向查询——删除联系人前询问（2s 超时，返回 `false` 阻止删除） |
| `spark.reply(sessionId, text)` | 以 bot 身份回复会话消息 |
| `spark.ensureBot(botId, name, avatar?)` | 注册/确保 bot 联系人存在（botId 不含插件前缀） |
| `spark.log(level, msg)` | 日志输出（debug / info / warn / error），映射宿主编译日志 |
| `spark.docs.{get,put,delete,query,defineCollection}` | 文档操作——与 iframe SDK 同接口，域解析自动兼容 `plugin:{pluginId}` |
| `spark.sys.exec(cmd)` | 执行系统命令（返回 Promise，5s 超时，开关由 per-plugin 配置控制） |
| `spark.sys.fetch(url, opts?)` | HTTP 请求（返回 Promise，10s 超时） |
| `console.*` | 映射宿主日志输出 |

### 构建配置

vite lib 模式多入口构建，后台入口独立产出：

```js
// vite.config.ts 关键配置
build: {
  lib: {
    entry: {
      'views/main': './index.ts',
      'views/background': './background.ts'
    }
  }
}
```

产物 `dist/views/background.js` 由内核启动时读取并 eval 执行。

### 运行时约束

- **一插件一线程一实例**：内核为每个启用后台的插件拉起专用 OS 线程（QuickJS runtime 嵌入二进制 ~1MB），内存堆上限 64MB，栈上限 1MB；
- **回调超时**：单次回调 5s 超时强制中断，防死循环；
- **崩溃隔离**：脚本异常只终止本插件线程（panic 被 catch），不影响其他插件与壳层；
- **零模块解析**：脚本被宿主 eval 执行，不得 import 运行时模块（import type 在编译期擦除，安全）；
- **bot 消息路由**：归属判定的权威来源是内核 session peerId（`bot:{pluginId}:{botId}`），发送者即 bot 本人的消息不回投（防 echo 自激），已注册 bot 的 peerId 才会入选路由；
- **宿主反向查询**：`onQuery` 当前仅支持 `contact:delete-bot`，内核在删除 bot 联系人前向后台查询—2s 内未返回或返回 `false` 则阻止删除。
