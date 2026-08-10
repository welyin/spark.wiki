# 网络（P2P）

本目录收录 P2P 网络层的系统设计文档：节点寻址、跨组织通信、移动端存活。

## 文档索引

- [节点重新寻址（DHT 方案）—— 核心设计](peer-rediscovery) —— WiFi/蜂窝切换后 DHT 竞速恢复连接，relay 预约，优先类目 peer 集合，安全性分析
- [节点重新寻址—— 实施追踪](peer-rediscovery-implementation) —— 分阶段实施计划、常量配置、模块映射、测试计划
- [自认证组织寻址与跨组织异步投递](self-certifying-addressing) —— 组织地址自认证、公共 DHT 解析、网关邮箱跨组织投递
- [Android 消息提醒与后台存活](android-notifications) —— 系统通知、前台服务保活、无服务器模型的硬边界、转发通知插件
