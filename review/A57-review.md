# A57 评审

评审对象：桥握手 ctx 注入 appVersion / platform / shellVersion（架构任务 A57，基准 wiki/product/bootstrap-plugins/decisions.md 档二-9）。
评审方式：只评审不改代码。实跑 `vitest run src/tests/renderer/plugin-shell-env.test.ts src/tests/renderer/plugin-iframe-host.test.ts ../packages/plugin-sdk/tests/bridge.test.ts`（55/55 通过）与 `npm run typecheck`（通过）。

## 结论

**通过，可合并。** 实现与档二-9 拍板口径一致：三字段一律壳层生成、插件只读、低敏免权限、可选降级；测试正反覆盖到位。无阻断性硬伤。有 1 处版本双源漂移隐患（问题 1）与若干口径/覆盖建议，可合并后跟进或顺手修。

五个评审要点逐项核对：

1. **字段来源可信性 ✅**：hello 信封只携 sdkVersion/pluginId/viewId（packages/plugin-sdk/src/bridge/protocol.ts:43-50），插件无环境信息上报通道；宿主直接下发 `options.ctx`（bridge/host.ts:230），三字段由壳层 `app/src/plugin/shell-env.ts` 生成，插件不可伪造。UA 判定顺序正确（Android 先于 Linux、iOS 先于 macOS，避开子串误中），但存在已知误判边界（问题 2）。
2. **兼容性 ✅**：三字段均可选；信封层 `parseBridgeMessage` 对 ctx 仅校验 `isRecord`，不透明透传（protocol.ts:231-234），旧壳层不注入→新插件读 `undefined` 降级（有测试），新壳层→旧插件（不读新字段）天然无感。
3. **隐私面 ✅**：仅版本号 + 平台大类，粒度最小；未进 manifest permissions 与 bridge-dispatcher CALL_PERMISSIONS（ctx 本就不是调用面），守住「免权限、不占权限位」拍板。
4. **测试正反覆盖 ✅（一处缺口）**：正向注入（shell-env 单测、iframe-host 组件断言、bridge 透传 + JSON 往返）、反向降级（旧壳层无字段不崩溃）均有；message-card 路径无断言（问题 3）。
5. **文档一致性 ✅（一处口径过满）**：docs/dev/plugin-development-guide.md 已补 A57 段落，与 decisions.md 一致；「同源」表述过满（问题 4）。

## 问题清单

### 硬伤

无。

### 不合理

1. **shellVersion 与握手 sdkVersion 双源硬编码，存在漂移隐患**。`shell-env.ts:20` 硬编码 `SHELL_SDK_CONTRACT_VERSION = '1'`，而握手实际下发的 `ready.sdkVersion` 来自 `manifest?.sdkVersion ?? '1'`（PluginIframeHost.vue:313、AppMessageCard.vue:134，经 host.ts:88 `options.sdkVersion ?? '1'`）。当前 `isSdkVersionCompatible` 要求精确相等且 manifest 均为 '1'，两值碰巧一致；一旦契约版本演进（如 '2'）且兼容矩阵放宽，同一次握手里 `ready.sdkVersion='2'` 而 `ctx.shellVersion='1'`，两个「契约版本」自相矛盾，插件采集到的壳版本失真。注释虽写「与 host.ts 默认口径一致」，但两处独立字面量无编译期约束保证同步。

2. **UA 平台判定的可靠性边界未在文档中声明**。iPadOS 13+ 默认桌面模式 UA 为 `Macintosh; Intel Mac OS X…`，会被判为 `macos` 而非 `ios`；Tauri 各端 WebView 的 UA 口径随系统/版本变化。作为「问题反馈采集」用途误判可接受，但 dev guide 只写「壳层 userAgent 判定口径」，未提示「UA 粗判、仅作参考、勿作功能门控」，后续插件作者可能误用于逻辑分支。

### 建议

3. **AppMessageCard.vue 接线缺测试**：ctx 注入断言只加了 PluginIframeHost 路径（plugin-iframe-host.test.ts:190-200），message-card 是 `withPluginShellEnv` 的第二调用点，建议补一条同等断言。

4. **「appVersion 与 tauri.conf.json / updater currentVersion 同源」表述过满**：`shell-env.ts` 取 `app/package.json` 的 version，tauri.conf.json:version 是另一个需手工同步的字段（当前同值 0.2.1，已核对）。一旦两者漂移，反馈采集的版本即与 updater 口径脱节。注释/文档建议改为「须与 tauri.conf.json version 保持一致（当前手工同步）」。

5. **工作区混入 A57 之外改动**：`plugins/package.json` 新增 `build:git-repo` 脚本与未跟踪的 `plugins/spark-git-repo/` 目录与本任务无关，提交时应拆分，避免评审与回溯噪音。

6. **先例记录（无需处理）**：`shell-env.ts` 是 app/src 内首次直接 `import { version } from '../../package.json'`；`resolveJsonModule` 已开启、Vite 支持 JSON 命名导出，typecheck 与测试均通过。

## 建议修复方案

1. **消除 shellVersion 双源**：`withPluginShellEnv` 增第二形参 `sdkVersion`，由两个调用点把已算出的 `manifest?.sdkVersion ?? '1'` 同一值传入（保证 ctx.shellVersion ≡ ready.sdkVersion）；或将注入下沉到 `createBridgeHost` 内部（host 发 ready 时把 `hostSdkVersion` 合入 ctx），SDK 包内单点收口。后者更彻底，但改动面略大，二选一即可。
2. **文档补可靠性边界**：dev guide A57 段落加一句「platform 为 UA 粗判（iPadOS 桌面模式判为 macos 等已知边界），仅作反馈采集参考，不得用于功能门控」。
3. **补 message-card 测试**：在 AppMessageCard 既有测试（或新建）中断言 `createBridgeHost` 收到的 ctx 含三字段，与 iframe-host 测试同口径。
4. **注释口径收窄**：`shell-env.ts` 与 index.ts 中「同源」改为「同值约定，发版时须与 tauri.conf.json version 同步」；有条件可加一条 CI/脚本断言两文件 version 相等。
5. **提交拆分**：A57 提交剔除 `plugins/package.json` 的 `build:git-repo` 行与 `plugins/spark-git-repo/`，归其所属任务提交。
