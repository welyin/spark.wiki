# 网络（P2P）

本目录收录 P2P 网络层的系统设计文档：节点寻址、跨组织通信、移动端存活。

## 文档索引

- [节点重新寻址（DHT 方案）—— 核心设计](peer-rediscovery) —— WiFi/蜂窝切换后 DHT 竞速恢复连接，relay 预约，优先类目 peer 集合，安全性分析
- [节点重新寻址—— 实施追踪](peer-rediscovery-implementation) —— 分阶段实施计划、常量配置、模块映射、测试计划
- [自认证组织寻址与跨组织异步投递](self-certifying-addressing) —— 组织地址自认证、公共 DHT 解析、网关邮箱跨组织投递
- [Android 消息提醒与后台存活](android-notifications) —— 系统通知、前台服务保活、无服务器模型的硬边界、转发通知插件
- [Kad 路由表地址过滤：连接风暴（AddrInUse）修复](kad-addr-filtering) —— identify 灌 kad 零过滤自撞本机监听地址的 root fix 设计裁决
- [P2P WrongPeerId 跨机地址污染修复](wrong-peer-id-address-pollution) —— observe/AutoNAT 私网 external 广播污染 + M9 收敛 + 黑名单防回灌的设计裁决
- [DHT 记录重发：让 libp2p 全管 vs 保留手动周期重发](dht-republish-libp2p) —— 节点存在记录必须保留手动重发（内容需刷新）的架构裁决
- [应用层连接确认事件（PeerAppReady）](peer-app-ready-event) —— transport 层 ConnectionEstablished 误当应用层就绪导致 P2P 循环拨号的根因修复：新增应用层就绪事件驱动业务投递
- [移动端叶子模式实施设计](mobile-leaf-mode) —— 手机只消费不服务：自设备多连接、组织单连接；kad client 化、gossipsub/announce/peer-exchange 全砍（上游产品设计 product/mobile-leaf-mode，决策已拍板）
- [Relay 实施设计](relay-implementation) —— relay 单层模型落地：AutoNAT 自动启停、spark:relay 共享池、候选排序纪律、托管节点向导（上游 product/relay-strategy，已拍板）
