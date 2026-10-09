# A33 评审

评审对象：spark-plugin-cli 双产物构建工具链（`packages/spark-plugin-cli/` 新建；`plugins/scripts/build-plugin-package.mjs` 扩展 `--pluginDir`/`--sbom`；`plugins/package.json` 便捷脚本；`docs/protocol/plugins/plugin-dist.md` §9 增补）。

评审基准：manifest 增 `libraries: [{ repo, commit, hash }]` 仓库哈希锚定；双产物 = 安装包（依赖全量打进 + SBOM + 锚定签名）与库包（npm/git 引用，不自建包仓库）；设计依据 `code/docs/product/plugins/plugin-types.md` 组合节、`code/docs/architecture/plugins/runtime-and-trust.md` §4.1。

## 结论

**需修复**。工具链主体（哈希锁定、preflight fail-closed、SBOM 两载体、双产物形态、测试与文档线形）质量高、实测可复现；但有一处硬伤：**样例 fixture 的安装包并未真正把依赖打进去**——`sample-app/dist/views/main.js` 以相对路径引用 vendor 源码且路径本身就是错的，vendor/ 又不随 .spkg 打包，装出来的包运行即失败，与"依赖全量打进、运行时禁止外部拉取代码"的拍板口径正面冲突；且工具链对此类泄漏零防线。另有文档间口径漂移（runtime-and-trust §4.1 未同步新字段名）需同批处理。

## 实测记录（2026-10-09）

- `npm test`（packages/spark-plugin-cli）：3 个测试文件 20 用例全绿（vitest 0.34.6，经 `app/vitest.config.ts:31` 的 `../packages/**/*.test.ts` include 收编）。
- 手动复现：拷贝 `examples/sample-app` 到临时目录、清空 hash 删锁文件 → `lock` 复算哈希 `dcc28751…812f7`，与仓库提交值逐字节一致；`verify` 通过。
- `build --mode app`：产出 `.spkg` + `sbom.json` + `update-manifest.json/.sig/.pub.pem` + `plugin-checksums.txt`；Ed25519 签名用公钥验签通过；update-manifest assets 含 `package`+`sbom`，spkg `files[]` 内含 `sbom.json` 条目且内容与落盘 sbom.json 一致。
- `build --mode library`：产出 `sample-lib-0.1.0/`（package.json + manifest.json + sbom.json + dist/index.js）与同级 checksums 清单，逐文件 sha256 格式正确。
- **反证**：spkg `files[]` = `['manifest.json', 'views/main.js', 'sbom.json']`，无 vendor；`views/main.js` 内容为 `import { formatBytes } from '../vendor/github.com/spark-samples/sample-lib/index.js';`。

## 问题清单

### 硬伤

**H1. 样例安装包未全量打进依赖，且引用路径本身错误（违反拍板红线）**
- 依据：`packages/spark-plugin-cli/examples/sample-app/dist/views/main.js` 从 `dist/views/` 以 `../vendor/...` 引用库源码——相对该文件解析到 `dist/vendor/...`，该目录在工程内**不存在**（vendor 在工程根，正确写法也须是 `../../vendor/...`）。
- 更根本的是：`plugins/scripts/build-plugin-package.mjs` 的 `collectDistFiles` 只收 `dist/**`，vendor/ 永不进 .spkg（实测确认）。因此即使路径写对，安装后的包也是悬空 import，运行时即炸——这正是 plugin-dist §9.4 与 runtime-and-trust §4.1-3 明令禁止的形态（"运行时禁止外部拉取代码的既有红线不变"）。
- 注释自称"直接相对引用 vendor 副本以示意依赖来源"，但样例是规格的实证载体，实测产物恰好演示了反模式。真实插件靠 vite 把依赖内联进 bundle，样例没有这个构建步骤，于是"全量打进"在样例层面从未发生过。

### 不合理

**U1. 工具链对"全量打进"零校验，坏包可静默过 preflight + 签名**
- preflight（`src/cli.js:129`）只核验 manifest/锁文件/vendor 哈希，不检查 `dist/**` 产物是否残留指向 `vendor/` 或工程外路径的引用。H1 的坏包全程绿灯并带有效签名。哈希锁定保证的是"vendor 内容即所声明"，保证不了"声明的依赖真的进了包"。建议构建期对 dist 文本产物做静态扫描，发现对 `vendor/` 的相对 import/require 即拒（fail-closed）。

**U2. runtime-and-trust §4.1 与 plugin-dist §9 字段名/命令面不一致**
- §4.1 仍写 `"dependencies": [{ repo, commit, integrity }]`、`build --app` / `build --library`；plugin-dist §9 与实现为 `"libraries": [{ repo, commit, hash }]`、`build --mode app|library`。拍板口径（2026-10-09 decisions 档二-3）以后者为准，plugin-dist §9 头部也已注明来源，但 §4.1 未同步，两份架构文档互相矛盾，后续按 §4.1 实现的壳层/SDK 会拿错字段名。

**U3. 工作区混入非 A33 改动**
- `app/src/components/plugin/PluginIframeHost.vue`、`app/src/plugin/bridge-dispatcher.ts`、`app/src/tests/renderer/plugin-iframe-host-events.test.ts`、`docs/dev/plugin-development-guide.md`（§5.1 sdk.affairs 整节）属事务（affairs）功能线，与 A33 无关，同批提交会污染评审与回溯边界，应拆分提交。

**U4. vendor 树哈希的两处边界与文档措辞不闭合**
- `src/lockfile.js:53` 用默认 `Array.prototype.sort()`（UTF-16 码元序），文档（§9.2 与文件头注释）写"按码位升序"——含非 BMP 字符的文件名两者序不同，跨实现复算会分歧（纯 ASCII 场景无影响）。
- `walkFiles` 只收 `isFile()`，符号链接静默跳过：vendor 内含 symlink 时该文件不参与哈希，哈希覆盖不完整且无任何提示。

### 建议

**S1. 锁文件 `generatedAt` 每次 lock 都变**，内容不变也产生无谓 diff；建议仅在 libraries 变化时重写，或把时间戳挪到注释性字段并文档明示。
**S2. 反例测试可补**：build 路径的 `E_LOCK_MISSING`（现只测 readLock 直调）、sbom 资产 sha256 与落盘文件一致性断言、spkg `files[]` 不含 `vendor/` 断言（即 H1 的回归测试）。
**S3. `parseArgs`（`src/cli.js:46`）对末尾无值的 `--flag` 赋 `undefined`，`--help` 这类布尔旗会吞掉下一个参数**；当前用法面未暴露，建议后续改为显式布尔旗集合。
**S4. `packages/spark-plugin-cli/package.json` 无独立 devDependencies**，测试脚本硬依赖 `app/node_modules` 的 vitest（`cd ../../app && node node_modules/vitest/vitest.mjs`）；可工作但脆弱，建议在 README 或 package.json 注释中写明该前置。

### 确认无问题项（评审要点逐项核对）

- **哈希锁定正确性**：算法（逐文件 sha256 → `<hash>␣␣<path>\n` 拼接 → 整体 sha256）与 §9.2 逐字一致；路径统一 `/` 分隔、排序后拼接，无平台/遍历序不确定性（除 U4 边界）；lock 回填 manifest 按规范化 repo 匹配、保留作者原始写法，实测复算与提交值一致。
- **SBOM 完整性**：repo/commit/hash/files 四元组齐全，两载体（包内 files[] + 更新清单 kind:"sbom" 资产）内容同源一致，checksums 含 sbom.json 行。
- **安全面**：构建期不执行插件工程内任何代码（只读文件 + spawn 固定 packager 脚本）；`normalizeRepoId` 拒绝 `..`/反斜杠/空段，vendor 路径由规范化 repo 派生，无路径穿越；hash/commit/lock 核验全部 fail-closed（E_LIB_HASH / E_LOCK_MISSING / E_LOCK_MISMATCH / E_LIB_INTEGRITY 实测触发）。
- **文档线形**：plugin-dist §9.1–9.5 与实现逐字核对一致（字段名、错误码、锁文件线形、SBOM 线形、命令面、checksums 命名）；与 plugin-types.md 组合节（npm/git 引用、不自建包仓库）无冲突。唯一冲突在 runtime-and-trust §4.1（见 U2）。

## 建议修复方案

1. **H1（必修）**：给 sample-app 增加最小内联步骤（lock 前置脚本或手工）将 `formatBytes` 真实打进 `dist/views/main.js`（去 vendor import，函数体直接入 bundle），使 spkg 自洽可运行；同步更新样例注释说明"真实插件由 vite 内联"。
2. **U1（建议同批）**：`buildApp`/`buildLibraryPackage` 增加 dist 文本产物扫描，命中 `vendor/` 相对引用即 `E_DIST_NOT_SELFCONTAINED` 拒绝，并加正反用例（含 H1 回归）。
3. **U2（同批）**：把 runtime-and-trust §4.1 的 jsonc 与命令面改为 `libraries`/`hash`/`--mode`，或加一行"字段名以 plugin-dist §9 为准"的指针。
4. **U3**：提交时拆分 affairs 相关 4 文件到对应任务线。
5. **U4/S1–S4**：可下批处理——排序改码位比较（`Intl.Collator` 或码点比较器）或文档改口"UTF-16 码元升序"；vendor 遇 symlink 即拒；锁文件幂等写；补反例用例。

## 修复记录（2026-10-09，H1/U1/U2 已修复）

- **H1**：`examples/sample-app/dist/views/main.js` 去 vendor import，`formatBytes` 函数体真实内联进 bundle，注释改为"真实插件由 vite 内联、本样例手工内联同一份逻辑"。vendor 树未动，锁定哈希 `dcc28751…812f7` 不变。
- **U1**：新增 `src/dist-scan.js`（`assertDistSelfContained`），`buildApp`（cli.js）与 `buildLibraryPackage`（build-library.js）构建前扫描 dist 文本产物（.js/.mjs/.cjs/.jsx/.ts/.tsx/.vue/.html）的相对路径引用（静态 import / export-from / 动态 import() / require()）；命中 vendor/ 引用、越过 dist 根目录、或 dist 内目标不存在即 `E_DIST_NOT_SELFCONTAINED` 拒建。plugin-dist §9.4/§9.5 已补记该校验与错误码。
- **U2**：runtime-and-trust §4.1 jsonc 与正文改 `libraries: [{ repo, commit, hash }]`、`build --mode app|library`，§五/§六残留 dependencies/integrity 措辞同步；plugin-dist §9 核对本就与实现一致，无需改字段。

### 验证命令与输出要点

- `cd packages/spark-plugin-cli && npm test` → **3 个测试文件 22 用例全绿**（新增 3 例：H1 回归断言 spkg files[] 无 vendor 且 main.js 已内联；反例 vendor 引用必拒 E_DIST_NOT_SELFCONTAINED；反例越界引用/不存在目标 app+library 双路必拒）。
- 实跑样例双产物（临时目录副本）：
  - 负例：dist 放回 `../../vendor/...` 引用 → `build --mode app` 报 `E_DIST_NOT_SELFCONTAINED: views/main.js → ../../vendor/...（引用 vendor/，vendor 不随包分发）`，exit≠0；
  - `lock` 复算哈希 `dcc28751…812f7` 与提交值一致，`verify` OK；
  - `build --mode app` → 产出 .spkg + sbom.json + update-manifest.json/.sig/.pub.pem + plugin-checksums.txt；spkg `files[]` = `manifest.json, views/main.js, sbom.json`（无 vendor），main.js 含 `function formatBytes` 且无任何 import 引用；
  - `build --mode library` → `sample-lib-0.1.0/`（package.json + manifest.json + sbom.json + dist/）+ 同级 checksums 清单。
