# A56 评审（manifest background 视图类型合法化）

> 评审日期：2026-10-09 ｜ 评审角色：代码评审（只评审，未改代码）
> 被评审改动：`code` 仓工作区未提交改动（git diff）。A56 本体落点：
> `app/src/plugin/manifest.ts`（新增）、`app/src/tests/renderer/plugin-manifest.test.ts`（新增）、
> `app/src/plugin/source.ts`、`app/src/plugin/bridge-dispatcher.ts`、`packages/plugin-sdk/src/index.ts`、
> `docs/architecture/plugins/runtime-and-trust.md` §4.4、`docs/dev/plugin-development-guide.md`。
> 评审基准：wiki/product/bootstrap-plugins/decisions.md 档二-4、runtime-and-trust.md、
> QuickJS 后台运行时惯例（`core/src/plugin/runtime.rs`、`app/src-tauri/src/plugin_runtime.rs`）。

## 结论

**A56 本体通过**（无硬伤）。配对校验 fail-closed 且反向兼容放行条件不过宽（拼错的视图类型一律被白名单拒绝）；
生命周期零改动、与 QuickJS 运行时既有对账惯例一致；存量 9 插件逐一过新规则全部合法无误伤；
权限面无新增、资源约束沿用既有熔断三件套；测试 18 用例正反齐全。

**但工作区混入了与 A56 无关的「公开发布声明位」（档二-2）改动**（约 250 行：affair_ops.rs、affair-wire.ts、
bridge/client.ts、三处测试），实现自述未提及，应拆分提交与评审（见「硬伤」）。

实跑：app `npx vitest run` 全量 **942/942 通过**（含新增 plugin-manifest.test.ts 18 例、affair-wire 10 例）；
`npm run typecheck` 干净。

## 已逐项核实的关键点（均 ✅）

1. **配对校验 fail-closed**（`app/src/plugin/manifest.ts:62-67`）：声明 background 视图缺顶层 `background`
   入口或入口为空串 → 抛 InvalidManifest；entryView 不得指向 background 视图（:78-80）、必须存在于 views（:75-77）。
2. **反向兼容不过宽**：视图类型走精确白名单 `['app','message-card','background']`（:25、:53-55），大小写敏感——
   `"apps"` / `"messageCard"` / `"panel"` 等拼错一律拒绝；放行条件仅是「顶层 background 入口且无 background 视图」
   这一种精确历史形态，不存在「拼错被当历史线形放行」的缝隙。
3. **真正的启停门在内核链路，与前端校验正交**：`app/src-tauri/src/plugin_runtime.rs:23-47` 用
   `BackgroundManifest { background: Option<String> }`（serde 忽略未知字段）只认顶层入口字段——
   无 background 视图的 ai-chat/spark-example/spark-moments 历史形态照常拉起（前端校验再严也不影响）；
   反之声明了 background 视图却没有入口字段的插件，内核侧无脚本可读，空诺物理上无法兑现。fail-closed 闭环成立。
4. **生命周期与既有惯例一致**：`sync_background_runtimes`（plugin_runtime.rs:54-89）期望集 = 已安装且启用，
   停用/卸载即 `plugin_stop_background`；对账钩子三处（应用启动 lib.rs:276、市场命令 market.rs:85、
   前端登录后 `plugin-background-sync`）。A56 未触碰对账语义，runtime-and-trust.md §4.4-3 的描述与代码逐条相符
   （一插件一线程一实例、64MB 堆/1MB 栈/5s 熔断见 core/src/plugin/runtime.rs:28-35）。
5. **存量 9 插件逐一过规则**：ai-chat / spark-example / spark-moments 为「顶层 background 无 background 视图」
   历史线形 → 放行；其余 6 个（affairs/chat/contacts/minichat/threshold-vouch/verify-hoa）纯 app(+message-card)
   视图 → 合法。`spark-plugin.json` 分发描述符无 views 字段，不经本校验，无误伤。
6. **权限面无新增**：background 实例 capability 由内核分发层逐调用强制（grantedPermissions 快照随
   `spawn_plugin_runtime` 传入，runtime.rs:81-102），不经 iframe 桥；常驻线程不引入新权限声明——与 ai-chat
   先例同口径，合理（后台运行时资源面在安装授权与引擎熔断两层已闭合）。
7. **文档一致性**：runtime-and-trust.md §4.4 五条规则与 manifest.ts 实现逐条对得上；档二-4 拍板
   「合法化（QuickJS 后台运行时已有先例）」与本实现一致（档二-4 后半句「确认前 MVP 降级」是 bootstrap
   插件侧口径，不在本任务射程）。bridge-dispatcher.ts 裁剪表注释更新属实。

## 问题清单

### 硬伤

1. **工作区混入无关改动（档二-2 publish 声明位），自述未提**：`core/src/kernel/affair_ops.rs`
   （affair_follow 触发 indexer_publish_meta 公告）、`packages/plugin-sdk/src/affair-wire.ts`（publish 字段）、
   `bridge/client.ts`、`app/src-tauri/src/commands/affairs.rs` 测试、`core/tests/kernel_indexer.rs` e2e、
   `packages/plugin-sdk/tests/affair-wire.test.ts` ——与 A56 无任何耦合，是另一条决策线（decisions.md 档二-2）
   的实现。单看该实现本身质量不差（严格 `=== true` 判定、canonical 最小化、签名覆盖、best-effort 不阻断、
   e2e 含负面对照），但混入同批未提交改动会让提交/回滚/追责粒度失真。**建议：拆成两个提交分别评审。**

### 不合理

1. **校验范围比 A56 线形更宽，属隐性收紧**：manifest.ts:44-52 新增「views 必须是数组」「每视图非空字符串 id」
   硬要求——超出「background 配对」范围。证据是既有测试被迫改桩：`app-icon.test.ts` 两处 stub 从
   `{ icon }` 独字段改为必须补 `entryView` + `views` 才能通过。仓内 9 插件无碍，但任何缺 views 字段的
   第三方/历史 manifest 升级后会静默降级为「无 manifest」（icon、supportedSpaces、deviceCapabilities、
   affairTypes 的 ctx 全丢）。方向没错（类型本就要求 views），但属行为变更，建议在提交说明/指南注明。
2. **「壳层校验 fail-closed」口径偏强**：校验只挂在 `fetchPluginManifest`（best-effort ctx 组装），非法
   manifest 降级 null 后**插件仍照常加载运行**（PluginIframeHost.vue:253-259 manifest null 不阻断 iframe
   创建）。声明级拒绝成立，加载级阻断不存在；真正的闭环靠内核侧「无入口即无后台」兜底。
   runtime-and-trust.md §4.4-5 宜写明「声明级拒绝、非加载门」，避免后续评审者误以为有安装/加载闸。

### 建议

1. **VIEW_ALLOWED_CALLS.background 可置空集 deny-by-default**（bridge-dispatcher.ts:283）：正常路径无桥
   绑定携带 background viewType，null 仅为兼容解析；但若异常绑定出现，null = 全量能力面（仅
   grantedPermissions 过滤）。置 `new Set()` 更贴纵深防御。不阻塞（与下线前同口径，无回退）。
2. **开发指南示例建模的是历史兼容形态**：plugin-development-guide.md:99 在示例 manifest 加了
   `"background": "views/background.js"` 但 views 未声明 background 视图——官方示例应示范 A56 新线形
   （补 `{ "id": "bg", "type": "background" }`），或从通用示例移除该字段，避免新开发者照抄出兼容形态。
3. **（附带，针对混入的 publish 改动）affair-wire.ts publish 优先级语义半真**：`publish` 专用字段仅在
   `=== true` 时覆盖 extra 同名键；`publish: false` + `extra: { publish: true }` 时记录仍携带
   `publish: true` 并触发公告，与 JSDoc「优先级高于 extra 中的同名字段」不完全相符。另注意
   affair_follow 对任何关注者（非仅创建者）的 follow 都会重发一次公告（代码注释已声明多源洪泛无害、
   收录方去重），可接受但值得主账号知晓。

## 建议修复方案

1. 提交前拆分：A56（manifest.ts + 测试 + source.ts + bridge-dispatcher 注释 + SDK 类型注释 + 两份文档）
   与档二-2（affair_ops.rs + affair-wire.ts + client.ts + 三处测试）各自成 commit，分别过评审。
2. 随拆分顺手修三处文档/注释：runtime-and-trust.md §4.4-5 补「声明级拒绝、非加载门」口径；
   开发指南示例按「建议 2」二选一；affair-wire.ts JSDoc 把优先级表述收窄为「publish 显式 true 时优先」
   或把 `publish === false` 也做成显式覆盖。
3. 「不合理 1」的 views 硬要求在提交说明中显式声明为行为收紧（面向第三方插件作者）。
4. 「建议 1」（background 置空集）可作为后续小加固，不阻塞本次。
