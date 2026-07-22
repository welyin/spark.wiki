# 星火 Spark Wiki

**星火 Spark 是一套面向民间自治共同体的分布式可信协作底座**——以「单一 Rust 内核 + 插件应用」架构，帮助小区业主、公益社团、商户联盟等群体在无可信中心、无第三方背书的前提下，可信地开展公共事务治理。

数据由成员自己的设备共同持有，业务功能全部以插件形式存在，治理操作全程链式存证。阶段一北极星：**一个真实的业委会，用星火完成一次真实投票，结果被街道办接受。**

---

## 当前状态

项目处于 **Rust 重写阶段③（Tauri PC 壳切换）收尾**，monorepo 位于 [welyin/spark](https://github.com/welyin/spark)：

- **阶段① 协议规格 + golden vectors**：完成。五份规格（[协议规格专区](protocol/README.md)）+ 逐字节对齐向量。
- **阶段② spark-core 内核移植**：完成。全部模块落地，282 个 Rust 测试全绿；Rust↔TS 双端互通四场景 PASS。
- **阶段③ Tauri PC 壳切换**：开发完成。命令层（54 个 Tauri 命令）内嵌内核，renderer 复用旧 Vue UI 零改动；插件 `file://` 安装链路端到端验证通过。收尾剩余：GUI 全量人工验证后删除旧 TS 主进程（旧仓库随后退役）。
- **阶段④ Tauri 移动壳**：待启动（Android 先行）。
- **阶段⑤ 回北极星**：待启动（投票插件 + 存证导出 + 试点）。

详细排期与验收标准见 [开发计划](dev/development_plan.md)。

## 文档导航

### 设计文档

- [整体架构](design/architecture.md) —— monorepo 布局、内核边界、壳层职责、插件边界
- [同步与存证](design/sync-and-evidence.md) —— 集合同步策略、版本向量、水位线、存证链
- [组织与网络](design/organization.md) —— 身份体系、邀请码、nodeInfoClaim、K 副本、覆盖网恢复
- [插件体系](design/plugin_system.md) —— 清单、SDK、权限分级、打包签名、市场信任链

### 协议规格（字节级权威）

- [协议规格专区](protocol/README.md) —— 五份规格总览与权威次序说明
- [identity](protocol/identity.md) / [sync-evidence](protocol/sync-evidence.md) / [p2p-messages](protocol/p2p-messages.md) / [org](protocol/org.md) / [data-mgmt](protocol/data-mgmt.md)

### 开发与计划

- [开发计划](dev/development_plan.md) —— 五阶段计划、北极星、插件优先级、遗留决策点
- [插件开发指南](dev/plugin_development.md) —— 插件结构、SDK 接口、同步策略、打包发布全流程
- [测试体系](dev/testing.md) —— 单测、golden vectors、互通实验、人工验证清单

---

> 本 Wiki 与 [welyin/spark](https://github.com/welyin/spark) 代码仓库同步演进。协议与算法的**字节级权威**是 [协议规格专区](protocol/README.md)（`protocol/`，随 code 仓库 spec 同步）与 golden vectors（code 仓库 `spec/vectors/`）；若 Wiki 其他页面与实现不一致，以代码与协议规格为准，并在对应页面记录偏差。
>
> 旧 Electron 时代的 Wiki（desktop-wiki）已冻结，仅作历史参考。
