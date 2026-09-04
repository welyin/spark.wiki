# p2p 协议规格

> P2P 消息与协议的字节级权威规格。从 p2p-messages.md 拆分而来（原 635 行 / 20 个 H2）。

| 文档 | 内容 |
| --- | --- |
| [p2p-netstack](p2p-netstack) | 网络栈、topic、帧约定、版本探测、keepalive |
| [p2p-envelope](p2p-envelope) | pubsub 信封与签名 |
| [p2p-node-announce](p2p-node-announce) | node-announce |
| [p2p-peer-exchange](p2p-peer-exchange) | peer-exchange |
| [p2p-org-recovery](p2p-org-recovery) | org-recovery 直连协议 |
| [p2p-org-sync](p2p-org-sync) | org-share 直连协议 |
| [p2p-neighbors](p2p-neighbors) | 邻居记录与活跃度 |
| [p2p-dht](p2p-dht) | DHT 三件套 |
| [p2p-dm](p2p-dm) | dm 直连协议（1:1 消息与好友） |
| [p2p-app-messages](p2p-app-messages) | 应用消息（服务号模型） |
| [p2p-known-issues](p2p-known-issues) | 常量速查与已知不一致 |
| [p2p-org-mail](p2p-org-mail) | org-mail 直连协议（跨组织网关邮箱，§21，协议先行于实现） |
| [dcutr-cosign](dcutr-cosign) | 阶段四D dcutr 打洞接入的协议守护会签记录（p2p-netstack §1.1） |
