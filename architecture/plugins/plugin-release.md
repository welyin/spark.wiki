# 插件发布与分发

分发模型为「**开源仓库锚定 + 广播索引**」，协议规格见 [插件分发规格](../../protocol/plugin-dist/plugin-dist)（§1–7 仓库锚定安装，§8 广播索引）。三条通路均已落地：

## 仓库声明文件 spark-plugin.json

仓库根目录（monorepo 为插件子目录）放置 `spark-plugin.json`，同内容同时作为 release 资产发布：插件 id（**必须等于本仓库地址**）、名称、图标、简介、分类、版本、release 资产命名规则、权限声明、镜像地址（可选）。字段规范见 [插件分发规格](../../protocol/plugin-dist/plugin-dist) §2；当前 spark-example 的 id 仍为短名（comment 字段注明随分发模型迁移为仓库地址），其 `spark-plugin.json` 可直接作模板。

## 按仓库地址安装（仓库锚定）

市场页「按仓库地址安装」入口：输入仓库 id（如 `github.com/owner/repo`）→ 解析声明文件（多源交叉、id 一致性校验）→ 预览名称/图标/简介/权限 → 授权安装。命令 `plugin-market-resolve-repo` / `plugin-market-install-from-repo`，实现 `src-tauri/src/market/repo.rs`。已知限制：仓库锚定安装暂无更新探测通路（`checkForUpdates`/`upgrade` 只认内置目录，升级需重跑 installFromRepo）。

## 广播发布声明（市场页开发者入口）

开发者在市场页点「发布声明（开发者）」：解析 `spark-plugin.json` 预填 → 确认 → 算 PoW（hashcash 前 20 bit）→ 向 gossipsub `/spark/plugin-announce/1.0.0` 广播。客户端本地维护索引（TTL 30 天、限量 + LRU），**懒惰核查**后台逐个 resolve 仓库声明文件，只有 verified 条目进入市场「探索」页（随机排序 + 换一批，搜索直达）。声明到期需重新广播续期。协议见 [插件分发规格](../../protocol/plugin-dist/plugin-dist) §8。

## .spkg 侧载（网络差降级）

市场页「导入 .spkg 文件」：inspect 预览名称/版本/权限/**整包 sha256 供核对** → import 复核哈希 + 逐文件 sha256/size 校验 → 落状态 trust=`sideloaded`。命令 `plugin-market-inspect-local` / `plugin-market-import-local`（`src-tauri/src/market/sideload.rs`）。

## 官方插件链路（签名增强层）

官方插件与高价值插件额外挂 Ed25519 签名链（不作为生态门槛），spark-example 走的就是这条链路。

各环节落点：

| 环节 | 位置 |
| --- | --- |
| 产物构建 | `cd code/plugins && npm run build:example`（vite 多入口 → `spark-example/dist/`） |
| 打包签名脚本 | `code/plugins/scripts/build-example-package.mjs`（`npm run package:example`） |
| 本地发布产物 | `code/app/dist-market/plugins/<pluginId>/`（gitignored） |
| 发布 workflow | `code/.github/workflows/release-plugin-spark-example.yml` |
| 市场服务（Rust） | `code/app/src-tauri/src/market/`（命令层 `commands/market.rs`） |
| 前端适配层 | `code/app/src/api/index.ts` 的 `pluginMarket.*`（从 manifest.json 派生） |

## 打包与签名（官方插件链路）

```bash
cd code/plugins
npm run build:example        # 1) vite 构建 dist
npm run package:example      # 2) 打包签名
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

## 发布（GitHub Release，官方插件链路）

`code/.github/workflows/release-plugin-spark-example.yml`，发布全程无需网页操作：

- **触发（主路径）**：推送版本 tag 即发版——`git tag v0.2.0 && git push origin v0.2.0`，流水线自动创建 Release、构建 dist、打包签名、上传资产；
- **防呆校验**：tag 版本号与 `plugins/<id>/manifest.json` 的 `version` 不一致时直接失败（先发版 bump 再打 tag，杜绝 tag/版本脱钩产生非 semver 版本串）；
- **触发（备用）**：`workflow_dispatch` 手动指定 tag/version/pluginId（tag 需已存在 Release）；
- 步骤：checkout → 构建 dist（`build:example`）→ 打包签名（私钥来自仓库 secret `SPARK_PLUGIN_SIGNING_PRIVATE_KEY`）→ 重命名为 `spark-plugin-<id>-manifest.json/.sig/.pub.pem/-checksums.txt` → 上传 Release 资产；
- 上传后远端清单地址即 `.../releases/latest/download/spark-plugin-spark-example-manifest.json`（已写入 manifest 的 `package.updateManifestUrl`，指向 `welyin/spark`）。

## 官方插件发布（朋友圈 / AI 聊天，参数化 pipeline）

正式发布链路见 [plugin_decoupling §8](plugin_decoupling)，覆盖 `spark-moments` / `ai-chat`（`spark-example` 保留为开发示例，不纳入）。

- **workflow**：`code/.github/workflows/release-plugin.yml`，`pluginId` 参数化，复用打包/签名/上传逻辑；
- **触发（主路径）**：推送版本 tag 即发版——`git tag spark-moments-v0.2.0 && git push origin spark-moments-v0.2.0`（tag 形如 `<pluginId>-v<version>`，插件 id 从 tag 前缀解析，monorepo 规范一致）；
- **触发（备用）**：`workflow_dispatch` 手动输入 `pluginId`（choice：spark-moments / ai-chat）+ `tag` + 可选 `version`（tag 需已存在 Release）；
- **防呆校验**：仅允许官方插件 id；tag 前缀必须等于 pluginId；tag 版本号与 `plugins/<id>/manifest.json` 的 `version` 不一致时直接失败；
- **构建 dist**：按插件走 `build:moments` / `build:ai-chat`；
- **打包签名脚本**：`code/plugins/scripts/build-plugin-package.mjs`（`build-example-package.mjs` 泛化，按 `--pluginId` 读对应目录与 manifest，清单为 id/domain/version 兜底）：
  ```bash
  cd code/plugins
  node scripts/build-plugin-package.mjs --pluginId spark-moments \
    --version 0.2.0 --repository welyin/spark \
    --releaseTag spark-moments-v0.2.0
  # 或 npm run package:moments / package:ai-chat（本机联调；--version 缺省取 manifest）
  ```
- **仓库锚定声明**：`plugins/spark-moments/spark-plugin.json` 与 `plugins/ai-chat/spark-plugin.json`，`id` = monorepo 子路径仓库地址（`github.com/welyin/spark/plugins/<id>`），字段对齐 plugin-dist §2。

> 🔴 **发布前阻塞项（§8.3 遗留决策点）**：市场内置公钥与本机 `.secrets` 签名私钥**当前不对应**——官方插件发布资产由本机私钥签名，客户端若以内置公钥验签会失败。正式发布前须**统一项目方签名密钥对并更新内置公钥**（见 [plugin_system「市场信任链」](plugin_system) ⚠️ 已知待办）。本地联调可经 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 注入 `update-manifest.pub.pem` 内容临时验证。此决策点不阻塞 workflow 编写，但阻塞正式发版。

## 安装 / 升级 / 启停

前端 AppsPage → `window.electronAPI.pluginMarket.*` → Tauri 命令 `plugin_market_{list, check_updates, install, upgrade, set_enabled}` → Rust 市场服务：

1. 清单解析：本地 `dist-market` 优先 → 远端 URL（`http://` 拒绝，`file://` 本地读，其余 https）；
2. 验签 → 下载/复制 .spkg 到 `<app_data_dir>/plugins/<id>/packages/` → 逐文件校验 sha256/size；
3. 落状态：`grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)`，存 `<app_data_dir>/plugin-market-state.json`；
4. 启动对账：本地 bundle 验签通过 → 已安装；否则源码目录标记 `bundled-dev-source`。

仓库锚定与侧载安装同走此后半段（授权落状态），信任级别分别记为 `repo-anchored` / `sideloaded`（官方签名链为 `signed`）。端到端验证（file:// 真实产物 e2e，含 opt-in 命令）见 [测试体系](../../testing/testing)。

## 发版 checklist

插件版本号有**两处**需同步：

1. `plugins/spark-example/manifest.json` 的 `version` 与 `package.packageName`；
2. `app/src-tauri/src/market/catalog.rs` 的目录条目（`version` / `package.*`）。

（`app/src/api/index.ts` 的 `PLUGIN_CATALOG` 已从 manifest.json 自动派生，无需手改。）

随后 `npm run build:example && npm run package:example -- --version <x.y.z>` 打包，发 Release 触发 workflow 上传。

> 密钥提醒：市场内置公钥与本机 `.secrets` 私钥暂不对应，本地验证安装需注入 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM`（取 `update-manifest.pub.pem` 内容）。正式发布前统一密钥对。
