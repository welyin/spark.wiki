# 整仓回归验证报告（5 个并行修复任务后）

- 日期：2026-10-07
- 范围：`plugins/ai-chat`、`spark-moments`、`spark-chat`、`spark-contacts`、`spark-affairs`、`spark-verify-hoa`、`packages/plugin-sdk`、`app/src/plugin/bridge-dispatcher.ts`、`app/src/components/plugin/PluginIframeHost.vue` 及对应测试
- 性质：只验证不修复。本轮未改动任何代码文件（唯一写操作 = 本报告）。
- 内核 Rust 侧未改动，按任务约定未跑 cargo。

## 总结

| 步骤 | 命令 | 结果 |
|---|---|---|
| 1. app 全量单测 | `app: npm run test:unit`（vitest run） | ✅ 120 文件 / 900 测试全通过（21.5s） |
| 2. app 类型检查 | `app: npm run typecheck`（vue-tsc --noEmit） | ✅ 通过，无输出 |
| 3. 插件测试 | 见下表（app vitest 按名过滤） | ✅ 6 插件全部通过 |
| 3. 插件构建 | 各插件 `vite build`（等价命令） | ✅ 6 插件全部成功 |
| 3. 插件类型检查 | 各插件 `vue-tsc --noEmit -p tsconfig.json`（用 app 的 vue-tsc 直跑） | ⚠️ spark-moments 2 处、spark-contacts 1 处 TS 错误，**均已用 git stash 证实为 HEAD 既有问题** |
| 4. plugin-sdk | 按其 package.json | 无 scripts（纯类型包，main 直指 `src/index.ts`），无可跑命令；其类型由 app/插件的 typecheck 间接覆盖（均通过） |

## 逐项记录

### 1. app vitest 全量

```
cd app && npm run test:unit
Test Files  120 passed (120)
     Tests  900 passed (900)
  Duration  21.49s
```

vitest.config.ts 的 include 含 `../plugins/**/*.test.ts`、`../packages/**/*.test.ts`，故全量跑已覆盖全部插件与 SDK 测试。

### 2. app typecheck

`npm run typecheck`（`vue-tsc --noEmit || tsc --noEmit`）无任何错误输出，通过。

### 3. 六个插件

测试（从 app 目录 `node node_modules/vitest/vitest.mjs run <插件名>`，与 F2/F3 做法一致）：

| 插件 | 测试文件 | 测试数 | 结果 |
|---|---|---|---|
| ai-chat | 5 | 36 | ✅ |
| spark-moments | 4 | 80 | ✅ |
| spark-chat | 5 | 32 | ✅ |
| spark-contacts | 3 | 17 | ✅ |
| spark-affairs | 4 | 65 | ✅ |
| spark-verify-hoa | 3 | 33 | ✅ |

构建（各插件目录 `node ../../app/node_modules/vite/bin/vite.js build --config vite.config.ts`，等价于各自 build script；spark-chat/spark-contacts 的 script 里 `../app/...` 相对路径是已知 bug，未改其 package.json）：

- 6 个插件全部构建成功（exit 0）。spark-affairs / spark-verify-hoa / spark-chat / spark-contacts 构建日志有 `@vueuse/core` 的 `/* #__PURE__ */` 注释位置 Rollup 警告，为依赖侧既有噪音，不影响产物。

类型检查（用 app 的 vue-tsc 直跑；ai-chat / spark-moments / spark-chat / spark-contacts 有 tsconfig.json，spark-affairs / spark-verify-hoa 无 tsconfig 无法跑）：

- ai-chat ✅、spark-chat ✅。
- spark-moments ⚠️ 2 处错误（详见下节）、spark-contacts ⚠️ 1 处错误。
- 附带发现：各插件 npm script 里的 `vue-tsc --noEmit ... || tsc --noEmit ...` 直接 `npm run typecheck` 时两个命令都「不是内部或外部命令」（插件本地无 vue-tsc/tsc 依赖），脚本靠 `||` 吞掉后 exit 0 —— 该 script 形同虚设，属既有工程问题，非本轮修复引入，未改动。

### 4. plugin-sdk

`packages/plugin-sdk/package.json` 无 scripts 字段（纯类型 + 入口契约包，`main`/`exports` 直指 `./src/index.ts`），无 build/test/typecheck 可跑。SDK 改动（`bridge/client.ts` +5 行、`index.ts` +24 行：新增 navigation 意图 API 与 deviceCapabilities 声明）经 app typecheck 与各插件 typecheck 间接覆盖，均通过。

## 失败项摘录与定性

以下 3 处 vue-tsc 错误均已通过 `git stash` 回滚到 HEAD 后复跑确认：**HEAD 上同样报错（逐字相同）**，定性为**既有问题**，非本轮 5 个修复任务引入。

1. `plugins/spark-moments/composables/usePageStack.ts(23,52)` TS2339：
   ```
   error TS2339: Property 'render' does not exist on type 'Component'.
     Property 'render' does not exist on type 'FunctionalComponent<any, {}, any, {}>'.
   ```
   该文件本轮未被修改（git status 无），是 vue-tsc 对 `Component` 联合类型的既有严格性报错。

2. `plugins/spark-moments/tests/background.test.ts(97,16)` TS2306：
   ```
   error TS2306: File '.../plugins/spark-moments/background.ts' is not a module.
   ```
   `background.ts` 在 HEAD 与当前均无 `export`（顶层脚本式入口），HEAD 版测试同位置（96 行）有相同 `await import('../background')`，HEAD 复跑报同一错误。

3. `plugins/spark-contacts/tests/sdk-host.test.ts(157,14)` TS2554：
   ```
   error TS2554: Expected 1 arguments, but got 0.
   ```
   `handlers.changed()` 零参调用，而测试自带类型 `Record<string, (e: never) => void>` 声明了 1 个参数；测试文件本轮未修改，错误类型完全来自文件内部注解，与 SDK 改动无关。

## 结论

**整仓可认为健康**：app 全量测试 900/900、app typecheck、6 插件测试（263 通过）与构建全部通过；仅有的 3 处插件 vue-tsc 报错经 stash 对照实验证实为 HEAD 既有问题，与本轮修复无关。建议后续另行处理：插件 typecheck npm script 找不到 vue-tsc/tsc 导致形同虚设（既有工程问题），以及上述 3 处既有 TS 错误。
