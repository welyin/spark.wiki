# 补充建议与技术依赖

> 状态：设计草案（待讨论后定稿）
> 关联：[应用列表](app-list.md)、[应用市场](market.md)、[安装与权限](install.md)、[请求应用流程](request-app.md)
>
> 本文档是原 `ui-apps-market.md` 拆分篇，汇总背景、补充建议、技术依赖与未决问题。

---

## 1. 背景

Spark 的插件体系是底层能力扩展方式，但面向用户时应包装为"应用"概念：

- 用户不直接感知"插件"，看到的是"应用"或"小程序"。
- 每个应用有图标、名称、简介，可安装、启用、分组。
- 应用按容器（个人空间/组织）分别启用，数据严格隔离。

> 术语约定：对用户展示为"应用"，对开发者/底层仍称"插件"。

---

## 2. 补充建议

1. **最近使用**：应用列表顶部自动展示最近打开的 4 个应用。
2. **应用搜索**：支持全局搜索应用名称和简介。
3. **应用推荐**：基于组织类型或个人使用习惯推荐应用（如业委会场景推荐投票、公告）。
4. **应用分组模板**：新组织创建时自动推荐一组默认分组（基础、办公、社交）。
5. **应用使用统计**：组织管理员可查看应用活跃度，辅助决策是否保留。
6. **应用快捷入口**：常用应用可固定到 rail 或桌面快捷方式（后续扩展）。
7. **本地应用**：用户自己开发的插件可在开发者模式下本地安装，不走市场。

---

## 3. 技术依赖清单

- 前端（已实现）：
  - `AppListPanel.vue`：应用列表组件（分组、拖拽、搜索、最近使用）。
  - `AppMarketPanel.vue`：应用市场首页（三标签：收录/探索/开发者）、分类、搜索。
  - `AppDetailPanel.vue` + `AppDetailActions.vue`：应用详情面板（权限展示、签名与来源、操作按钮组）。
  - `AppInstallTools.vue`：仓库锚定安装 + .spkg 侧载导入。
  - `AppExplorePanel.vue`：探索页（已验证全网广播、洗牌、搜索直达、详情 resolveRepo 校正）。
  - `apps-store.ts`：分组/最近使用/组织启用状态（localStorage mock）。
  - `apps-explore.ts`：探索页纯逻辑（过滤、洗牌、排序、展示字段口径）。
  - `space-visibility.ts`：插件按空间可见性过滤。
  - `pending-app.ts`：跨页面「打开应用详情」请求（全局搜索跳转）。
- 后端（已对接）：
  - `pluginMarket.list/install/uninstall/setEnabled/checkUpdates/upgrade`：市场与安装命令。
  - `pluginMarket.resolveRepo/installFromRepo/announceList/announceGet/announcePublish`：仓库与广播命令。
  - `pluginMarket.inspectLocal/importLocal`：侧载导入命令。
  - 各空间启用状态（个人/组织；组织管理员管理，localStorage mock 待内核接口）。
  - 应用分组/最近使用（localStorage mock 待内核接口）。

---

## 4. 未决问题

1. 恶意应用举报和降权机制：本期由官方市场源运营者人工处理；去中心化投票/举报机制放到多源阶段再设计。
