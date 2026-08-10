# 发布产物清单

每次发版产出的文件、平台、签名方式与分发渠道一览。

---

## 一、桌面端产物（Release Spark Desktop）

### 发布位置

- **版本 Release**：`https://github.com/welyin/spark/releases/tag/desktop-v<version>`（draft，需手动 publish）
- **滚动更新源**：`https://github.com/welyin/spark/releases/tag/desktop-latest`（自动维护，客户端更新端点）

### 产物列表

#### macOS（`macos-latest` runner 构建）

| 文件 | 说明 |
|---|---|
| `Spark_<version>_aarch64.dmg` | Apple Silicon DMG 安装包 |
| `Spark_<version>_aarch64.app.tar.gz` | Apple Silicon updater 资产（.tar.gz） |
| `Spark_<version>_aarch64.app.tar.gz.sig` | updater 资产 minisign 签名 |
| `Spark_<version>_x64.dmg` | Intel DMG 安装包（若支持） |
| `Spark_<version>_x64.app.tar.gz` | Intel updater 资产 |
| `Spark_<version>_x64.app.tar.gz.sig` | updater 资产签名 |

#### Windows（`windows-latest` runner 构建）

| 文件 | 说明 |
|---|---|
| `Spark_<version>_x64_en-US.msi` | MSI 安装包 |
| `Spark_<version>_x64_en-US.msi.zip` | MSI 打包 zip（updater 资产） |
| `Spark_<version>_x64_en-US.msi.zip.sig` | updater 资产 minisign 签名 |
| `Spark_<version>_x64-setup.exe` | NSIS 安装包 |
| `Spark_<version>_x64-setup.nsis.zip` | NSIS 打包 zip（updater 资产） |
| `Spark_<version>_x64-setup.nsis.zip.sig` | updater 资产签名 |

#### 公共

| 文件 | 说明 |
|---|---|
| `latest.json` | updater 清单（含 version / pub_date / 各平台 url + signature） |

### 分发渠道

| 渠道 | 说明 |
|---|---|
| GitHub Release（版本号） | 每次发版的正式 Release，手动 publish 后公开 |
| GitHub Release（desktop-latest） | 滚动 release，仅存放 updater 资产，客户端更新端点固定指向此处 |
| 应用内更新 | `tauri-plugin-updater` 轮询 `desktop-latest/latest.json` → 下载对应平台包 → 验签 → 安装 |

---

## 二、插件产物（Release Plugin Spark Example）

### 发布位置

`https://github.com/welyin/spark/releases/tag/v<version>`

### 产物列表

| 文件 | 说明 | 用途 |
|---|---|---|
| `spark-plugin-spark-example-<version>.spkg` | JSON 插件包 | 市场服务下载安装，含 dist 全量文件的 base64 编码 |
| `spark-plugin-spark-example-manifest.json` | 更新清单 | 市场服务解析，含插件 id / version / assets 列表 / 下载 URL |
| `spark-plugin-spark-example-manifest.sig` | Ed25519 签名 | 市场服务验签，确认 manifest 未被篡改 |
| `spark-plugin-spark-example-manifest.pub.pem` | Ed25519 公钥（SPKI PEM） | 市场服务核对信任链 |
| `spark-plugin-spark-example-checksums.txt` | sha256 校验清单 | 安装后逐文件校验完整性 |

### `.spkg` 包结构

```json
{
  "pluginId": "spark-example",
  "domain": "plugin:spark-example",
  "version": "0.2.0",
  "files": [
    {
      "path": "manifest.json",
      "sha256": "abc123...",
      "size": 1024,
      "contentBase64": "eyJuYW1lIjo..."
    },
    {
      "path": "index.js",
      "sha256": "def456...",
      "size": 2048,
      "contentBase64": "Y29uc29sZS5sb2co..."
    }
  ]
}
```

### `update-manifest.json` 结构

```json
{
  "pluginId": "spark-example",
  "domain": "plugin:spark-example",
  "manifestVersion": 1,
  "version": "0.2.0",
  "releaseTime": "2025-07-15T10:30:00.000Z",
  "assets": [
    {
      "kind": "package",
      "fileName": "spark-plugin-spark-example-0.2.0.spkg",
      "url": "https://github.com/welyin/spark/releases/download/v0.2.0/spark-plugin-spark-example-0.2.0.spkg",
      "sha256": "abc123...",
      "size": 12345
    }
  ]
}
```

### 分发渠道

| 渠道 | 说明 |
|---|---|
| GitHub Release | 正式发布，Release 资产 |
| 广播索引 | gossipsub `/spark/plugin-announce/1.0.0`，PoW + TTL 30 天，懒惰核查后进入市场探索页 |
| 仓库锚定安装 | 市场页输入仓库地址 → 解析 `spark-plugin.json` → 按 URL 模板拉取资产 |
| .spkg 侧载 | 市场页导入本地 `.spkg` 文件，trust=`sideloaded` |

---

## 三、产物命名规则

### 桌面端

命名由 `tauri-action` 自动生成，格式：`<ProductName>_<version>_<arch>.<ext>`

示例：`Spark_0.2.1_x64_en-US.msi`、`Spark_0.2.1_aarch64.dmg`

### 插件

命名规则定义在 `spark-plugin.json` → `release.assetNaming`：

```json
"release": {
  "assetNaming": "spark-plugin-spark-example-<version>.spkg",
  "updateManifestAsset": "spark-plugin-spark-example-manifest.json",
  "signatureAsset": "spark-plugin-spark-example-manifest.sig"
}
```

重命名步骤在 CI 中执行（原始名为 `update-manifest.*`，加上 `spark-plugin-<id>-` 前缀以区分不同插件）。

---

## 四、产物校验

### 桌面端

- 客户端 `tauri-plugin-updater` 内建：下载 `latest.json` → 比对版本 → 下载对应平台包 → minisign 公钥验签 `.sig` → 安装
- 不提供独立校验命令（内建于应用更新逻辑）

### 插件

安装时校验链：

1. 下载 `update-manifest.json` + `update-manifest.sig` + `update-manifest.pub.pem`
2. Ed25519 公钥验签 manifest（确认未篡改）
3. 按 manifest 中 `assets[].url` 下载 `.spkg`
4. 逐文件校验 sha256 + size（与 `.spkg` 内 `files[]` 比对）

附加：`plugin-checksums.txt` 提供 `.spkg` 与 `update-manifest.json` 的 sha256，用于离线核对。
