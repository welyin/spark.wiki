# UI 设计

本目录收录 Spark 桌面端/移动端的 UI 设计文档。

## 整体导航架构

应用采用**单页 Tab 切换**架构（App.vue），不分路由，所有页面通过 `activeTab` 状态切换渲染：

- **桌面端**（宽度 ≥769px）：顶部 TopNavbar（SpaceSwitcher + GlobalSearch + NetworkStatusBar +「⋯」菜单）+ 左侧 rail 导航栏（消息/通讯录/应用 + 插件 tab + 设置/测试）+ 主内容区。rail 支持窄栏（64px）/ 宽栏（155px）切换，状态持久化在 localStorage。
- **移动端**（宽度 ≤768px，`ui-layout.ts` 断点）：顶部 MobileTopBar（抽屉入口 + 页名 + 网络状态点 + 搜索 + 加号菜单）+ 底部 MobileTabBar（消息/通讯录/应用/我的）+ 左滑 MobileSpaceDrawer（空间切换 + 加入/创建组织 + 设置）。二级页（聊天/详情等）顶栏和底栏整体隐藏，页面内部通过 MobileBackBar + MobilePageTransition 提供栈导航与转场动画。

「我的」页面（MinePage）在桌面端为 rail 头像的隐藏入口，移动端提升为底部 tab 一级入口。

## 文档列表

- [空间导航栏](space-navbar/README.md)：顶部空间切换（SpaceSwitcher）、左侧 rail（窄栏 64px / 宽栏 155px 可切换）、设置页、组织创建与 logo、技术改动清单。
- [消息（聊天）](messages/README.md)：消息列表、1:1 聊天、链接预览、通知、管理员公告、1:1 加密与离线投递。
- [通讯录](contacts/README.md)：朋友/成员通讯录、首字母分类、标签、个人面板、拉黑、权限设置。
- [应用与市场](apps-market/README.md)：已安装应用列表与分组、应用市场、安装/启用/禁用、开发者提交流程。
- [朋友圈](moments/README.md)：个人空间社交动态插件——时间线主页（封面 + 九宫格）、发动态与「谁可以看」可见性、动态详情、互动通知卡片与资料卡声明式摘要。

## 关联设计

- [空间与插件模型](../architecture/plugins/spaces-and-plugins.md)：双轨容器模型、个人空间与组织边界、插件实例隔离。
- [组织与网络](../architecture/identity/organization.md)：组织管理、成员邀请、数据治理。
- [插件体系](../architecture/plugins/plugin_system.md)：插件启用、权限、SDK 接口。

---

> 本目录文档只记录设计，不进入实现。
