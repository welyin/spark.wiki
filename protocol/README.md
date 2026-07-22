# 协议规格专区

> 本目录是星火全部协议与算法的**字节级权威**。Wiki 其他页面（设计文档、开发指南）均为导读与说明；实现、测试、互通实验与本文档不一致时，以本文档为准。修改协议行为的流程：**先改本目录规格与 golden vectors，再改实现**。

五份规格原样迁移自 code 仓库 `code/spec/`（随协议演进保持同步）：

| 规格 | 覆盖 |
| --- | --- |
| [identity.md](identity.md) | 助记词与派生路径、SLIP-0010、rootId、域身份、v2/v1 备份加解密、用户资料 |
| [sync-evidence.md](sync-evidence.md) | canonical JSON（所有哈希的根基）、存证链条目与链式规则、集合策略注册表、版本向量与 LWW 裁决、applyRemoteUpdate 流程 |
| [p2p-messages.md](p2p-messages.md) | pubsub 信封与签名、直连协议帧、node-announce、peer-exchange、org-recovery、org-share/org-pull 线形、版本探测、邻居池、互通验证记录 |
| [org.md](org.md) | 邀请码编码与校验、组织记录与合并、nodeInfoClaim 签发/校验/应用、加入流程、org-share/org-pull 编排、sync-state 记账、K 副本统计口径、org-recovery 组织侧 |
| [data-mgmt.md](data-mgmt.md) | 数据分级常量、用量统计、L1 过期清理、L2 手动 purge、purge 水位线、治理服务编排、全库导出 |

## Golden vectors

向量文件**留在 code 仓库** `code/spec/vectors/`（identity.json / org.json / sync-evidence.json）——cargo 测试（`code/core/tests/*_vectors.rs`）直接消费，不随文档迁移。本目录文档中涉及向量的引用均指向该位置。
