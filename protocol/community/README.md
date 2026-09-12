# community 协议规格

> 共同体与公共事务（community-affairs）的字节级权威规格。状态：**协议先行（C0），尚无线上实现**——实现落地后本区必须回写对齐（代码规范 §六）。
> 依据：[共同体与公共事务总体方案](../../architecture/community-affairs)（设计定稿候选，决策点 1–6 已拍板）；产品语义权威：[共同体模型](../../product/community-model)、[公共议题平台](../../product/public-topics)。
>
> ⚠️ 决策变更（2026-09-10）：组织与共同体已合并为统一概念（成员分个人/组织两类，加入类型由创世策略声明；副本按全副本设备计数）。本区涉及"叶组织/共同体域"二分的规则以 [docs/product/community/model.md](../../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53。

## 命名纪律（红线）

- 实现层命名一律 **affair**（事务/议题容器）。现有 `org:tx:`（`core/src/org/tx.rs`，OrganizationTransactionRecord）是组织操作的**本地审计日志**，与事务容器无关；**禁止混用 `transaction`/`tx` 命名事务容器**。
- 存储键前缀 `affair:` 与 `org:tx:` 严格分域，任何同步白名单不得互相放行。

## 通用编码约定（全社区规格共用，不再逐文档重复）

- **canonical JSON**：一律 `sync-evidence`（已迁 code 仓库 docs/protocol/foundation/） §1 `normalizeObject` 规则（含嵌套字符串化与整数型 key 数值序行为）；所有哈希 = `sha256hex(normalizeObject(...))` 的 UTF-8 字节摘要，64 字符小写 hex。
- **签名**：Ed25519（PureEd25519，无预哈希），输出 64 字节签名的 **base64**（标准字母表含 padding）；公钥在协议载荷中 **base64（原始 32 字节，非 PEM）**（[org-record](../org/org-record) §1 惯例）。
- **身份 id**：个人 rootId 与一切派生域身份 id 均为 `sha256hex(原始 32 字节公钥)`（64 hex 小写），须匹配 `^[0-9a-f]{64}$`。
- **签名载荷统一口径**：`canonical(剔除 sig 的全部字段)` 的 UTF-8 字节（同 sync-evidence §6 锚记录口径）；组织签名包的分量载荷另有组合规则，见 [org-signature](org-signature) §2。
- **时间字段**：Unix 毫秒；声明时间的新鲜度容忍 ±10 分钟（nodeInfoClaim 先例，[org-claim](../org/org-claim) 校验链第 2 步 `NODE_INFO_CLAIM_MAX_AGE_MS`）。时间语义的硬规则见 `affair`（已迁 code 仓库 docs/protocol/affairs/） §7。

## 文档索引

| 文档 | 内容 |
| --- | --- |
| `affair`（已迁 code 仓库 docs/protocol/affairs/） | 事务容器线形：创世记录与 affairId、操作日志（DAG 自链）、规则文档与集体决策机制、决议产物、事务间引用、主持人展示层操作、时间语义、存储键 |
| [org-genesis](org-genesis) | 创世策略记录与新 orgId（`org_<64hex>` 自认证）、legacy 并存互绑（决策点 1 = C1）、域类型 leaf/community、成员 kind person/org 扩展、组织域身份派生、成环禁令（⚠️ 域类型二分与 kind 硬规则已于 2026-09-10 决策变更，见该篇篇首标注，待 A53 改写） |
| [org-signature](org-signature) | 组织签名包线形、策略文档与 policyHash、名册状态承诺、五步验证链（回查历史名册）、legacy 降级标注 |
| `credential`（已迁 code 仓库 docs/protocol/community/） | 资格凭证 schema 与 credId、注销列表（append-only 签名日志 + 头承诺）、验证人信任声明、同人关联声明（opt-in） |
| `read-gate`（已迁 code 仓库 docs/protocol/community/） | 读授权门禁：`org:coll` readPolicy 扩展、orgq-req 的凭证呈现段、数据账号侧验证链（对齐策略引擎 B1 最小规则集） |
| `affair-metadata`（已迁 code 仓库 docs/protocol/affairs/） | 议题元数据面：gossip 主题 `spark-affair-meta`、元数据公告线形与修订链验证、indexer 收录约定 |

## Golden vectors

向量文件：`code/spec/vectors/community.json`（生成器 `code/spec/gen-community-vectors.mjs`——C0 期参考实现自产；C1 affair 组由 `code/core/examples/gen_community_affair_vectors.rs` 自产回填并对 C0 affair 组逐字节复核，C2 credential/read-gate 组由 C2 生成器回填）。消费测试：`code/core/tests/community_affair_vectors.rs`（C1 affair 组）、`code/core/tests/community_credential_vectors.rs`（C2 credential/read-gate 组）。各文档末节的「验收向量」清单即 case 组登记；仍为占位的部分（阶梯推导、环检查等）提取计划见 `affair`（已迁 code 仓库 docs/protocol/affairs/） §12。
