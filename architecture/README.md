# 架构师工作区

系统架构师的文档区：**系统设计正式文档 + 工作记录**。

- 本目录即系统设计文档的归属地——网络/同步/存证/身份/组织/插件体系/寻址/
  后台存活等**不涉及具体 UI 实现**的设计文档都在这里（原 `design/` 迁入）；
- 具体 UI 界面与交互的设计文档归 [UI 设计与开发](../ui/)；
- 工作过程记录（被否掉的方案、讨论过程、待决问题）也在本目录。
- 提示词见 `.codebuddy/agents/系统架构师.md`。

## 子目录

| 目录 | 主题 |
|---|---|
| [p2p/](p2p) | 网络层：节点发现、对等重发现、自认证寻址、跨组织通信、Android 通知存活 |
| [sync/](sync) | 同步与存证：个人数据同步、组织数据同步 |
| [plugins/](plugins) | 插件体系：开发指南、运行时、发布分发、空间与容器、路线图 |
| [identity/](identity) | 身份与信任：三层身份、组织模型、设备信任与生物识别 |

## 平铺文档

- [工程排期（todo.md）](todo.md) —— 开发任务唯一排期来源（任务包：目标架构文档 + 依赖 + 建议批次；从 code 仓库 docs/architecture/ 移入，工作记录归 wiki）
- [整体架构](architecture.md)
- [共同体与公共事务总体方案](community-affairs.md)：共同体域（组织加入组织）、事务容器、公共议题平台的技术可行性与总体方案（对应 product/community-model 与 product/public-topics）。⚠️ 2026-09-10 决策：组织与共同体合并为统一概念，"叶组织/共同体域"二分以 [docs/product/community/model.md](../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53
