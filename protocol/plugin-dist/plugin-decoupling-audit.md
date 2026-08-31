# 解耦改动协议守护核对清单

> 依据：`wiki/architecture/plugins/plugin_decoupling.md` §7「协议守护核对（不变项）」。
> 本文件为**只读核对**产物：逐条核对 §7 列出的字节级不变项对应的规格文件与关键字段，
> 确认解耦改动是否触碰线形；发现既有不一致记「已知偏移」，不改产品实现代码。
> 状态：2026-08-13 核对。

---

## §7 不变项 1：`plugin://` 与 `http://plugin.localhost` URL 线形

**规格权威**：`code/app/src-tauri/src/plugin_src.rs`（协议入口注释 + `handle_plugin_request` 解析），
前端引用侧 `code/app/src/plugin/source.ts`。

**两条线形**（字节级，服务端与前端共用同一形态）：

| 线形 | 形态 | 适用平台 | 服务端处理 |
|---|---|---|---|
| `plugin://localhost/<pluginId>/<path>` | 自定义 scheme | macOS/Linux/iOS | `handle_plugin_request` 按「host = localhost 时首段路径为 pluginId」解析 |
| `http://plugin.localhost/<pluginId>/<path>` | http 环回 | Windows/Android | wry 拦截 `http(s)://plugin.*` 后 revert 为 `plugin://localhost/...` 交给同一函数 |

**关键事实**：两条线形在解耦前后**逐字节一致**，未改动。

### `source.ts` platformSourceBaseUrl 改动专项核对

当前实现（`pluginSourceBaseUrl`，L47-55）：

```ts
const isWindows = navigator.userAgent.includes('Windows');
return isWindows ? `http://plugin.localhost/${encoded}` : `plugin://localhost/${encoded}`;
```

方案 §5.5 提议改为：

```ts
const isWindows = ua.includes('Windows');
const isAndroid = ua.includes('Android');
return (isWindows || isAndroid)
  ? `http://plugin.localhost/${encoded}`
  : `plugin://localhost/${encoded}`;
```

**明确结论**：
- ✅ **不改协议**。仅修正「哪个平台走哪条等价通路」的既有缺陷（Android 真机此前错误落入 `plugin://localhost/...` 分支）。
- ✅ 两条线形字符串（`http://plugin.localhost/${encoded}` / `plugin://localhost/${encoded}`）**均未改变**。
- ✅ 服务端 `handle_plugin_request`（`plugin_src.rs`）对两种 host 形态的解析逻辑不因前端分支调整而改动，`plugin_src.rs` 头注释早已把 Windows/Android 归为同一「非标准 scheme 不拦截」类别。
- ⚠️ 注意 `isTauri()` 分支（非 Tauri dev 走 `window.location.origin/plugin/`）保持不动，属开发链路，不在本不变项。

**结论**：此项不触碰字节级不变项，通过。

---

## §7 不变项 2：`.spkg` 容器格式

**规格权威**：`wiki/architecture/plugins/plugin_system.md`「包形态」「打包与签名」；
`plugin_src.rs` 容器读取（`SpkgContainer` / `read_from_spkg`）。

**线形**：`.spkg` 为 JSON 容器：

```json
{ "pluginId": "...", "domain": "plugin:<规范化 id>", "version": "...",
  "files": [ { "path": "...", "sha256": "<hex 小写>", "size": <int>, "contentBase64": "<base64>" } ] }
```

**关键字段**（字节级）：
- `files[]` 逐文件 `{ path, sha256, size, contentBase64 }`，`manifest.json` 为唯一事实源（含全部文件哈希）；
- `contentBase64` 为 base64（STANDARD 编码）；
- 服务端 `read_from_spkg` 按 `path` 精确匹配 + `contentBase64` base64 解码；
- `locate_installed_spkg` 服务前对整包做 sha256 复核（安全红线，方案 §4.2 明确**保留、不可削弱**）。

**解耦影响**：§4.2 仅删除「内置 dist」分支（`builtin_dist_roots`），`.spkg` 容器读取路径与线形**不触碰**。

**结论**：通过。

---

## §7 不变项 3：`spark-plugin.json` 声明字段与 monorepo 子路径规范

**规格权威**：`wiki/protocol/plugin-dist/plugin-dist.md` §1（id 语法/规范化）、§2（spark-plugin.json 字段）。

**关键字段**（§2.1 表）：`id` / `name` / `icon` / `summary` / `category` / `requires` / `version` / `releaseAssetPattern` / `permissions` / `mirrors` / `sdkVersion` / `supportedSpaces`。

**monorepo 子路径规范**：
- id = `host / owner / repo [ / sub-path ]`，sub-path 1–8 段，每段 `[a-z0-9._-]`，总长 ≤ 256 字节（§1.1）；
- release tag：有 sub-path 时 `<sub-path 最后一段>-v<version>`，无则 `v<version>`（§2.2）；
- `spark-plugin.json` 放置于 id 指向目录下，文件名固定，同内容作 release 资产（§2、§3.1）。

**解耦影响**：§8.2 为 `spark-moments` / `ai-chat` 各补一份 `spark-plugin.json`（id = 仓库地址 + monorepo 子路径），仅**新增**声明文件，不改字段定义与子路径规范。§4.1 保留 `PluginCatalogItem` / `PluginCatalogPackage` / `PluginRequires` 类型。

**结论**：通过。

---

## §7 不变项 4：`update-manifest.json` / `.sig` / `.pub.pem` / `plugin-checksums.txt` 产物与验签链

**规格权威**：`wiki/protocol/plugin-dist/plugin-dist.md` §5（update-manifest.json）、§4.2-4.3（验证/签名层）；
`wiki/architecture/plugins/plugin-release.md`「官方插件链路」产物清单；
`wiki/architecture/plugins/plugin_system.md`「打包与签名」「市场信任链」。

**产物清单**（字节级，`plugin-release.md` L47-53）：
- `update-manifest.json` —— 更新清单（字段见 plugin-dist §5：`pluginId` / `domain` / `manifestVersion` / `version` / `releaseTime` / `permissions` / `assets[]`）；
- `update-manifest.sig` —— Ed25519 分离签名（base64）；
- `update-manifest.pub.pem` —— 签名公钥；
- `plugin-checksums.txt` —— sha256 清单。

**验签链**（plugin-dist §4.2-4.3 + plugin_system「市场信任链」）：
- 有 `.sig` 必验（Ed25519 detached，`verify_ed25519_signature` 原语），失败 → `E_MANIFEST_SIG`；
- 无 `.sig` 走双源交叉 → `trust = "repo-anchored"`；
- 公钥：内置默认 + `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 环境覆盖（`@@` 分隔多枚）；
- `.spkg` 下载后逐字节 sha256 + size 校验。

**解耦影响**：§8.3 复用现有打包/签名逻辑（参数化 workflow），不改变任何产物格式与验签算法。
⚠️ 已知遗留决策点：内置公钥与本机 `.secrets` 私钥不对应，正式发布前须统一（见 plugin_system「已知待办」）——此为前提性问题，非线形变更，留待发布工程师处理。

**结论**：通过（前提：统一密钥对待办按 §8.3 处理）。

---

## §7 不变项 5：广播声明 topic `spark/plugin-announce/1.0.0` 与 PoW/TTL 字段

**规格权威**：`wiki/protocol/plugin-dist/plugin-announce.md`（§8.1-8.12）；
实现 `code/core/src/p2p/plugin_announce.rs`、`constants.rs`。

**关键常量核对（规格 vs 实现）**：

| 项 | 规格 | 实现 | 一致 |
|---|---|---|---|
| topic | `/spark/plugin-announce/1.0.0`（§8.1） | `PLUGIN_ANNOUNCE_TOPIC = "/spark/plugin-announce/1.0.0"`（constants.rs L221） | ✅ |
| TTL | 30 天 = 2,592,000,000 ms（§8.5，固定不可变） | `PLUGIN_ANNOUNCE_TTL_MS = 30*24*60*60*1000`（L227） | ✅ |
| 最大字节 | ≤ 48 KiB（§8.2） | `PLUGIN_ANNOUNCE_MAX_BYTES`（L225 处） | ✅ |
| PoW bits | 默认 20，可经 `P2pConfig.plugin_announce_pow_bits` 覆盖（§8.4） | 同上字段存在于 `P2pConfig`（node/mod.rs L96） | ✅ |
| relay 资历 | 72h（§8.6） | `PLUGIN_ANNOUNCE_RELAY_TENURE_MS`（node/mod.rs L98） | ✅ |
| 消息类型 | `"spark-plugin-announce"`（§8.2） | `PLUGIN_ANNOUNCE_TYPE`（plugin_announce.rs L28） | ✅ |

**PoW/TTL 字段（字节级）**：`pow.{bits,nonce}`、`ttl`、`timestamp` 均已落实，校验链（plugin-announce.md §8.10）包含 ttl 严格相等、PoW 前导零、Ed25519 签名等步骤。

**解耦影响**：解耦方案不触碰广播索引链路；§2.2 提及「广播索引探索」仅作为发现入口，索引层不得绕过仓库锚定验证（plugin-dist §7）。

**结论**：通过。

---

## 已知偏移（既有不一致，仅供后续核对，本核对不修改）

本次核对未发现「解耦改动引入」的协议线形漂移。既有待办/注意事项（非线形变更）：

1. **市场内置公钥与签名私钥不对应**（plugin_system.md「市场信任链」⚠️ + plugin-release.md L89）：
   本地验证需经 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 注入信任钥；正式发布官方插件前必须统一密钥对并更新内置公钥。**影响 §8 官方插件发布**，须在发布工程师执行前解决。
2. **repo 插件更新通路（update/upgrade）现只认内置目录**（plugin_system.md L240 + plugin_decoupling §4.5）：
   解耦 §4.5 将 `check_for_updates` 改为基于 `state.installed` 探测——这是**实现行为**修正，不改变 update-manifest 产物线形。
3. **视图加载 workaround**（plugin_system.md「包形态」L72）：当前壳层固定加载 `views/main.js`，视图分发在插件入口内完成，非 `views/<viewId>.js` 直载——属运行时行为，不属分发线形。

---

## 核对结论

- ✅ **一致**：§7 五项字节级不变项（URL 线形、.spkg 容器、spark-plugin.json、更新产物与验签链、广播 topic/PoW/TTL）在解耦方案中均不改变；实现与规格、常量核对一致。
- ✅ **`source.ts` 平台分支改动不改协议**：仅修正 Android 平台选择通路的既有 bug，两条 URL 线形逐字节不变，服务端解析逻辑不受影响。
- 🔴 **唯一前置阻断（非线形）**：官方插件发布（§8）须先统一签名密钥对并更新内置公钥，否则客户端验签失败。此为遗留决策点，非协议线形漂移。
