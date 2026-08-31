# 同步（sync）

本目录收录同步与存证相关的系统设计文档。

## 文档索引

- [个人数据同步——核心设计](personal-data-sync) —— 个人域全量同步协议（pdsync），向量时钟裁决，存储层改造，删除日志
- [同步风暴修复](sync-storm-fix) —— 旧同步通道（contact-sync/conv-sync/device-sync）退役与远端合入记账统一，防回声加固
- [个人数据同步——消息窗口与附件](personal-data-sync-windows) —— 消息历史窗口同步，每设备可配，附件按策略拉取
- [个人数据同步——分期与插件 API](personal-data-sync-phases) —— 分期计划、灰度迁移、插件数据声明式存储
- [组织数据同步设计（账号角色模型）](org-data-sync) —— 组织域账号角色模型，数据账号与成员账号，驻留策略，encrypted 保密集合
- [同步与存证设计](sync-and-evidence) —— 集合同步策略（append-only / LWW / governance），存证链，水位线
