# org 域 vv 折叠失明修复 — 协议守护会签记录

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：[org-orgsync](org-orgsync) §20.3 折叠 vv 条目新增的 vv 计数语义注记
> 依据文档：[org-vv-fix](../../architecture/sync/org-vv-fix)（设计）、
> [org-vv-fix-review](../../review/org-vv-fix-review)（评审）、
> [sync-storm-fix §Z.4](../../architecture/sync/sync-storm-fix)（个人域 2026-08-30
> per-key → per-node 先例）
> 结论：**修订后通过**（注记原文准确、无需改动；顺带修订 §20.4 示例漂移一处，见 §3）

## 1. §20.3 注记逐句核对（规格 vs 实现）

注记原文：「vv 分量为该节点 **per-node 单调序号**——节点全局分配器
`p2p:vvseq:{nodeId}` 逐次 +1，跨个人域/组织域共享一条单调序列，非 per-key
计数，与个人域同口径」。

| 注记分句 | 实现核对 | 结论 |
| --- | --- | --- |
| vv 分量为 per-node 单调序号 | `sync/versioned.rs:156-173` `bump_local`（vv 本机分量取 per-node 单调序号）；`sync/personal.rs:16-22` 注释同口径 | ✅ |
| 节点全局分配器 `p2p:vvseq:{nodeId}` | `sync/personal.rs:23-25` `vv_seq_key` = `p2p:vvseq:{nodeId}`；`current_vv_seq` 读取/种子（:36-57），`vv_seq_batch_op` 随记录同 batch 落库（:28-30） | ✅ |
| 逐次 +1 | 每次受管本地写取 `current_vv_seq + 1`：`versioned.rs:172-173`（batch 内逐条 +1、末尾随序号键原子持久化，:281-285）、`orgsync/dlog.rs:293`（`org_tombstone_local`）、`meta.rs:127`（`generate_updated_meta`） | ✅ |
| 跨个人域/组织域共享一条单调序列 | 四条写入口（VersionedStorage 受管前缀含 `orgd:`/`org:coll:`/`org:acl:`，versioned.rs:107-117；`put_personal`/`delete_personal`；`org_tombstone_local`；`generate_updated_meta`）同穿 `current_vv_seq` 一个分配器，org 与个人记录同处 `pmeta:` 键空间（**C7 注记**：`org:acl:` 已随 encrypted 轴退役移出受管前缀，`versioned.rs:112` 注释同口径） | ✅ |
| 非 per-key 计数 | 本次修复即消除 orgq 删除分支与 `generate_updated_meta` 两处 per-key bump（设计 §1.1 D1/D2） | ✅ |
| 与个人域同口径 | sync-storm-fix §Z.4（2026-08-30）：个人域已改 per-node 单调序号并验证收敛 | ✅ |
| 折叠「逐 nodeId 取 max，同 pdsync §5.1」（既有句） | `orgsync/collect.rs` 折叠逐 nodeId 取 max（含墓碑 pmeta）；architecture personal-data-sync §5.1：「逐 nodeId 取 max 折叠成一个 vv 摘要」 | ✅ |

**与 pdsync 既有协议规格无矛盾**：protocol/p2p/personal-data-sync.md（pdsync 字节级
权威）只钉 hello 的 `"vv": {...}` 形状，未写计数语义；§20.3 注记补的是语义层，
不与任何既有规格条文冲突。

## 2. 信封线形零变化核对

- 本次改动文件清单（评审 §1）不含 `sync/orgsync/envelope.rs`；构造器
  `build_orgsync_hello/need/data_batch` 字段集与 §20.3/§20.4 规格示例逐字段一致：
  - hello：`orgId` / `collections{name@v{version}: {vv, dlogAck}}` / `roles` /
    `deviceClass`（`degraded` 为可选附加字段，§20.3 已述）；
  - need：`orgId` / `collection` / `knownVv` / `dlogAck`；
  - data：`orgId` / `collection` / `records[{key, value, meta, dseq?}]` /
    `batchSeq`（0 基）/ `batchTotal`；
- 变化的只是 vv 数值的**生成语义**（per-key → per-node），线形字节级零变化，
  无既有 golden vectors 失效。

## 3. orgsync golden vectors 逐字段核对 + 顺带修订

`code/spec/vectors/orgsync.json`（消费测试 `code/core/tests/orgsync_vectors.rs`）
与 §20.3/§20.4 线形逐字段核对：三组信封字段集、记录 meta 形状、墓碑形态
（value 恒 null、`tombstone: true`、`dseq` 携带）全部一致。

**发现并修订一处规格示例漂移**（本会签直接回写，属「规格没跟上实现」）：

- §20.4 data 示例普通记录 meta 原写 `"tombstone": false`——线上普通记录 meta
  **不携带** `tombstone` 键（`sync/meta.rs:32` `skip_serializing_if =
  "Option::is_none"`；`bump_local` 清为 None），向量与 parse 往返均证实省略。
  → 已从示例中删除该键，并在 §20.4 补一条 DocMeta 线形说明（`tombstone`
  仅墓碑携带且恒 `true`；`dseq` 仅墓碑携带）。规格作为字节级权威，示例必须与
  线上字节一致。

## 4. 验证

- `cargo test --test orgsync_vectors`（code/core）：**3 passed / 0 failed**
  （hello/need/data 构造器输出 == 向量 + parse 往返）。

## 5. 漂移登记（非本会签范围，备查）

1. **architecture/sync/personal-data-sync.md §4.3 旧表述残留**：仍写
   「可在 meta 内现取现加……`vv[self] + 1` 即可」——Z.4（2026-08-30）后实现
   已是 per-node 共享分配器，该句与实现不符。属架构区文档，提请系统架构师
   回写（不在协议守护权限内改动）。
2. **org-data-sync §8 挂账条销记**：评审建议「协议守护会签后销记」——
   本会签已出，提请系统架构师在 §8 挂账条更新状态。

## 6. 会签结论

**修订后通过**：§20.3 注记原文与实现语义严格一致，落笔有效；顺带完成
§20.4 示例漂移回写一处（§3）；golden vectors 与规格线形逐字段一致。
