# A34 评审

> 2026-10-09 ｜ 对象：code 仓 A34「市场界面迁为默认内置插件 + blob 命名空间隔离」未提交改动（20 修改文件 + plugins/spark-market/ 新增）。基准：wiki/architecture/todo.md A34 行；范式对照 plugins/spark-chat / spark-contacts。

复核实跑：app vitest 131 文件 1089 全绿；typecheck 干净；cargo plugin_data 6/6；plugin-sdk bridge 43 绿；spark-market vue-tsc 干净。

## 结论

需修复（2 项合并前修；无阻断性硬伤）。权限最小化、灰度接线、沙箱纪律、测试质量均核验通过。

## 问题清单

### 不合理

1. **blob 归属簿记域 `plugin:blob-registry` 可被同名插件冒名**（app/src-tauri/src/commands/plugin_data.rs:195-196）：桥绑定域一律由插件 id 推导（PluginIframeHost.vue:279 `plugin:${pluginId}`），侧载保留 id 仅 `system`（market/sideload.rs:286），恶意 .spkg 以 pluginId `blob-registry` 侧载即可经普通 sdk.data.save 改写簿记（追加自己为归属域突破越域门禁，或清空他人归属 DoS）。
2. **初始视图直达在插件版丢失**（ShellModals.vue:29、WindowFrame.vue:55）：legacy 有 `initial-view="market"` 直达（Dock 应用市场入口），插件版 BuiltinAppHost 不传视图参数，MarketApp.vue:65 恒以 list 起步，功能不对等且未列入遗留清单。

### 建议

3. PluginIframeHost.vue:543 announce 事件 kind 未知时落入 Verified 分支，建议显式白名单。
4. blob 归属簿记无清理路径（blob 删除/GC 后登记残留），建议随 GC 联动或 TTL。
5. 灰度 e2e 仅覆盖 ShellModals 路径，App.vue/WindowFrame 两处接线建议补测试。
6. bridge-dispatcher 与 sdk-browser 两份 market backend 近乎逐行重复，后续可考虑共享工厂。

## 已核验通过

- 权限最小化（market:read/write 三处对齐、dispatcher fail-closed、message-card 白名单整域拒绝）；blob 隔离本体（保存即登记幂等、越域拒绝、簿记读失败 fail-closed、local scope 不进同步、存量放行口径有测试钉住）；灰度开关三处接线一致（builtin-apps.ts 单一事实源、回退写回 legacy、「为本空间启用」恒 legacy）；沙箱纪律（无直连壳层/内核、iframe 无 allow-same-origin、图标白名单）；前任两处修复（Error message 前缀判定、嵌套 if）正确；测试断言均真约束行为。

## 建议修复方案（已按此修复并合入）

1. 问题 1 选 (b)：簿记域改为非 `plugin:` 可推导形态（`spark:blob-registry`），结构性封死冒名面 + 补同名插件冒写负例测试。
2. 问题 2：BuiltinAppHost 增 initial-view 透传，恢复 Dock 直达市场页。

## 遗留缺口确认

core/ QuickJS host_env blob 面仍全局池（本期不改 core，认可）；空间市场恒 legacy（认可）；mock 面不进插件（认可）；旧内置 UI 并存一版本（认可）。
