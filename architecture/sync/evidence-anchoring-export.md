# 存证锚定、导出包与独立核验工具设计（阶段四F）

> 状态：**已实施**（2026-09 阶段四F 落地）。
>
> 依据：[sync-and-evidence](sync-and-evidence)（默克尔根锚定为既定机制未
> 实现；导出包 + 独立核验工具「尚未实现」）、[community-affairs](community-affairs)
> （§45 法定人数快照 = 名册哈希 + 存证锚；§49 关闭条件只依赖内容不依赖
> 到达顺序；§81 签名包含存证锚；§185 导出包/核验工具是现实缺口，随首批
> 治理插件交付）。存证链实现：`code/core/src/evidence/`（chain.rs
> append/verify/headHash + canonical.rs canonical JSON + golden vectors）。
>
> 实施落点：`evidence/anchor.rs`（锚记录/默克尔树/分叉检测）、
> `evidence/export.rs`（导出包构建 + 五步核验）、`kernel/evidence_ops.rs`
> （锚定触发 + 导出 API）、`src/bin/evidence-verify.rs`（核验 CLI）、
> `sync/orgsync/builtin.rs` + `sync/versioned.rs`（org:evi:anchor: 纳管
> 三处）、`kernel/inbound_dm/orgsync/data.rs`（分叉留档挂点）、
> `app/src-tauri/src/commands/evidence.rs`（evidence-export 命令）；
> golden vectors `code/spec/vectors/evidence-anchor.json`。
>
> 实施偏差（待协议守护会签补记 sync-evidence §6/§9）：锚记录与 exporter
> 段**内嵌验签材料** `rootId`+`publicKey`（锚）/ `publicKey`（exporter）
> ——rootId = sha256hex(公钥) 不可逆推，不内嵌则消费方/独立核验方无法
> 验签；按 org/claim.rs nodeInfoClaim 既有模式，内嵌字段入签名载荷防
> 替换。锚定时机实现为「链头变化时」（doc 写入挂钩 + p2p 启动兜底 +
> 治理事件显式 API），与 §1.2 触发①②语义兼容（每日兜底由链头变化
> 幂等性覆盖——无变化不写锚）。

## 0. 前提认知（设计边界）

- 存证链是**每节点本地全局单链**（`doc:evidence:proof:{seq}`，条目含
  nodeId + 本地时钟），跨节点无全局全序、无权威墙钟（无 PBFT 是既定
  决策，不翻案）；
- 跨节点完整性互证 = 本设计的锚定机制；治理场景（事务容器/法定人数
  快照/签名包）需要的「存证锚」= 某锚点处各成员链状态的**可引用
  承诺**——本设计给出它的确切形态；
- 壳层已有三只读命令（`commands/evidence.rs`：head/verify/entry）——
  导出/核验在其上扩展，不动链本体语义。

## 1. 默克尔根跨节点锚定

### 1.1 两层结构（什么进树、根是什么）

1. **节点锚记录**（每节点一条，LWW 自覆盖）：声明本地链头承诺——
   `{ anchorV: 1, orgId, nodeId(设备 peerId), headSeq, headHash, ts, sig }`，
   `sig` 由该节点 root 身份签名（锚是节点级声明；组织内成员资格由
   既有成员表面确认）；签名载荷 = 其余字段的 canonical JSON；
2. **组织锚根**（纯派生，不落库为独立记录）：任一节点可对「当前已知
   全部成员锚记录」算默克尔根——叶 = 各锚记录的 canonical 哈希（按
   nodeId 字典序排序，奇数节点末叶复制，标准二叉），根 = 组织存证
   状态的**单哈希引用点**。治理签名包/法定人数快照引用 `(orgId,
   anchorRoot, ts)`——任何成员可用 inclusion proof 证明「我的链头
   在该根内」，核验方可独立重算根并验证证明。

树的输入是**锚记录集合**（不是逐条目）：链头 hash 本身已是单链的
密码学承诺，逐条目进树无增益；树的价值在「多成员承诺压缩为单根 +
inclusion proof」。

### 1.2 交换通道与触发

- 通道：orgsync 全员系统键族 `org:evi:anchor:{orgId}:{nodeId}`，并入
  org:structure@v1 键域（all-members，与 org:acl:/org:coll: 同列——**注**：
  `org:acl:` 键域已随 C7（encrypted 轴退役）从实现删除，本文为历史档案；
  前缀不与 legacy_org_key_scope 既有三族冲突）——零新通道；
- 触发：① 治理事件驱动（事务容器关闭/法定人数快照时锚一次——
  治理插件经内核 API 触发）；② 周期兜底（每日，随 L1 治理 tick
  节奏）；
- 个人域（pdsync 自设备）锚：本期不做（锚的价值场景在组织治理；
  自设备链一致性由 pdsync 既有反熵覆盖）。

### 1.3 冲突/分叉检测语义

- 同 nodeId 出现**回退**（headSeq 变小）或**同 seq 不同 hash** →
  分叉证据（两份签名锚并排即密码学可举证）→ 告警 + 治理面拒绝
  采纳该节点锚（本地标记，不网络隔离）；
- 锚旧于本地链头 → 正常（锚周期滞后，下次锚定收敛）；
- 锚 headSeq 大于本地链高 → 本地同步未收敛（提示先同步再引锚）。

## 2. 存证导出包

自包含单文件 JSON（canonical 序列化，全部哈希可离线复算；可打印，
适用街道办类线下提交场景）：

```json
{
  "formatVersion": 2,
  "scope": { "domain": "plugin:vote", "collection": "ballots", "orgId": "org_..." },
  "exporter": { "rootId": "...", "publicKey": "<b64>", "ts": 1720000000000, "sig": "<root 身份签名>" },
  "head": { "seq": 142, "hash": "<链头>" },
  "entries": [ /* 链 1..head.seq 全量（范围内） */ ],
  "anchors": [ /* 导出时刻已知的全部成员锚记录 */ ],
  "anchorRoot": "<默克尔根>", "anchorProofs": { "<nodeId>": ["<sibling hashes>"] },
  "roster": {
    "memberSetHash": "<64hex>",
    "anchor": { "orgId": "org_...", "anchorRoot": "<64hex>", "ts": 1720000000000 },
    "snapshot": [ { "identity": "<64hex>", "role": "admin" } ],
    "anchorProof": [ "<inclusion proof siblings>" ]
  },
  "spec": { "canonicalJson": "<规则摘要>", "specRef": "sync-evidence §x" }
}
```

- `exporter.sig` 覆盖包内其余全部字段（canonical 后签名）；
- `scope` 支持全链或按 domain/collection 收窄（治理导出按集合；
  全库导出为 data-mgmt 既有逻辑 dump 之外的**存证专用**面）；
- 包内含验证所需的全部材料：链 + 头 + 锚 + 根 + proof + 规格指针——
  核验方零外部依赖（§3）；
- **roster 段（2026-09-08 A11 增补，exportV 1→2）**：导出时刻组织名册
  快照（分层诚实第②层素材）。构建路径（`kernel/evidence_ops.rs` 编排）：
  导出方本地 `OrganizationRecord.members`（identity + role）→
  `memberSetHash`（`affair/snapshot.rs member_set_hash`，org-signature §3
  口径）→ **名册承诺须先在链上**（domain=orgId、collection=`roster` 的
  存证条目，承诺载荷无 ts 幂等——同名册重复导出不重写；未在链先追加
  再触发锚定，「先写条目后锚」与 affairs evi:resolution 同路径）→
  覆盖锚（导出方本机锚记录）的组织锚根 inclusion proof。迁移：
  `formatVersion` 1→2（含 roster 段）；旧工具遇 v2 fail-closed（未知版本
  报错即提示升级）；新工具验 v1 包第②层如实标注「本包不含名册快照」。
  golden vectors `code/spec/vectors/evidence-roster.json`。

## 3. 独立核验工具

- **形态**：core crate 新增 bin target `evidence-verify`
  （`code/core/src/bin/evidence-verify.rs`）——同 crate 直接复用
  `evidence`/`canonical` 模块（canonical 行为逐字节一致由 golden
  vectors 锁死），产出单一静态二进制；否决独立 crate（拆 lib 的
  公共化成本无收益）与 examples 级（demo 语义，不是工具）；
- **核验流程**（不依赖运行中节点、不联网）：
  ① 验导出者签名（rootId ⟹ 公钥）；
  ② 逐条重算条目 hash + prevHash 链校验（1..head.seq 连续）；
  ③ 锚记录逐条验签 + 重算 anchorRoot + 逐条 inclusion proof 验证；
  ④ 范围校验（entries 覆盖 scope 声明的 domain/collection）；
  ⑤ 分层报告（三层如实分列，不作「总体通过」）+ 退出码
  （0 通过 / 非 0 各项失败原因）；
  ⑥ **名册快照回查**（2026-09-08 A11 增补，v2 包）：复算 memberSetHash
  （snapshot ↔ 承诺）→ 复算 anchorRoot（包内锚集 ↔ roster 引用）→
  anchorProof inclusion（存在覆盖链内名册承诺条目的可验锚）→ **包内
  每条签名回查「签名者在快照中、当时角色满足策略」**（2026-09-08 裁定：
  导出者**在册即可**——导出是读侧行为，成员对自己持有的数据天然可导出，
  不强制 admin；锚签名者在册即可——任何成员的链头承诺都有效；admin 检查
  的落点是**包内治理签名的签名者角色须满足签名对应策略**——当前包格式
  不携带治理签名分量，随治理签名入包时按策略接线）。新写的包内名册回查
  逻辑，不复用 `verify_ladder_roster`（它只验 Ladder 形态）；
- **打印报告（2026-09-08 A12 增补）**：`--report` 输出单页可打印文本
  （材料摘要、签名清单[签名者 + 当时角色 + 有效性]、名册快照摘要、
  三层结论、锚引用）——纯文本等宽友好、不依赖 Spark 语义注释；
  路径 = 跑 CLI → 打印 → 手工签字 → 提交（patterns 配方五）；
- 分层诚实三层：① 完整性（链 + 锚 + 签名）② 成员资格（名册快照回查）
  ③ 业务资格（验证人凭证——当前包格式不携带，恒如实标注未覆盖）。

## 4. 与投票插件的依赖关系（裁决）

**存证底座不以投票插件为前提**：锚定/导出/核验是纯内核能力，投票
插件是其**首个真实消费者与验收场景**而非依赖。本期最小可用形态 =
通用存证导出（按 domain/collection 范围）+ 核验 CLI + 锚定交换，
验收用治理类测试集合（模拟投票集合：append-only + governance 声明 +
多节点锚定 + 导出 + 独立核验全链）；投票插件（阶段⑥）落地时只做
插件侧导出触发与呈现层，验收口径届时联动（community-affairs §185
「随首批治理插件交付」指消费面联动，不阻塞底座先行）。

## 5. 改动文件清单（预估）

| 文件 | 改动 |
| --- | --- |
| `code/core/src/evidence/anchor.rs`（新） | 锚记录构建/验签、默克尔树（构建/根/inclusion proof 生成与验证）、分叉检测 |
| `code/core/src/evidence/export.rs`（新） | 导出包构建（链收集 + 锚收集 + 签名） |
| `code/core/src/bin/evidence-verify.rs`（新） | 核验 CLI（§3 五步流程 + 报告 + 退出码） |
| `code/core/src/kernel/`（evidence_ops 或邻近） | 锚定触发 API（治理事件驱动 + 周期兜底接线） |
| `code/core/src/sync/orgsync/builtin.rs` | org:structure@v1 键域 + `org:evi:anchor:` 行 |
| `code/app/src-tauri/src/commands/evidence.rs` | 导出命令（`evidence-export`）；SDK 只读开放既有口径 |
| `code/spec/sync-evidence.md` + `spec/vectors/` | 锚记录/默克尔根/导出包线形 + vectors（**协议守护先行落笔**） |

## 6. 测试方案

- **golden vectors**：锚记录、默克尔根（奇/偶叶、单叶）、inclusion
  proof、导出包（协议守护先行）；
- **单测**：锚验签（篡改各字段拒绝）、树/证明往返、分叉检测三态
  （回退/同 seq 异 hash/正常滞后）、导出包构建与签名；
- **CLI 端到端**：构造合法包 → 通过；逐字段篡改（条目/hash/锚/签名/
  proof）→ 逐项失败且报告指明；断链（删中间条目）→ 失败；
- **e2e 双/三节点**：治理事件触发锚定 → 成员互收锚 → 各端独立算
  anchorRoot 一致 → 导出 → CLI 核验通过（含「核验机无成员表」的
  分层报告口径）；
- 回归：core 全量 + sync_evidence_vectors 绿。

## 7. 风险

- **canonical 行为是全部哈希的根基**：导出包/核验 CLI 复用同一份
  canonical 实现（同 crate），禁止在工具侧重写序列化（红线 5 既有）；
- 锚频率与流量：锚是单条 LWW 记录（每节点一条），周期兜底每日——
  流量可忽略；治理事件驱动锚定的频率由治理插件节制（内核侧按 from
  限流既有口径）；
- 锚不包含内容只含哈希——隐私面无新增（链头 hash 不泄露内容）；
- 分叉检测是「可举证告警」而非共识裁决——诚实边界：本机制检测
  分歧、不做裁决，裁决归治理层（与无 PBFT 决策一致）。

## 8. 分级

**本期做**：§1–§3 全部（锚定 + 导出 + 核验 CLI）+ §5 spec/vectors 先行
+ §6 测试；验收用模拟治理集合。

**可后续做**：包内附成员表存证锚快照（外部核验方的成员资格核验增强）；
个人域锚；投票/治理插件消费面联动（阶段⑥）。
