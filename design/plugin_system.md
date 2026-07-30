# 插件体系设计

> 内核不包含任何业务逻辑，所有业务功能均以插件形式存在。本文档描述插件模型、SDK、权限、打包签名与市场信任链，并诚实标注"现行为 vs 设计目标"的差距。开发操作细节见 [插件开发指南](plugin_development)。

## 核心定位

- 插件是所有业务功能的载体，运行在**个人空间或组织空间**两种容器之内（个人空间与组织是并列的顶层容器），通过标准化 SDK 调用底层能力；
- 插件按容器隔离运行，域名格式 `plugin:<id>`；同一插件在个人空间与不同组织中是相互独立的实例，插件只能读写自身域的数据，无法访问其他插件、其他容器的数据；
- 默认策略：**同一组织下的插件数据自动同步**（文档带 `orgId` 即可），仅显式声明才不同步；**个人空间插件数据**不携带 `orgId`，而是携带 `spaceId = 'personal'`，在用户的多台个人设备（已认证的个人节点）之间全量保存、全量同步，详见 [空间与插件](spaces-and-plugins) 5.2 节；
- 插件包与主程序共用同一套 Ed25519 签名信任链，防止篡改与供应链投毒。

## 插件清单（manifest）

以 weibo-core 为例（`code/plugins/weibo-core/manifest.ts`）：

```typescript
export const WEIBO_CORE_PLUGIN_MANIFEST = {
  id: 'weibo-core',
  domain: 'plugin:weibo-core',
  name: '组织微博基础插件',
  version: '0.1.0',
  entryView: 'default',
  description: '单主管理员可发260字以内短文，组织成员可评论与回复。',
  package: {
    updateManifestUrl: 'https://github.com/welyin/spark/releases/latest/download/spark-plugin-weibo-core-manifest.json',
    packageName: 'spark-plugin-weibo-core-0.1.0.spkg'
  }
} as const;
```

核心字段：`id` / `domain` / `version` / `entryView` / `permissions`（高级权限声明，见下）/ `package.updateManifestUrl`（市场更新清单地址）。

## 统一 SDK

插件仅能通过统一 SDK 对象调用系统能力（`code/app/src/plugin-sdk-browser.ts`，`initializePluginSDK()` 获取实例）。设计目标的六个能力模块与当前实现对照：

| SDK 模块 | 核心接口 | 当前实现 |
| --- | --- | --- |
| 存储模块 | 集合创建（**必填 syncStrategy**）、文档 CRUD、订阅变更 | ✅ `sdk.docs`（defineCollection/get/put/delete/query） |
| 身份模块 | 当前域身份、`sign()`、`verify()` | ✅ `sdk.identity`（sign 高级权限；verify 纯函数免权限） |
| 存证模块 | 链头哈希、校验记录、导出存证包 | ⚠️ `sdk.evidence`（headHash/verify 已开放；导出包未实现） |
| 网络模块 | 广播消息、网络状态（含副本进度 m/n） | ✅ `sdk.p2p`（start/stop/broadcast，broadcast 高级权限） |
| 运行时模块 | 根身份状态、我加入的组织、主动同步 | ✅ `sdk.runtime`（currentRoot/listMineOrganizations/syncOrganizationData） |
| 事件模块 | 订阅/取消订阅系统事件 | ❌ 未实现（renderer 可直接监听宿主事件，插件级事件总线待动态加载时一并设计） |

安全说明：`sign()` 使用域身份私钥，由内核从根种子即时派生，**永不离开内核**；插件与渲染层拿不到任何私钥。跨节点验签时把 `publicKey` 与 `signature` 随业务数据一起存储/同步，其他成员用 `verify()` 校验。

## 权限分级

- **基础权限**：默认授予，无需声明（数据读写、组织列表读取、存证核验、验签）；
- **高级权限**：必须在 manifest `permissions` 声明，安装时由用户/管理员确认授权，授权结果持久化在插件安装状态中；未授权调用运行时被拒（`Access denied`）。

| 权限 | 级别 | 对应能力 |
| --- | --- | --- |
| `storage:read` / `storage:write` | 基础 | `sdk.docs` 读写 |
| `org:read` | 基础 | `sdk.runtime.listMineOrganizations()` |
| `proof:verify` | 基础 | `sdk.evidence` |
| `org:sync` | 高级 | `sdk.runtime.syncOrganizationData(orgId)` |
| `network:broadcast` | 高级 | `sdk.p2p.broadcast(topic, message)` |
| `identity:sign` | 高级 | `sdk.identity.sign(payload)` |

## 打包与签名

- 插件包 `.spkg` 为 JSON：`{pluginId, domain, version, files:[{path, sha256, size, contentBase64}]}`；
- 配套产物：`update-manifest.json`（版本/资产/哈希/大小）、`update-manifest.sig`（Ed25519 detached 签名，base64）、`update-manifest.pub.pem`（签名公钥，核对信任链用）、`plugin-checksums.txt`；
- 打包脚本 `code/plugins/scripts/build-weibo-package.mjs`；签名私钥取 `SPARK_PLUGIN_SIGNING_PRIVATE_KEY` 环境变量或本地 `.secrets/` 文件（不入库）；
- 发布由 GitHub Actions（`release-plugin-weibo.yml`）在 Release 发布时自动打包、签名、上传资产，市场清单地址即 Release 资产 URL。

## 市场信任链（Rust 市场服务）

市场服务（`code/app/src-tauri/src/market/`）对齐主程序 updater 的信任模型：

1. **清单解析优先级**：本地 `dist-market/plugins/<id>/`（清单 + 签名齐备）优先 → 否则目录声明的远端 URL；`file://` 与绝对路径按本地文件读；`http://` 一律拒绝；其余按 https 下载（系统信任库）；
2. **验签**：先验 `update-manifest.sig`（Ed25519 detached，复用内核 `verify_ed25519_signature` 原语），再下载插件包逐文件校验 sha256 与 size；
3. **信任公钥**：内置默认公钥（与旧 TS 主进程同一枚）；`SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 可整体覆盖，`@@` 分隔多枚，任一通过即可——支持公钥轮换；
4. **安装落库**：`grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)`，状态存 `plugin-market-state.json`；
5. **启动对账（reconcile）**：本地 bundle 验签通过 → 已安装；否则插件源码目录（含 manifest）→ 标记 `bundled-dev-source`。

> ⚠️ 已知待办：当前内置公钥与本机 `.secrets` 签名私钥**不对应**，本地验证需经环境变量注入信任钥；正式发布前须统一密钥对并更新内置公钥（见 [开发计划·遗留决策点](development_plan)）。

> 签名模型演进：现状为**项目方单一内置公钥验签**（与主程序 updater 同一信任模型，市场源即发布方）。设计目标对齐 [应用市场 UI 定稿](ui/ui-apps-market) 3.5/3.6 节：开发者用**应用域名私钥**对（域名、版本、包哈希、下载链接）做 Ed25519 签名，客户端本地校验域名签名与包哈希，市场源只做索引与同步、无需被信任；未签名或签名无效的应用禁止安装（开发者模式除外）。

## 现行为 vs 设计目标

| 维度 | 设计目标 | 现行为 | 差距与计划 |
| --- | --- | --- | --- |
| 视图加载 | 插件包下载后**运行时动态加载**视图进沙箱 | **编译期视图注册**：`import.meta.glob` 扫描 `code/plugins/*/index.ts`，插件入口自注册；市场安装远端包不会带来新视图 | 动态加载运行时未做。投票插件开发前评估：WebView 动态挂载 + 资源来源校验 |
| 权限强制 | 独立沙箱（WebView 隔离 + 域绑定不可伪造）+ 内核权限中间件逐调用校验 | tab 模式沿用旧语义：高级权限安装时授权落库，运行时按安装状态校验；视图与主程序同渲染进程 | 沙箱化随动态加载一并评估 |
| 业务数据同步 | 声明 syncStrategy + 带 orgId 自动同步 | ✅ 已实现（含双 kernel 对跑验证） | — |
| 分发与信任链 | 签名打包 + 市场验签安装/升级/启停 | ✅ 已实现（file:// 链路端到端验证通过） | 密钥对统一待办 |
| 存证导出 | SDK 导出存证包 + 独立核验工具 | ❌ 未实现 | 阶段⑤随投票插件交付 |

## 默认快捷入口插件（basePluginDomain）

- `basePluginDomain` 为**可选**的组织默认快捷入口插件：创建组织时可选填，内核不做强制校验；
- 已设置时组织卡片显示"打开默认应用"；未设置时显示"进入组织"并展示应用列表；现有组织的 `basePluginDomain` 继续保留，作为该组织的默认应用；
- 语义对齐 [空间与插件](spaces-and-plugins) 9.1 节与 [空间导航 UI 定稿](ui/ui-space-navbar) 创建组织对话框（"基础插件（可选）"）。
