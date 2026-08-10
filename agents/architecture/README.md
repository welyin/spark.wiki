# 架构师工作区

系统架构师的文档区：**系统设计正式文档 + 工作记录**。

- 本目录即系统设计文档的归属地——网络/同步/存证/身份/组织/插件体系/寻址/
  后台存活等**不涉及具体 UI 实现**的设计文档都在这里（原 `design/` 迁入）；
- 具体 UI 界面与交互的设计文档归 [UI 设计与开发](../ui/)；
- 工作过程记录（被否掉的方案、讨论过程、待决问题）也在本目录。
- 提示词见 [Agent 提示词](../../dev/agent-prompts.md)「系统架构师」。

## 设计文档索引

- [整体架构](architecture.md)
- [个人空间、组织与插件的关系](spaces-and-plugins.md)
- [插件体系设计](plugin_system.md)
- [插件间接口契约设计](plugin-interop.md)
- [插件数据 API（declareCollection 权限说明）](plugin-data-api.md)
- [组织与网络设计](organization.md)
- [组织数据同步设计（账号角色模型）](org-data-sync.md)
- [个人数据同步设计（数据库层向量时钟）](personal-data-sync.md)
- [同步与存证设计](sync-and-evidence.md)
- [自认证组织寻址与跨组织异步投递](self-certifying-addressing.md)
- [节点重新寻址：基于 DHT 的方案](peer-rediscovery.md)
- [设备信任与生物识别](device-trust-and-biometric.md)
- [Android 消息提醒与后台存活](android-notifications.md)
