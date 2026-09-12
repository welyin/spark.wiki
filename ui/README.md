# UI 设计与开发工作区

UI 设计与开发的工作记录：界面方案、交互细节、组件拆分与落地笔记。

- UI 设计定稿即本目录下的各 `ui-*.md` 文档；本目录也放过程记录（方案推敲、走查问题、视觉/交互决策）。
- 提示词见 [Agent 提示词](../product/agent-prompts)「UI 设计与开发」。

---

## 文档索引

### 总览

- [UI 设计总览](ui-Home.md)

### 整体导航架构

应用采用**单页 Tab 切换**架构（App.vue），不分路由：

- **桌面端**（≥769px）：顶部 TopNavbar + 左侧 rail（消息/通讯录/应用 + 插件 tab + 设置/测试，窄栏 64px/宽栏 155px 可切换）+ 主内容区。「我的」为 rail 头像隐藏入口。
- **移动端**（≤768px）：顶部 MobileTopBar（抽屉入口 + 页名 + 网络状态点 + 搜索 + 加号）+ 底部 MobileTabBar（消息/通讯录/应用/我的）+ 左滑 MobileSpaceDrawer。二级页隐藏顶栏底栏，由 MobileBackBar + MobilePageTransition 提供栈导航与转场。
- **认证入口**：RootGate 管理注册/登录/恢复/切换账号流程，通过后才渲染 App。

### 空间导航栏

- [空间导航栏文档集群](space-navbar/README.md)：顶部导航栏、左侧 rail、空间切换器、设置页面、创建组织与 logo、技术改动清单。

### 消息（聊天）

- [消息文档集群](messages/README.md)：聊天核心、链接预览、通知与组织单聊、补充与技术依赖。

### 通讯录

- [通讯录文档集群](contacts/README.md)：通讯录核心、拉黑、标签管理、补充与技术依赖。

### 应用与市场

- [应用与市场文档集群](apps-market/README.md)：应用列表、应用市场、安装与权限、请求应用流程、补充与技术依赖。

### 朋友圈

- [朋友圈文档集群](moments/README.md)：时间线主页、发动态与可见性、动态详情、通知卡片与资料卡摘要。

### 新 UI 落地

- [新 UI 落地记录（阶段 0–3）](ui-new-ui-implementation.md)：四一级入口换血、手机端空间桌面、PC 窗口桌面（ark 蓝本）、事务一等入口与统一深链的实现事实与遗留项。
- [新 UI 落地 TODO（todo.md）](todo.md)：四阶段任务拆解与验收纪律（从 code 仓库 docs/ui/ 移入，工作记录归 wiki）。
- [走查问题台账（problem.md）](problem.md)：UI 走查发现的问题与待真机核验清单（从 code 仓库 docs/ui/ 移入）。

---

## 关联设计

- [空间与插件模型](../architecture/plugins/spaces-and-plugins.md)：双轨容器模型、个人空间与组织边界、插件实例隔离。
- [组织与网络](../architecture/identity/organization.md)：组织管理、成员邀请、数据治理。
- [插件体系](../architecture/plugins/plugin_system.md)：插件启用、权限、SDK 接口。

---

> 本目录文档只记录设计，不进入实现。
