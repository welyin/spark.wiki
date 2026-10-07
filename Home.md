# 星火 Spark Wiki

**星火 Spark 是一套去中心化的协作平台**——以「单一 Rust 内核 + 插件应用」架构，自托管、无中心服务器，形态对标飞书/钉钉/企业微信：内置消息（IM）与通讯录，组织协作与业务功能以插件应用形式扩展，并提供插件应用市场。

数据由成员自己的设备共同持有，治理操作全程链式存证；消息（1:1 单聊）与通讯录（好友/成员）是内核+壳层内置的系统功能，朋友圈、群聊、论坛、投票等业务是插件。民间自治共同体的公共事务治理（如业委会投票）是目标场景之一。阶段一北极星：**IM 协作真实落地（消息、通讯录、空间导航、应用市场可用）**；「业委会投票 + 街道办存证」降级为阶段一之后的验证里程碑之一。

---

## 当前状态

项目处于 **阶段①③④完成、阶段⑤ Android 侧已落地、下一步重心转入阶段⑥ Spark 自举（业务插件产品设计先行）** 的状态，monorepo 位于 [welyin/spark](https://github.com/welyin/spark)：

- **阶段① 协议规格 + golden vectors**：完成。五份规格（[协议规格总览](overview)）+ 逐字节对齐向量。
- **阶段② spark-core 内核移植**：平台内核完成，全部模块落地，Rust 测试全绿；Rust↔TS 双端互通四场景 PASS。经济内核（积分发行/兑付/恒等式）未实现——2026-10-07 决策暂缓，不再作为阶段⑥自举的前置。
- **阶段③ Tauri PC 壳切换**：完成。命令层（90+ 个 Tauri 命令）内嵌内核；插件 `file://` 安装链路端到端验证通过；旧 TS 主进程已删除、旧仓库已退役。
- **阶段④ 协作功能内置（消息 + 通讯录 + 新 UI）**：完成。详见下方「近期已落地」。
- **阶段⑤ Tauri 移动壳**：Android 侧已落地（SQLite 存储后端、P2P 前台服务保活链、移动端生物识别解锁、移动端 UI 组件）；**iOS 适配正式挂起**（2026-10-07 决策：iOS 上架——App Store 审核/分发——存在很大障碍，移动端先只做 Android）；剩余邀请码扫码加入。
- **阶段⑥ 验证里程碑一（Spark 自举）**：待启动，**为下一步工作重心**——2026-10-07 决策：自举业务插件从产品设计入手。底座侧：共同体与公共事务审计 19 项已于 2026-09-07 全部销项。
- **阶段⑦ 验证里程碑二（业委会投票 + 街道办存证）**：待启动（投票插件 + 存证导出 + 试点）。

### 近期已落地（内核 + 新 UI）

- **消息（IM）**：内核 `message` 模块（sled 持久化）+ `/spark/dm/1.0.0` 直连协议（Ed25519 根身份签名信封）+ `messages.*` 命令域；发送/重发/撤回/置顶/免打扰/草稿全部落库，状态流转真实（sending→delivered→read）。
- **通讯录**：内核 `contact` 模块（朋友/申请/标签/分组树持久化）+ `contacts.*` 命令域；好友申请双向确认走 `/spark/dm/1.0.0` 直连，扫码名片添加链路已通，拉黑已生效。
- **新 UI**：顶部空间导航 + 左侧 rail 重构，消息/通讯录/应用与市场/设置页按 UI 定稿落地（见 [UI 设计总览](ui-Home)）。
- **身份三层**：根身份 / 个人空间身份 / 组织身份。

详细排期与验收标准见 [开发计划](development_plan)。

---

## 文档导航

文档按角色分区维护（各角色各自产出、各自回写），归属不清时查阅 [文档归属标准](document-ownership)：

### 产品方向（产品制作人）

- [开发计划](development_plan) —— 产品定位与北极星、六阶段计划、插件优先级、遗留决策点
- [Agent 提示词](agent-prompts) —— 10 个 Agent 角色的职责定义与协作关系
- 插件创意：[机器人 Bot](bot) / [AI 聊天机器人](ai-bot) / [业主自治业务插件](hoa-plugins) / [朋友圈](moments) / [通知转发](notify-relay)

### 系统架构（系统架构师）

- [整体架构](architecture) —— monorepo 布局、内核边界、壳层职责、插件边界
- [空间与插件模型](spaces-and-plugins) —— 双轨容器模型、个人空间与组织边界、插件实例隔离
- [插件体系](plugin_system) —— 清单、SDK、权限分级、打包签名、市场信任链
- [插件间接口契约](plugin-interop) / [插件数据 API](plugin-data-api)
- [插件开发指南](plugin_development) —— 插件结构、SDK 接口、同步策略、打包发布全流程
- [自认证组织寻址与跨组织异步投递](self-certifying-addressing) —— 自认证地址、跨组织离线投递
- [组织与网络](organization) / [组织数据同步](org-data-sync)
- [同步与存证](sync-and-evidence) —— 集合同步策略、版本向量、水位线、存证链
- [个人数据同步（向量时钟）](personal-data-sync)
- [设备信任与生物识别](device-trust-and-biometric)
- [节点重新寻址（DHT）](peer-rediscovery)
- [Android 消息提醒与后台存活](android-notifications)

### UI 设计（UI 设计与开发）

- [UI 设计总览](ui-Home) —— 桌面端/移动端 UI 设计文档目录
- [顶部空间导航栏](space-navbar) —— 顶部空间切换、左侧 rail、设置页
- [消息（聊天）](messages) —— 1:1 聊天、链接预览、通知、加密与离线投递
- [通讯录](contacts) —— 朋友/成员通讯录、标签、个人面板、权限设置
- [应用与市场](apps-market) —— 应用列表与分组、应用市场、安装/启用/禁用

### 协议规格（协议守护）

- [协议规格总览](overview) —— 五份规格总览与权威次序说明
- `identity`（已迁 code 仓库 docs/protocol/foundation/） / `sync-evidence`（已迁 code 仓库 docs/protocol/foundation/） / [p2p](p2p) / [org](org) / `data-mgmt`（已迁 code 仓库 docs/protocol/foundation/） / `plugin-dist`（已迁 code 仓库 docs/protocol/plugins/）

### 测试体系（测试工程师）

- [测试体系](testing) —— 单测、golden vectors、互通实验、人工验证清单

### 代码规范（代码评审）

- `代码规范`（已迁 code 仓库 docs/dev/） —— 全仓库统一编码约定

### 调试（调试排障）

- [Android 真机调试](android_debug) —— Tauri 2.x 移动端环境搭建、JDK/NDK/SDK 配置、USB 调试

---

> 本 Wiki 与 [welyin/spark](https://github.com/welyin/spark) 代码仓库同步演进。协议与算法的**字节级权威**是协议守护工作区中的协议规格（`protocol/`，随 code 仓库 spec 同步）与 golden vectors（code 仓库 `spec/vectors/`）；若 Wiki 其他页面与实现不一致，以代码与协议规格为准，并在对应页面记录偏差。
>
> 旧 Electron 时代的 Wiki（desktop-wiki）已冻结，仅作历史参考。
