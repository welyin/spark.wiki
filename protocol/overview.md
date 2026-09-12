# 协议规格

> ⚠️ 迁移说明（2026-09）：本文所列规格本体（26 篇已定稿线形规格）已迁入 code 仓库 `docs/protocol/`，权威以该仓为准；本文留档，不再维护。

> 本目录是星火全部协议与算法的**字节级权威**。Wiki 其他页面（设计文档、开发指南）均为导读与说明；实现、测试、互通实验与本文档不一致时，以本文档为准。修改协议行为的流程：**先改本目录规格与 golden vectors，再改实现**。

五份规格基于 code 仓库 `code/spec/` 迁移并持续演进（不再「原样迁移」）：p2p 的 DHT 三件套（§13-17）与 dm 直连协议（§19）、org 的 §13-17 均为 TS 所没有的 Rust 侧新增协议先行规格，wiki 领先于 code/spec：

| 规格 | 覆盖 |
| --- | --- |
| `identity`（已迁 code 仓库 docs/protocol/foundation/） | 助记词与派生路径、SLIP-0010、rootId、域身份、v2/v1 备份加解密、用户资料 |
| `sync-evidence`（已迁 code 仓库 docs/protocol/foundation/） | canonical JSON（所有哈希的根基）、存证链条目与链式规则、集合策略注册表、版本向量与 LWW 裁决、applyRemoteUpdate 流程、存证节点锚记录/组织锚根默克尔树/分叉检测/导出包（§6–§10，阶段四F 协议先行） |
| [p2p](p2p) | pubsub 信封与签名、直连协议帧、node-announce、peer-exchange、org-recovery、org-share/org-pull 线形、版本探测、邻居池、互通验证记录、DHT 三件套（§13-17：公共 DHT 承载、node-challenge、组织级私有 DHT、自认证组织地址记录）、dm 直连协议（§19 `/spark/dm/1.0.0`，1:1 消息与好友请求）、org-mail 直连协议（§21 `/spark/org-mail/1.0.0`，跨组织网关邮箱）、应用消息（§20 服务号模型：应用会话/消息结构、summary 不变量、限流、存储键） |
| [org](org) | 邀请码编码与校验、组织记录与合并、nodeInfoClaim 签发/校验（应用面 P2 已退役，规格在案）、加入流程、org-share/org-pull 编排、sync-state 记账、K 副本统计口径、org-recovery 组织侧 |
| `data-mgmt`（已迁 code 仓库 docs/protocol/foundation/） | 数据分级常量、用量统计、L1 过期清理、L2 手动 purge、purge 水位线、治理服务编排、全库导出 |
| `plugin-dist`（已迁 code 仓库 docs/protocol/plugins/） | 插件分发：仓库地址 id 语法与规范化、spark-plugin.json 声明文件字段、URL 模板与镜像展开、双源交叉、验证算法与安装流程、update-manifest 校验、错误码 |
| [community](community) | 共同体与公共事务（community-affairs C0，协议先行尚无实现）：affair 事务容器（创世/操作日志 DAG/集体决策机制/决议/时间语义）、创世策略记录与新 orgId（C1 双形态）、组织签名包、资格凭证与注销列表、读授权门禁、议题元数据面 gossip |

## Golden vectors

向量文件**留在 code 仓库** `code/spec/vectors/`（identity.json / org.json / sync-evidence.json / dm_envelope.json / community.json 等）——cargo 测试（`code/core/tests/*_vectors.rs`）直接消费，不随文档迁移。本目录文档中涉及向量的引用均指向该位置。community.json 由 `code/spec/gen-community-vectors.mjs`（C0 参考实现）生成，消费测试 `community_vectors.rs` 随 C1 建立。
