# 签名与密钥管理

Spark 发布体系使用两套签名方案，互不共用。

| 用途 | 算法 | 私钥存储 | 公钥存储 |
|---|---|---|---|
| 桌面端 updater 签名 | minisign | GitHub Secret `TAURI_SIGNING_PRIVATE_KEY` | `tauri.conf.json` → `plugins.updater.pubkey` |
| 插件 manifest 签名 | Ed25519 | GitHub Secret `SPARK_PLUGIN_SIGNING_PRIVATE_KEY` | Release 资产 `*-manifest.pub.pem` |

---

## 一、桌面端 minisign 签名

Tauri updater 内建 minisign 方案：私钥签名 updater 资产，公钥内置于应用，客户端自动验签。

### 1.1 密钥生成

```bash
# 生成 minisign 密钥对
npx tauri signer generate \
  --password <强密码> \
  -w <workspace>/.secrets/spark-updater-signing.key

# 输出：私钥 spark-updater-signing.key + 公钥 spark-updater-signing.pub
```

### 1.2 私钥配置

**GitHub Secrets**（仓库 → Settings → Secrets and variables → Actions）：

| Secret 名 | 值 | 来源 |
|---|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | 私钥文件全文 | `<workspace>/.secrets/spark-updater-signing.key` 的内容 |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 私钥密码 | 生成时设置的密码 |

**本机**：放在 `<workspace>/.secrets/`（由 `.gitignore` 排除），手动签名时使用。

### 1.3 公钥配置

公钥写入 `app/src-tauri/tauri.conf.json`：

```json
"plugins": {
  "updater": {
    "pubkey": "dW50cnVzdGVkIGNvbW1lbnQ6IG1pbmlzaWduIHB1YmxpYyBrZXk6IC4uLg=="
  }
}
```

公钥是应用构建时嵌入的，更换密钥对后需**发新版**才能让存量客户端信任新签名。

### 1.4 签名流程

CI 中由 `tauri-apps/tauri-action@v0` 自动完成：读取 secret → 构建各平台包 → 对 updater 资产签名 → 生成 `latest.json`（含各平台 `url` + `signature` + `pub_date`）。

本机手动签名：
```bash
npx tauri signer sign \
  --private-key <workspace>/.secrets/spark-updater-signing.key \
  --password $(cat <workspace>/.secrets/spark-updater-signing.password) \
  path/to/Spark.app.tar.gz
```

---

## 二、插件 Ed25519 签名

插件发布走 Ed25519 签名：私钥签名 `update-manifest.json`，公钥随 Release 发布，客户端安装时验签。

### 2.1 密钥生成

```bash
# 生成 Ed25519 密钥对 (PKCS#8 PEM)
openssl genpkey -algorithm Ed25519 -out spark-update-signing-private-key.pem

# 导出公钥 (核对用途)
openssl pkey -in spark-update-signing-private-key.pem -pubout
```

### 2.2 私钥配置

**GitHub Secrets**：

| Secret 名 | 值 | 来源 |
|---|---|---|
| `SPARK_PLUGIN_SIGNING_PRIVATE_KEY` | PEM 私钥全文 | `<workspace>/.secrets/spark-update-signing-private-key.pem` 的内容 |

**本机**：打包脚本 `build-example-package.mjs` 按优先级读取：
1. 环境变量 `SPARK_PLUGIN_SIGNING_PRIVATE_KEY`（CI 路径）
2. `<workspace>/.secrets/spark-update-signing-private-key.pem`（新约定）
3. `<workspace>/desktop/.secrets/spark-update-signing-private-key.pem`（旧仓库约定，只读沿用）

### 2.3 公钥配置

公钥作为 **Release 资产**发布（`spark-plugin-<id>-manifest.pub.pem`），不内置到客户端。市场服务安装插件时下载校验。

### 2.4 签名流程

`build-example-package.mjs` 流程：
1. 读取私钥 → `createPrivateKey(pem)`
2. 对 `update-manifest.json` 文本做 Ed25519 `sign(null, manifestBuffer, privateKey)` → base64 写入 `.sig`
3. 从私钥导出公钥 `createPublicKey(privateKey).export({ type: 'spki', format: 'pem' })` → 写入 `.pub.pem`

---

## 三、密钥轮换

桌面端一个密钥对，插件用一个密钥对。轮换流程：

### 3.1 桌面端轮换

1. **生成新密钥对**（见 §1.1）
2. **更新 GitHub Secrets**：替换 `TAURI_SIGNING_PRIVATE_KEY` 和 `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`
3. **更新公钥**：修改 `tauri.conf.json` → `plugins.updater.pubkey` 为新公钥
4. **发新版**：新版本内嵌新公钥，旧版本客户端无法用新公钥验签旧版本的 delta 更新 → **首次发布建议不带 delta，仅全量包**
5. **本地备份旧密钥**（至少保留到旧版本客户端全部升级完毕）

### 3.2 插件轮换

1. **生成新密钥对**（见 §2.1）
2. **更新 GitHub Secret**：替换 `SPARK_PLUGIN_SIGNING_PRIVATE_KEY`
3. **发新版**：新 `.pub.pem` 随 Release 发布
4. **客户端侧**：安装时按 `update-manifest.pub.pem` 验签即可，公钥随包走，无存量兼容问题

---

## 四、泄露处置

### 确认泄露后

1. **立即吊销**：删除 GitHub 上的对应 secret，使 CI 流水线无法用泄露密钥签名
2. **轮换密钥**：按 §3 流程生成新密钥对
3. **发紧急新版**：
   - 桌面端：发新版内嵌新公钥，同时删除旧 `desktop-latest` release 中旧签名资产（防止降级攻击）。旧版本客户端无法自动更新到新版，需引导用户手动下载
   - 插件：发新版附带新签名，删除旧 Release 中旧签名资产
4. **登记**：在本文末的登记表记录日期、泄露范围、处置措施（不记密钥值）

---

## 五、泄露/轮换登记

| 日期 | 密钥 | 事件类型 | 处置 |
|---|---|---|---|
| — | — | — | — |

---

## 六、安全注意事项

- 私钥**绝不提交到仓库**（`.secrets/` 已在 `.gitignore`，GitHub Secrets 仅 CI 可读且日志自动脱敏）
- 打包签名脚本中私钥只通过**环境变量**或**本地只读文件**读取，不通过命令行参数传递（避免 `ps` 泄露）
- 桌面端 minisign 密码与私钥分开存储（两个 Secret）
- 换密钥对后**保留旧公钥对应的私钥至少一个发布周期**，用于排查签名问题
