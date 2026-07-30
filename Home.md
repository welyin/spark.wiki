# 星火 Spark Wiki

**星火 Spark 是一套去中心化的协作平台**——以「单一 Rust 内核 + 插件应用」架构，自托管、无中心服务器，形态对标飞书/钉钉/企业微信：内置消息（IM）与通讯录，组织协作与业务功能以插件应用形式扩展，并提供插件应用市场。

数据由成员自己的设备共同持有，治理操作全程链式存证；消息（1:1 单聊）与通讯录（好友/成员）是内核+壳层内置的系统功能，朋友圈、群聊、论坛、投票等业务是插件。民间自治共同体的公共事务治理（如业委会投票）是目标场景之一。阶段一北极星：**IM 协作真实落地（消息、通讯录、空间导航、应用市场可用）**；「业委会投票 + 街道办存证」降级为阶段一之后的验证里程碑之一。

---

## 当前状态

项目处于 **Rust 重写阶段③（Tauri PC 壳切换）收尾、阶段④（协作功能内置）已完成** 的状态，monorepo 位于 [welyin/spark](https://github.com/welyin/spark)：

- **阶段① 协议规格 + golden vectors**：完成。五份规格（[协议规格专区](协议规格)）+ 逐字节对齐向量。
- **阶段② spark-core 内核移植**：完成。全部模块落地，Rust 测试全绿；Rust↔TS 双端互通四场景 PASS。
- **阶段③ Tauri PC 壳切换**：开发完成。命令层（90+ 个 Tauri 命令）内嵌内核；插件 `file://` 安装链路端到端验证通过。收尾剩余：GUI 全量人工验证后删除旧 TS 主进程（旧仓库随后退役）。
- **阶段④ 协作功能内置（消息 + 通讯录 + 新 UI）**：完成。详见下方「近期已落地」。
- **阶段⑤ Tauri 移动壳**：待启动（与 PC 共用 `code/app` 工程，`tauri android init`，Android 先行）。
- **阶段⑥ 验证里程碑（业委会投票 + 街道办存证）**：待启动（投票插件 + 存证导出 + 试点）。

### 近期已落地（内核 + 新 UI）

- **消息（IM）**：内核 `message` 模块（sled 持久化）+ `/spark/dm/1.0.0` 直连协议（Ed25519 根身份签名信封）+ `messages.*` 命令域；发送/重发/撤回/置顶/免打扰/草稿全部落库，状态流转真实（sending→delivered→read）。
- **通讯录**：内核 `contact` 模块（朋友/申请/标签/分组树持久化）+ `contacts.*` 命令域；好友申请双向确认走 `/spark/dm/1.0.0` 直连，扫码名片添加链路已通，拉黑已生效。
- **新 UI**：顶部空间导航 + 左侧 rail 重构，消息/通讯录/应用与市场/设置页按 UI 定稿落地（见 [UI 设计总览](ui/Home)）。
- **身份三层**：根身份 / 个人空间身份 / 组织身份。

详细排期与验收标准见 [开发计划](development_plan)。

## 文档导航

### 设计文档

- [整体架构](architecture) —— monorepo 布局、内核边界、壳层职责、插件边界
- [空间与插件模型](spaces-and-plugins) —— 双轨容器模型、个人空间与组织边界、插件实例隔离
- [自认证组织寻址与跨组织异步投递](self-certifying-addressing) —— 自认证地址、跨组织离线投递
- [同步与存证](sync-and-evidence) —— 集合同步策略、版本向量、水位线、存证链
- [组织与网络](organization) —— 身份体系、邀请码、nodeInfoClaim、K 副本、覆盖网恢复
- [插件体系](plugin_system) —— 清单、SDK、权限分级、打包签名、市场信任链

#### UI 设计

- [UI 设计总览](ui/Home) —— 桌面端/移动端 UI 设计文档目录
- [顶部空间导航栏](ui/ui-space-navbar) —— 顶部空间切换、左侧 rail、设置页
- [消息（聊天）](ui/ui-messages) —— 1:1 聊天、链接预览、通知、加密与离线投递
- [通讯录](ui/ui-contacts) —— 朋友/成员通讯录、标签、个人面板、权限设置
- [应用与市场](ui/ui-apps-market) —— 应用列表与分组、应用市场、安装/启用/禁用

### 协议规格（字节级权威）

- [协议规格专区](协议规格) —— 五份规格总览与权威次序说明
- [identity](identity) / [sync-evidence](sync-evidence) / [p2p-messages](p2p-messages) / [org](org) / [data-mgmt](data-mgmt)

### 开发与计划

- [开发计划](development_plan) —— 产品定位与北极星、六阶段计划、插件优先级、遗留决策点
- [插件开发指南](plugin_development) —— 插件结构、SDK 接口、同步策略、打包发布全流程
- [测试体系](testing) —— 单测、golden vectors、互通实验、人工验证清单

---

> 本 Wiki 与 [welyin/spark](https://github.com/welyin/spark) 代码仓库同步演进。协议与算法的**字节级权威**是 [协议规格专区](协议规格)（`protocol/`，随 code 仓库 spec 同步）与 golden vectors（code 仓库 `spec/vectors/`）；若 Wiki 其他页面与实现不一致，以代码与协议规格为准，并在对应页面记录偏差。
>
> 旧 Electron 时代的 Wiki（desktop-wiki）已冻结，仅作历史参考。
