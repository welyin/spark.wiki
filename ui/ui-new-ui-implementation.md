# 新 UI 落地记录（阶段 0–3）

> 日期：2026-09-08 ｜ 设计依据：[docs/ui](../code/docs/ui/README.md)（README v0.5 / shell-desktop v0.5 / shell-mobile v0.3 / domain-space v0.4）+ [ui-architecture.md](../code/docs/ui/ui-architecture.md) v0.6
>
> 本篇记录新 UI（四一级入口 + 空间桌面 + 事务）在 `code/app` 的实际落地，作为现行实现的事实来源。任务拆解与勾选见 [docs/ui/todo.md](../code/docs/ui/todo.md)。

## 导航架构（阶段 0）

## PC 文档对齐复核（2026-09-08）

### 二次调整（同日，按用户评审）

- **顶栏仅「空间」桌面出现**：我的 / 消息 / 事务为无顶栏整页（`shell-no-topbar` 网格态，主区占满）；顶部上下文条（域名 + 域内身份 + 同步状态）只在空间桌面显示。
- **rail 顶部项改为 搜索 · 消息 · 空间 · 事务**：「搜索」打开全局搜索浮层；「我的」不占一级导航位，入口即底部头像 + 名字。
- **身份块副标题 = 网络状态行**：头像下方名字之下显示直连 / 离线等小字状态（悬停弹详情），替换原「个人设置」副标题；窄栏保留状态点。
- **空间二级菜单宽栏下常驻**：个人空间 / 组织列表不随当前 tab 显隐，**点击即切换空间并进入其桌面**；「创建 / 加入」从列表底部移到**「空间」行右侧「＋」图标**（点击弹 创建组织 / 加入组织 菜单，对话框由 RailSpaceList 经模板 ref 触发）。
- **消息空态改为收件箱口径**：列表空态「暂无消息：聊天与应用通知会在这里出现」，右栏占位「选择一个会话查看详情」——不再使用「聊天」限定语（README §4.2 已同步“通知收件箱”定位）。
- **快捷键** ⌘/Ctrl+1~4 固定映射 我的/消息/空间/事务，与 rail 顶部项解耦。

### 四次调整（2026-09-09，壳层页面全部窗口化）

- **PC 桌面常驻**：`activeTab` 在 PC 恒为 `space`，主工作区始终是当前空间桌面；切换只发生在空间之间。
- **rail 改名**：消息→「全部消息」、事务→「所有事务」；点击在当前桌面弹窗口（不再整页切换）。
- **壳层窗口注册表**（app-registry SHELL_APPS）：`spark:messages / spark:affairs / spark:mine / spark:settings / spark:test / spark:market`；WindowFrame 按 id 内嵌对应页面组件（消息经 BuiltinAppHost 保留灰度）；设置页 open-tab 在窗口内转开对应壳窗，back-root 关窗。
- 头像（我的）、「⋯」菜单的设置/测试、深链 spark:open-chat / spark:open-mine 统一走 handleMenuSelect 窗口化拦截；移动端行为不变。
- rail 高亮：空间恒亮（桌面常驻）；全部消息/所有事务按前台窗口是否为对应壳窗。
- 测试同步：page-mount 外壳用例、app-builtin-gray 灰度用例改为窗口化断言；PcDesktop 对 jsdom 无 ResizeObserver 防御。

### 三次调整（同日，按用户评审）

- 「空间」行「＋」加回**虚线框**并靠右（`.rail-space-plus`）。
- **窗口标题栏移除网络状态**（每个插件窗口不再各自显示）；网络状态统一只在空间顶栏右侧，桌面角落的常驻状态徽标删除。
- **桌面默认背景改高级灰**（`--spark-bg-hover` 令牌），桌面空白右键可**更换本地图片壁纸 / 恢复默认**（dataURL 按空间存本机 `spark:desktop:<spaceId>.background`）。
- **顶栏「⋯」菜单移到 rail 底部身份行右侧**（设置 / 测试（dev） / 切换账号 / 退出登录）；TopNavbar 只保留 域名 + 域内身份 + 网络状态。
- **桌面右键菜单改为 ark 式光标定位弹层**：`DesktopIconGrid` 弃用 `el-dropdown` 锚点定位，改为 `Teleport` + 全屏遮罩 + fixed 浮层定位到鼠标处、越界向内翻转（参照 ark `showMenu`/`PopupMenu`）；空白处与图标右键共用同一弹层结构。设计文档 §3.3 已同步。
- **桌面图标自由摆放**：`DesktopIconGrid` 从 flex 网格改为绝对定位，图标用 Pointer 拖到任意 (x,y) 位置，按空间本机持久化（`spark:desktop:<spaceId>.positions`）；未拖动的图标按网格自动排（84×110px）。ark 本身只有整页横向翻页、无单图标自由摆放，此处按桌面 OS 语义实现（shell-desktop §3.3“可自由摆放”）。
- **拖动吸附网格**（用户评审确认）：拖动中实时吸附到最近网格位（84×110px），放下落在格点上；桌面空白右键新增「排列图标（重置为网格）」一键清空全部自定义位置。设计文档 §3.3 已同步。

### 首次对齐

- 左栏落实为 72px 图标态 / 240px 展开态，全高常驻；顶栏仅占右侧工作区。空间二级列表位于“空间”下方，创建/加入复用真实组织对话框，不再误跳市场。
- 一级导航不再追加插件项；底部保留身份、搜索和连接状态。搜索为浮层，支持 Ctrl/Cmd+K；Ctrl/Cmd+1~4 切换一级入口。
- PC 市场直接在桌面窗口内打开；插件打开携带视图与 bootstrap 参数进入桌面窗口。移动端继续走原有全屏路径。
- 桌面补齐 mock 已安装清单与空间过滤，安装/卸载后刷新；并未将未安装开发插件冒充已安装应用。真实客户端的空清单问题仍需结合实际 API 返回验收。
- 图标右键使用 Element 菜单，支持固定/取消固定、开新窗口、进入应用详情；图标拖动排序与 Dock 固定项按空间存本机。Dock 保留多实例入口、搜索、市场和最小化全部，最大化窗口不覆盖 Dock。
- 窗口支持左右半屏、四角四分屏、拖边预览、最大化/还原；位置尺寸按空间和应用记忆。切一级页面或空间保留已打开的窗口组件，恢复持久化记录只在首次进入执行。
- 浏览器检查发现并修复了首次创建窗口桶不触发响应式渲染，以及双击最大化后无法还原的问题；相应逻辑已补回归测试。
- 验证：类型检查、生产构建通过；默认环境 `vitest run --threads false` 为 86 文件 / 666 测试通过。浏览器隔离 API 桩验证 1280px/900px PC、390px 手机断点、图标固定、搜索、市场窗口、分屏与切页输入保留。原生插件桥、真实跨空间权限、Android 返回键不属于此次浏览器验证结论。
- 尚未完整对齐：我的/消息/事务的全部分栏与筛选、精确“等我操作”谓词、窗口信任级与直连/中继细分、桌面文件夹/分页/壁纸、内存提示、全局新建/通知中心、OS 文件互拖与系统快捷方式。不得以本节替代整篇设计验收。

## 导航架构（阶段 0，初次落地）

- **一级入口换血**：`activeTab` 由 `messages/contacts/apps(+mine)` 改为 **`mine · messages · space · affairs`**。PC rail 自上而下 我的·消息·空间·事务；移动底栏 消息·空间·事务·我的（[ui-layout.ts](../../code/app/src/stores/ui-layout.ts) `MOBILE_TABS`）。
- **rail 默认展开 240px**（`spark:rail-expanded` 缺省 `'1'`，用户折叠被记忆）——shell-desktop §六决策 1。
- **通讯录退出一级**：不再是 tab，转空间插件（0.3 已在代码移除一级 tab；消息页只留会话流）。应用市场收进空间。
- **0.3 遗留闭环**（意图穿透沙箱）：宿主经统一深链 `services/deep-link` 打开 spark-contacts，意图写进 `viewBootstrap.cardData`（`{intent:'__browse__'|'__add__'}` / `{rootId}`）注入 iframe；插件侧 `pending-contact.ts` 消费 `window.__sparkPluginView.cardData`——A19「壳层意图无法穿透插件沙箱」由此通道解决。消息页空态、全局搜索打开联系人、移动端「＋」均已改走该深链；废弃的 `spark:open-contact` 事件与宿主 `pending-contact` 引用已清。旧 `ContactsPage`（legacy）与宿主 pending store 按灰度纪律保留一周期（仍被 legacy 页/测试引用），随 2.9 一并退役。
- 设计令牌补缺（visual-style §10）：`--spark-text-on-color`/`--spark-service`/`--spark-cat-1..5`/动效/z-index/桌面窗口结构常量，入 [tokens.css](../../code/app/src/styles/tokens.css)。

## 手机端空间桌面（阶段 1）

- 两级结构（[SpaceMobile.vue](../../code/app/src/components/SpaceMobile.vue)）：域列表（[SpaceListPage.vue](../../code/app/src/components/SpaceListPage.vue)，个人空间置顶+组织+角标+＋创建/加入）→ 某域手机桌面（[SpaceDesktop.vue](../../code/app/src/components/SpaceDesktop.vue)，图标网格）。
- 图标 = 当前域已装且本空间可见插件（`pluginMarket.list` 过滤 installed+supportedSpaces）；点图标经 `openPluginTab` 全屏打开插件 App；返回键回域桌面（栈停在 desktop 帧）。
- 图标排序按空间本机持久化 `spark:desktop-icons:<spaceId>`，不跨端。

## PC 窗口桌面（阶段 2，蓝本 ark-desktop-main）

- **两级状态分离**（ui-architecture §4.2）：
  - 应用注册表 [stores/desktop/app-registry.ts](../../code/app/src/stores/desktop/app-registry.ts)：`Map<appId, AppDef>`；
  - 窗口管理器 [stores/desktop/window-manager.ts](../../code/app/src/stores/desktop/window-manager.ts)：实例表**按空间分桶**、winKey=`spaceId|appId|seq` 多实例、activeId/maxZ、开窗幂等/多开（`openWindow`/`openNewWindow`）、关窗自动激活、最小化 v-show 保活；9 条单测。
- 组件：[PcDesktop.vue](../../code/app/src/components/desktop/PcDesktop.vue)（宿主+ResizeObserver 边界）/ [DesktopIconGrid.vue](../../code/app/src/components/desktop/DesktopIconGrid.vue) / [WindowFrame.vue](../../code/app/src/components/desktop/WindowFrame.vue)（拖动、八向缩放 Pointer Events、**iframe 遮罩**、最大化/还原）/ [TaskDock.vue](../../code/app/src/components/desktop/TaskDock.vue)（固定区+运行区、点击三态）。
- 窗口持久化 `spark:windows:<spaceId>`，重启**单实例恢复**（决策 1），watch 自动保存。
- 上下文条（[TopNavbar.vue](../../code/app/src/components/TopNavbar.vue)）：域名 + 域内身份昵称 + 同步状态。

## 事务一等入口与统一深链（阶段 3）

- 事务页 [pages/AffairsPage.vue](../../code/app/src/pages/AffairsPage.vue)：只聚合"与我相关"（无公共页签），"等我操作"（进行中）置顶高亮、已关闭分组；点卡片分发类型插件。
- 数据源 [stores/affairs/affair-feed.ts](../../code/app/src/stores/affairs/affair-feed.ts)：`affairs.listFollowed`+`readLog`/`readResolution`；"待我处理"角标近似=进行中且关注（待内核精确谓词）。
- 类型注册表 [stores/affairs/affair-types.ts](../../code/app/src/stores/affairs/affair-types.ts)：宿主扫描已装 manifest 的 `affairTypes` 自建（决策 2，内核零改动）；`plugin-sdk` `PluginManifest` 增可选 `affairTypes`（向后兼容）；spark-affairs 已声明。
- 统一深链 [services/deep-link.ts](../../code/app/src/services/deep-link.ts)：全局事件 `spark:open-plugin`，消息卡片（主实例未运行时回退拉起）/事务列表共用；`viewBootstrap.cardData` 注入 iframe（如 affairId），spark-affairs 主视图消费后自动打开详情。

## 验证

- `vue-tsc` 通过、`vite build` 通过、`vitest run` 82 测试文件 / 659 测试全过（含 plugin-sdk 93 条）。
- 说明：`src/tests/renderer/app-builtin-gray.e2e.test.ts` 与 `app-device-notice.e2e.test.ts` 是**有效的 e2e 测试**（App 灰度切换 / M1 设备通知分支），单独与全量跑均通过；本次落地期间曾因 App.vue 结构变动出现一过性收集异常，稳定后已全绿，未删除。

## 遗留 / 待原生

- 2.4 半屏/四分屏已在 PC 对齐复核中实现；多窗内存提示仍待实现；
- 2.9 插件 tab 旧入口退役（新旧并行一周期后再移除）；
- 2.10/2.11（OS 文件互拖、系统快捷方式/单实例）依赖 Tauri Rust 侧 + 内核对齐；
- 1.7 系统主屏幕（原生）、1.8 弱网"待发送/未接受回执"（建议并入事务卡片状态区）；
- 0.5 四项真机手工走查待阶段评审执行。
