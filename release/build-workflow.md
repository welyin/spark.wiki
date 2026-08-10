# 构建与发布流程

> 基于 `code/.github/workflows/` 下 3 条发布流水线的操作手册。本文档面向维护者：介绍触发方式、执行步骤、产物去向、排障要点。

---

## 总览

| 流水线 | 文件 | 触发方式 | 用途 |
|---|---|---|---|
| Bump Desktop Version | `bump-desktop-version.yml` | `workflow_dispatch` 手动 | 改版本文件 + 打 tag + 触发发布 |
| Release Spark Desktop | `release-spark-desktop.yml` | push `desktop-v*` tag / 手动 | 构建 macOS + Windows 包，minisign 签名，上传 Release |
| Release Plugin Spark Example | `release-plugin-spark-example.yml` | push `v*` tag / 手动 | 构建插件 dist，Ed25519 签名，上传 Release |

tag 前缀分开：**桌面用 `desktop-v*`**，**插件用 `v*`**，两条流水线互不误触发。

---

## 一、桌面端发版（两阶段）

### 阶段 1：Bump Desktop Version

**触发**：Actions 页面 → "Bump Desktop Version" → Run workflow，输入新版本号（如 `0.2.1`，不带 `v` 前缀）。

**执行步骤**：

1. **校验版本号格式** — 必须 `x.y.z`，已存在的 `desktop-v*` tag 拒绝重打。
2. **修改三处版本文件** — 各自替换首个 `version` 行：
   - `app/package.json`（`"version": "0.2.1"`）
   - `app/src-tauri/tauri.conf.json`（`"version": "0.2.1"`）
   - `app/src-tauri/Cargo.toml`（`version = "0.2.1"`）
3. **提交 + 打 tag + push** — commit message `chore(release): desktop bump <version>`，tag 名 `desktop-v<version>`，push 到 `main` 分支。
4. **显式触发发布流水线** — `gh workflow run release-spark-desktop.yml -f "tag=desktop-v<version>"`。

**幂等性**：版本号已与当前一致时跳过文件修改，仅补 tag + 触发发布（用于首发或重发当前版本）。

**为什么不用 tag push 自动触发发布流水线**：GitHub 的 `GITHUB_TOKEN` 推送的 commit/tag 不会递归触发 `on:push` 工作流，所以最后一步用 `gh workflow run` 显式 dispatch。

**权限**：`contents: write`（推 tag）、`actions: write`（触发其他工作流）。

---

### 阶段 2：Release Spark Desktop

**触发**：
- **自动**：push `desktop-v*` tag（日常通过 Bump Desktop Version 产生）
- **手动**：Actions 页面手动 run，需指定 tag（如 `desktop-v0.2.0`）

**Job 1：build-desktop-release**（matrix `macos-latest` × `windows-latest`）

| 步骤 | 说明 |
|---|---|
| 校验 tag 版本 | `push` 触发时：tag 提取的版本号与 `tauri.conf.json` 版本必须一致，不一致直接失败（防 tag/版本脱钩） |
| Setup Node.js 20 | `actions/setup-node@v4` |
| Setup Rust | `dtolnay/rust-toolchain@stable` + `Swatinem/rust-cache@v2`（缓存 `app/src-tauri`） |
| 安装依赖 | `npm ci --prefix app` |
| 构建 + 签名 | `tauri-apps/tauri-action@v0`：构建各平台包 → minisign 签名 updater 资产 → 生成 `latest.json` → 创建 **draft** Release |

`tauri-action` 自动处理：
- Windows：`.msi` / `.nsis` 安装包 + 对应的 `.zip` 和 `.sig`
- macOS：`.dmg` + `.app.tar.gz` + 对应的 `.sig`
- 生成 `latest.json`（含各平台的 `url` / `signature` / `pub_date`）
- 创建的 Release 为 **draft**（需手动 publish 或后续脚本 publish）

**Job 2：mirror-desktop-latest**（依赖 build-desktop-release 完成，`ubuntu-latest` 单次执行）

目的：把 updater 资产（`latest.json` + 各平台包）镜像到滚动 release `desktop-latest`，并将 `latest.json` 里的下载 URL 改写指向 `desktop-latest`。

- 客户端 `tauri-plugin-updater` 的更新端点固定为 `https://github.com/welyin/spark/releases/download/desktop-latest/latest.json`
- 滚动 release 避免了 `/releases/latest` 别名被插件流水线的 release 抢占
- 首次运行若 `desktop-latest` release 不存在则自动创建

**Secrets**（需在仓库 Settings → Secrets and variables → Actions 中配置）：

| Secret | 内容 |
|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | minisign 私钥全文（对应本机 `.secrets/spark-updater-signing.key`） |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 私钥密码（对应本机 `.secrets/spark-updater-signing.password`） |

公钥已内置于 `tauri.conf.json` → `plugins.updater.pubkey`，无需单独配置。

**权限**：`contents: write`。

---

### 桌面端手动发布（CI 不可用时兜底）

```bash
# 1. 本地构建
cd app && npm run tauri build -- --bundles app,msi

# 2. 对产物签名（Tauri updater signer）
npx tauri signer sign \
  --private-key <workspace>/.secrets/spark-updater-signing.key \
  --password $(cat <workspace>/.secrets/spark-updater-signing.password) \
  src-tauri/target/release/bundle/macos/Spark.app.tar.gz
npx tauri signer sign \
  --private-key <workspace>/.secrets/spark-updater-signing.key \
  --password $(cat <workspace>/.secrets/spark-updater-signing.password) \
  src-tauri/target/release/bundle/msi/Spark_0.2.1_x64_en-US.msi.zip

# 3. 手拼 latest.json（参考 https://v2.tauri.app/plugin/updater/）
# 结构：{ version, notes, pub_date, platforms: { "darwin-aarch64": { url, signature }, ... } }

# 4. 上传 latest.json 与各平台包到 GitHub Release
```

---

## 二、插件发版（单阶段）

**触发**：

| 方式 | 操作 | 说明 |
|---|---|---|
| **主路径** | `git tag v0.2.0 && git push origin v0.2.0` | 推送 `v*` tag → 自动创建 Release、构建、签名、上传，全程无网页操作 |
| 备用 | Actions 页面手动 dispatch | 需指定 tag / version / pluginId（Release 需已存在） |

**执行步骤**：

1. **解析变量** — 从 tag 提取 version（去掉 `v` 前缀），pluginId 默认 `spark-example`
2. **防呆校验** — `push` 触发时：tag 版本与 `plugins/<id>/manifest.json` 的 `version` 必须一致，不一致直接失败
3. **安装依赖** — `npm ci --prefix app`（插件构建复用 app 工具链）
4. **构建 dist** — `npm run build:example --prefix plugins`（vite ESM bundle + manifest）
5. **打包签名** — `node plugins/scripts/build-example-package.mjs`：
   - 收集 `dist/` 全量文件 → 生成 `.spkg` JSON 包
   - 生成 `update-manifest.json`
   - Ed25519 私钥签名 → `update-manifest.sig`
   - 导出公钥 → `update-manifest.pub.pem`
   - 生成 sha256 校验清单 → `plugin-checksums.txt`
6. **重命名资产** — 所有资产加 `spark-plugin-<id>-` 前缀，便于识别
7. **上传 Release** — 使用 `softprops/action-gh-release@v2`，自动生成 release notes

**Secrets**：

| Secret | 内容 |
|---|---|
| `SPARK_PLUGIN_SIGNING_PRIVATE_KEY` | Ed25519 私钥 PEM 全文 |

**权限**：`contents: write`。

**产物清单**（上传到 Release 的资产）：

| 文件 | 说明 |
|---|---|
| `spark-plugin-spark-example-<version>.spkg` | 插件包（JSON，含 base64 编码的 dist 全量） |
| `spark-plugin-spark-example-manifest.json` | 更新清单（市场服务消费） |
| `spark-plugin-spark-example-manifest.sig` | Ed25519 分离签名（base64） |
| `spark-plugin-spark-example-manifest.pub.pem` | 签名公钥（SPKI PEM） |
| `spark-plugin-spark-example-checksums.txt` | sha256 校验清单 |

---

## 三、插件打包脚本详解

位置：`code/plugins/scripts/build-example-package.mjs`

命令行用法：
```bash
cd code/plugins
npm run build:example                              # vite 构建 dist
npm run package:example                            # 打包签名（默认参数）
# 或带参数：
node plugins/scripts/build-example-package.mjs \
  --pluginId spark-example \
  --version 0.2.0 \
  --repository welyin/spark \
  --releaseTag v0.2.0 \
  --outputDir app/dist-market/plugins/spark-example
```

参数说明：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--pluginId` | `spark-example` | 插件 id |
| `--pluginDomain` | `plugin:spark-example` | 插件域 |
| `--version` | `0.1.3` | 版本号（自动去 `v` 前缀） |
| `--repository` | `GITHUB_REPOSITORY` 或空 | GitHub 仓库（`owner/repo`），用于构造资产下载 URL |
| `--releaseTag` | 空 | Release tag，用于构造资产下载 URL |
| `--outputDir` | `app/dist-market/plugins/<pluginId>` | 产物输出目录 |

私钥读取优先级：
1. 环境变量 `SPARK_PLUGIN_SIGNING_PRIVATE_KEY`（CI 使用）
2. `<workspace>/.secrets/spark-update-signing-private-key.pem`（本地新约定）
3. `<workspace>/desktop/.secrets/spark-update-signing-private-key.pem`（旧仓库约定，只读沿用）

---

## 四、发版 checklist

### 桌面端

1. 确认 `tauri.conf.json` 中的 `pubkey` 与仓库 secret 的私钥配对
2. 确认 `TAURI_SIGNING_PRIVATE_KEY` 和 `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` 两个 secret 已配置
3. Actions → Bump Desktop Version → 输入版本号（如 `0.2.1`）→ Run
4. 等待 Release Spark Desktop 流水线完成
5. 检查 draft release 资产完整性 → Publish release
6. 验证 `desktop-latest` release 的 `latest.json` 可访问

### 插件

1. 同步两处版本号：
   - `plugins/spark-example/manifest.json` → `version` + `package.packageName`
   - `app/src-tauri/src/market/catalog.rs` → 目录条目的 `version` / `package.*`
   - （`app/src/api/index.ts` 的 `PLUGIN_CATALOG` 已从 manifest 自动派生，无需手改）
2. 本地验证：`npm run build:example && npm run package:example`
3. 确认 `SPARK_PLUGIN_SIGNING_PRIVATE_KEY` secret 已配置
4. 打 tag：`git tag v0.2.0 && git push origin v0.2.0`
5. 检查 Release 资产是否齐全（5 个文件）

---

## 五、常见问题

### 桌面端

**Q: "tag 版本与 tauri.conf.json 版本不一致" 报错**
A: 不要手动打 `desktop-v*` tag——用 "Bump Desktop Version" workflow 自动处理版本同步。

**Q: 发布后客户端检测不到更新**
A: 检查 `desktop-latest` release 的 `latest.json` 是否包含正确的平台 URL。确认 `tauri.conf.json` 的 `endpoints` 指向 `desktop-latest`。

**Q: 本地 `tauri build` 产物如何签名**
A: 使用 `npx tauri signer sign` 命令（见上方"手动发布兜底"章节）。

### 插件

**Q: "tag 版本与 manifest.json 版本不一致" 报错**
A: 先更新 `plugins/spark-example/manifest.json` 的 `version` 字段，再打 tag。

**Q: 本地打包签名的产物安装验签失败**
A: market 内置公钥与本机 `.secrets` 私钥可能不对应。本地验证安装需注入 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM`（取 `update-manifest.pub.pem` 内容）。
