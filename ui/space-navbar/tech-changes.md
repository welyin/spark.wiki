# 技术改动清单与后续工作

> 状态：大部分已实现，以下标注实际完成情况
> 关联：[顶部导航栏核心设计](navbar.md)、[左侧 rail](rail.md)、[设置页面](settings.md)、[创建组织与 logo](create-org.md)
>
> 本文档是原 `ui-space-navbar.md` 拆分篇，汇总顶部导航栏相关设计带来的技术改动依赖、与关联设计的衔接、以及后续工作。

---

## 1. UI 设计变化带来的技术改动清单

### 1.1 前端（Vue 3）——已完成

- `App.vue` 结构重构：✅
  - 新增 TopNavbar（桌面端）/ MobileTopBar（移动端）。
  - 左侧 rail 含 UserAvatarMenu + 消息/通讯录/应用 + 底部测试/设置。
  - 移除原全局"事务/组织/应用/我的"tab 逻辑。
  - 移动端：MobileTabBar 底部导航 + MobileSpaceDrawer 左滑抽屉。
- 新增/修改组件：✅
  - `SpaceSwitcher.vue`：顶部空间下拉切换器（含加入组织/创建组织）。
  - `OrgAvatar.vue`：组织头像生成/展示（复用 `UserAvatar` 的 hashGradient 逻辑）。
  - `CreateOrgDialog.vue` + `JoinOrgDialog.vue`：创建/加入组织对话框。
  - `UserAvatarMenu.vue`：rail 顶部当前身份头像（点击进 MinePage，非下拉菜单）。
  - `SettingsPage.vue`：设置页面（多栏 + 移动端导航栈）。
  - `MinePage.vue`：我的页面（个人资料/名片/权限/备份/设备/组织身份）。
  - `MobileTabBar.vue`：移动端底部 tab 导航。
  - `MobileTopBar.vue`：移动端顶部导航。
  - `MobileSpaceDrawer.vue`：移动端左滑空间抽屉。
  - `NetworkStatusBar.vue`：网络状态（桌面胶囊 + 移动端点）。
  - `GlobalSearch.vue`：全局搜索。
- 状态管理：✅
  - `stores/current-space.ts`：全局 `currentSpace` 状态 + `switchToPersonal`/`switchToOrg`。
  - `stores/current-org.ts`：从 currentSpace 派生的 currentOrgId。
  - `stores/current-user.ts`：当前登录用户资料单例。
  - `stores/ui-layout.ts`：`isMobileLayout` 断点 + `MOBILE_TABS` 定义。
  - `stores/mobile-nav.ts`：移动端导航栈。
  - `stores/space-notifications.ts`：空间级未读提醒门面。
  - `stores/pending-system-section.ts`：跨页面系统设置深链。
- 插件上下文：✅
  - `PluginSpaceContext`（type + id）传递给 PluginIframeHost。

### 1.2 后端（Rust / Tauri 命令）——部分完成

- `OrganizationRecord` 增加 `avatar` 字段：✅
- `org_create` 支持传入 `avatar`：✅
- `org_update` 或 `org_update_profile` 命令支持修改组织 logo：待确认
- 组织身份（`OrganizationMember.nickname/avatar`）后端字段：✅（`org_update_my_identity`）

### 1.3 API 适配层——已完成

- `organization.create` 参数增加 `avatar`：✅
- `organization.acceptInvite`：✅

### 1.4 插件 SDK——已完成

- 插件通过 `PluginSpaceContext` 获取当前空间上下文：✅

---

## 2. 与现有设计文档的衔接

本设计是 `[spaces-and-plugins](../../architecture/plugins/spaces-and-plugins)` 第一阶段"双轨容器骨架 + 顶部导航"的细化。实现时应同时参考：

- `[spaces-and-plugins](../../architecture/plugins/spaces-and-plugins)`：空间模型、插件实例隔离、数据边界。
- `[organization](../../architecture/identity/organization)`：组织管理、邀请码、成员权限。
- `[plugin_system](../../architecture/plugins/plugin_system)`：插件启用、权限、SDK 接口。

---

## 3. 后续工作

1. ✅ 实现顶部导航栏与 rail 重构（前端）。
2. ✅ 实现组织 logo 上传与自动生成（前后端）。
3. ✅ 实现 `currentSpace` 状态与持久化（前端）。
4. ✅ 实现插件 SDK 的 `space` 上下文（前后端）。
5. ✅ 后端补齐组织身份后，更新组织内场景的身份显示。
6. 根据实际使用反馈，调整 rail 条目排序和插件折叠策略。
7. 移动端设置页测试入口的正式发版隐藏逻辑。
8. rail 中测试入口的正式发版隐藏逻辑。
