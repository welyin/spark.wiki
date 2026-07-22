# 插件开发指南

> 面向新 monorepo（[welyin/spark](https://github.com/welyin/spark)）的插件开发指南。设计背景见 [插件体系](../design/plugin_system.md)；同步策略语义见 [同步与存证](../design/sync-and-evidence.md)。

## 1. 目标与原则

- 插件按域隔离运行，域名格式 `plugin:<id>`，只能访问自身域的数据；
- 默认策略：同一组织下的插件数据**自动同步**；仅显式声明时某条数据不参与同步；
- 插件只专注业务逻辑——签名、存证、同步、副本都由内核与 SDK 处理；
- 内核代码（App.vue、main.ts 等）**不得** import 任何具体插件模块。

## 2. 目录结构与注册

插件源码在 `code/plugins/<id>/`（与 `code/desktop/` 平级），以 weibo-core 为例：

```
plugins/weibo-core/
  manifest.ts        ← 清单：id / domain / version / entryView / permissions / package
  index.ts           ← 入口：调用 registerPluginView 自注册
  WeiboCoreView.vue  ← 主视图
  model.ts           ← 数据模型与约束（如 260 字截断）
  service.ts         ← 业务逻辑（经 SDK 读写）
```

注册机制（编译期，自注册）：

```typescript
// plugins/weibo-core/index.ts
import { registerPluginView } from '../../desktop/src/plugin-view-registry';
import WeiboCoreView from './WeiboCoreView.vue';
import { WEIBO_CORE_PLUGIN_MANIFEST } from './manifest';

registerPluginView(
  WEIBO_CORE_PLUGIN_MANIFEST.domain,
  WEIBO_CORE_PLUGIN_MANIFEST.entryView,
  WeiboCoreView
);
```

desktop 的 `src/plugin-loader.ts` 用 Vite `import.meta.glob('../../plugins/*/index.ts')` 扫描全部插件入口，入口被 import 即完成注册。**新增插件只需创建目录与入口文件，无需修改内核。**

> 注意：当前为编译期注册——运行时安装的远端插件包只改变市场状态与授权，不会带来新视图。动态加载是已知差距，见 [插件体系·现行为 vs 设计目标](../design/plugin_system.md)。

## 3. SDK 接口

视图内 `initializePluginSDK()` 获取实例（要求当前窗口/上下文域为 `plugin:` 域，否则抛错）：

- `sdk.domain: string` —— 当前插件域身份；
- `sdk.docs` —— 文档接口（**主用**）：`defineCollection(collection, schema)` / `get` / `put` / `delete` / `query`；
- `sdk.runtime` —— `currentRoot()` / `listMineOrganizations()` / `syncOrganizationData(orgId)`（高级权限 `org:sync`）；
- `sdk.identity` —— `sign(payload)`（高级权限 `identity:sign`，返回 `{domain, domainId, publicKey, signature, payloadHash}`）/ `verify(payload, signature, publicKey)`（纯函数免权限）；
- `sdk.p2p` —— `start()` / `stop()` / `broadcast(topic, message)`（高级权限 `network:broadcast`；多数业务不需要，优先用 docs 自动同步）；
- `sdk.evidence` —— `headHash()` / `verify()`（只读核验）。

SDK 调用经 invoke 适配层桥到内核，域隔离与权限校验在内核侧执行，渲染端无法伪造。

## 4. 同步策略声明（必填）

每个集合写入前必须声明 `syncStrategy`，未声明的集合 put/delete 直接被拒：

```typescript
await sdk.docs.defineCollection('weibo_posts', { syncStrategy: 'append-only' });
```

- `append-only`（默认推荐）：仅追加，自动链式存证；远端重复按载荷哈希幂等去重，覆盖/删除被拒；
- `lww`：可覆盖状态（如组织配置 `weibo_org_config`）；
- `governance: true`：治理数据（投票、成员、账目）强制 append-only + 存证，声明 lww 会被拒绝；
- 声明持久化、不可变更、幂等——插件启动时统一声明一次即可（参考 `WeiboCoreService.ensureCollectionsDeclared`）。

## 5. orgId 自动同步

组织成员同步组织数据时，系统自动收集满足以下条件的插件文档：

- 文档键属于插件域（`doc:plugin:...`）；
- 文档含 `orgId` 字段且与目标组织一致；
- 未显式声明不同步。

即：**组织作用域数据带上 orgId 就自动同步，无需额外编码。** 本地数据（草稿、临时 UI 状态）需显式标记，支持以下形式之一：`__sync: false`、`__sync: {disabled:true}`、`__sync: {mode:"local"}`、`__sync: {strategy:"local"}`。

## 6. 数据设计建议

- 默认选 append-only，确实需要覆盖语义才声明 lww；
- append-only 集合的文档 id 必须全局唯一且可重建（如 `post_<ts>_<rand>`）；同 id 不同内容会各自保留并告警；
- 组织业务数据必带 `orgId`；不要给组织数据加不同步标记；
- 权限控制在业务层实现（如 weibo-core：仅主管理员可发帖，全员可评论，均限 260 字）；
- 防抵赖操作（投票、签名）先 `sdk.identity.sign()` 再写入，签名与公钥随文档存储供跨节点验签。

## 7. 市场链路总览

```
打包(code/plugins) → 签名产物 → 上传 GitHub Release(workflow) → 市场服务(src-tauri) → 安装/升级/启停 → 使用
```

各环节落点：

| 环节 | 位置 |
| --- | --- |
| 打包脚本 | `code/plugins/scripts/build-weibo-package.mjs`（`npm run build:weibo`） |
| 本地发布产物 | `code/desktop/dist-market/plugins/<pluginId>/`（gitignored） |
| 发布 workflow | `code/.github/workflows/release-plugin-weibo.yml` |
| 市场服务（Rust） | `code/desktop/src-tauri/src/market/`（命令层 `commands/market.rs`） |
| 前端适配层 | `code/desktop/src/api/index.ts` 的 `pluginMarket.*`（AppsPage 零改动） |

## 8. 打包与签名

```bash
cd code/plugins
npm run build:weibo          # 等价于 node scripts/build-weibo-package.mjs
# 常用参数：--pluginId weibo-core --version 0.2.0 \
#           --repository owner/repo --releaseTag v0.2.0 \
#           --outputDir desktop/dist-market/plugins/weibo-core
```

产物（输出到 `desktop/dist-market/plugins/weibo-core/`，gitignored）：

- `spark-plugin-weibo-core-<version>.spkg` —— JSON 包 `{pluginId, domain, version, files:[{path, sha256, size, contentBase64}]}`；
- `update-manifest.json` —— 更新清单（未传 repository/releaseTag 时资产 URL 为 `file://` 本地路径）；
- `update-manifest.sig` —— Ed25519 分离签名（base64）；
- `update-manifest.pub.pem` —— 签名公钥（核对信任链）；
- `plugin-checksums.txt` —— sha256 清单。

签名私钥按优先级取：`SPARK_PLUGIN_SIGNING_PRIVATE_KEY` 环境变量 → `<workspace>/.secrets/spark-update-signing-private-key.pem` → `<workspace>/desktop/.secrets/...`（旧仓库约定，只读沿用）。

## 9. 发布（GitHub Release）

`code/.github/workflows/release-plugin-weibo.yml`：

- 触发：Release 发布（`release: published`）自动跑，或 `workflow_dispatch` 手动指定 tag/version；
- 步骤：checkout → 打包签名（私钥来自仓库 secret `SPARK_PLUGIN_SIGNING_PRIVATE_KEY`）→ 重命名为 `spark-plugin-<id>-manifest.json/.sig/.pub.pem/-checksums.txt` → 上传 Release 资产；
- 上传后远端清单地址即 `.../releases/latest/download/spark-plugin-weibo-core-manifest.json`（已写入 manifest 的 `package.updateManifestUrl`，指向 `welyin/spark`）。

## 10. 安装 / 升级 / 启停

前端 AppsPage → `window.electronAPI.pluginMarket.*` → Tauri 命令 `plugin_market_{list, check_updates, install, upgrade, set_enabled}` → Rust 市场服务：

1. 清单解析：本地 `dist-market` 优先 → 远端 URL（`http://` 拒绝，`file://` 本地读，其余 https）；
2. 验签 → 下载/复制 .spkg 到 `<app_data_dir>/plugins/<id>/packages/` → 逐文件校验 sha256/size；
3. 落状态：`grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)`，存 `<app_data_dir>/plugin-market-state.json`；
4. 启动对账：本地 bundle 验签通过 → 已安装；否则源码目录标记 `bundled-dev-source`。

端到端验证（file:// 真实产物 e2e，含 opt-in 命令）见 [测试体系](testing.md) §5。

## 11. 发版 checklist

插件版本号有**三处**需同步：

1. `plugins/weibo-core/manifest.ts` 的 `version` 与 `package.packageName`；
2. `desktop/src-tauri/src/market/catalog.rs` 的目录条目（`version` / `package.*`）；
3. `desktop/src/api/index.ts` 的 `PLUGIN_CATALOG`（vendored 静态目录）。

随后 `npm run build:weibo -- --version <x.y.z>` 打包，发 Release 触发 workflow 上传。

> 密钥提醒：市场内置公钥与本机 `.secrets` 私钥暂不对应，本地验证安装需注入 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM`（取 `update-manifest.pub.pem` 内容）。正式发布前统一密钥对。

## 12. 最小开发清单

1. 定义 manifest（id、domain、version、entryView、所需高级权限 permissions）；
2. 创建 `plugins/<id>/index.ts` 入口并 `registerPluginView`；
3. 视图初始化时 `initializePluginSDK()`；
4. `sdk.runtime.listMineOrganizations()` 选择组织上下文；
5. `sdk.docs.defineCollection` 声明每个集合的 syncStrategy，再经 `sdk.docs` 读写并附带 `orgId`；
6. 本地草稿类数据加 `__sync` 不同步声明；
7. 单测放 `desktop/src/tests/plugins/`（参考 `weibo-core.service.test.ts`）。
