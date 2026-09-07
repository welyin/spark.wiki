# org 域 vv 折叠失明修复设计（per-key → per-node 序号对齐）

> 状态：**已实施**（2026-09 落地；O2 双端/三端联调验收 PASS，见
> [testing/org-o2-acceptance](../../testing/org-o2-acceptance)；联调前置项出处见
> [org-data-sync](org-data-sync) §8 挂账末条）。
>
> 本文是 [sync-storm-fix §Z.4](sync-storm-fix)「遗留（记录不修）」第一条的立项
> 设计：个人域 2026-08-30 已把 pmeta vv 计数从 per-key 改为 per-node 单调序号
> 并验证收敛，org 域（orgsync 平面）的同构缺陷当时挂账，本文给出修复方案。
> 字节级协议面（线形）**零变化**；变化只在计数语义与实现落点。

## 1. 问题精确描述

### 1.1 缺陷点位（文件:行号）

| # | 位置 | 现状 | 影响面 |
| --- | --- | --- | --- |
| D1 | `code/core/src/kernel/inbound_dm/orgq.rs:117`（`apply_orgq_write` 删除分支，:113–123） | 数据账号受理成员删除（orgq `value:null`）时 `*meta.vv.entry(node_id).or_insert(0) += 1`——**per-key 计数**，且**不推进 `p2p:vvseq:{nodeId}` 序号键**；pmeta 写、本体删、org dlog 登分三次非原子提交 | orgsync 平面（活缺陷） |
| D2 | `code/core/src/sync/meta.rs:120`（`generate_updated_meta`，:111–124） | `vv.entry(node_id).or_insert(0) += 1`——per-key 计数。调用方仅 `collection/write.rs:58/:112`（DocumentCollection put/delete） | legacy 平面（潜伏口径不一致，见 §1.3） |

### 1.2 D1 的出错机理（折叠失明 + 序号碰撞）

背景事实（读代码确认）：

- orgsync 折叠摘要 = 集合全部记录 pmeta vv 逐 nodeId 取 max
  （`sync/orgsync/collect.rs:23–56` `collect_org_collection_vv`，**含墓碑
  pmeta**——扫描不排除 tombstone）；
- 增量采集按「记录 vv 是否被对端 knownVv 覆盖」过滤
  （`collect.rs:153–155`：`Remote | Equal → continue`）；
- org 域**普通写路径已是 per-node 序号**：`VersionedStorage::batch`
  的 `bump_local`/`tombstone_local`（`sync/versioned.rs:156–220`）与
  `put_personal`（`sync/personal.rs:157–178`）统一从
  `current_vv_seq`（`personal.rs:36–57`，`p2p:vvseq:{nodeId}` 分配器）取号。
  `orgd:`/`org:coll:`/`org:acl:` 均为受管前缀（`versioned.rs:107–117`）
  ——**注**：`org:acl:` 键域已随 C7（encrypted 轴退役）从实现删除，
  本文 acl/encrypted 相关引用均为历史档案，按退役口径理解），
  orgq 受理的非删除写也走 `put_personal`（`orgq.rs:101–108`）。

D1 是 org 域**唯一**绕过序号分配器的写入口，由此产生两类失败：

1. **序号碰撞 → 新记录失明**：数据账号 D 的分配器当前值 S。D 受理对记录 k
   （此前由 D 以序号 S 写入）的删除 → 墓碑 per-key bump 得 `{D: S+1}`，
   但**序号键不动**（仍是 S）。D 的下一次正常写分配到的序号恰是 S+1 →
   新记录 k2 的 vv 也是 `{D: S+1}`。已收讫该墓碑的对端折叠 vv 含
   `{D: S+1}`（墓碑参与折叠），D 侧 `collect_org_incremental` 判 k2
   `Equal` 跳过 → **k2 对该成员永久不可见**。这就是 Z.4「同集合第二条
   记录对已持首条的成员不可见」在 orgsync 平面的同构形态，触发面 =
   「数据账号受理过删除之后再产生任何写」。
2. **墓碑分量与分配器脱钩**：per-key 值不反映该节点的真实写进度，折叠
   摘要语义（「该节点已写到第 N 次」）在含受理删除的节点上失真；dlog
   驱动的墓碑传播本身不依赖 vv（`collect_org_tombstones_after` 按
   dlogAck 采集），故墓碑尚能到达，但 vv 面已腐蚀。

另有次生问题：D1 路径的三次写（`set_personal_meta` / `storage.delete` /
dlog batch）非原子，中途失败留下「墓碑已写、本体未删」半态。

### 1.3 D2 的范围界定（不是 orgsync 平面缺陷）

`generate_updated_meta` 的调用方只有 `collection/write.rs`
（DocumentCollection），服务 legacy pluginDocs（`doc:plugin:` 键 +
`meta:{domain}:{collection}:{id}` 键空间）与旧 org-share/org-pull 平面：

- 其 meta 落在 `meta:` 键空间，**不进 orgsync 折叠**（折叠只扫
  `pmeta:` 前缀，`collect.rs:31`）；`doc:` 键也不在 pdsync CATEGORIES
  （`sync/pdsync.rs:49–93`）；
- 旧平面的同步裁决走 sync-state versions，不做 vv 折叠，per-key 计数在
  该平面不构成折叠失明；
- org 结构数据（`org:meta`/`ct:org`/`org:inv`）与 `org:coll:`/`org:acl:`
  的本地写均经 VersionedStorage 句柄（`save_record_pdsync`、
  `plugindata::declare*`、`data_access.rs::sign_and_put_acl`），已是
  per-node 序号。

结论：D2 是**口径不一致的潜伏项**（同一节点两套计数语义），不是当前
blocker 的成因；但 Z.4 挂账与 org-data-sync §8 均点名它，应一并收口
（改动小、风险低，见 §3.2）。

### 1.4 与个人域范式的差异（org 域特有约束）

- **多账号共写同一集合**：vv 分量键仍是**设备 peerId**（与 pdsync §2.2
  同口径）——成员写入经数据账号受理后，记账对象是**受理方数据账号**的
  nodeId（`ctx.node_id`），这是既定设计（数据账号成为复制组内的写入
  记账点），本方案不变；
- **acl（`org:acl:`）合入走验签 + whole 合并**
  （`inbound_dm/orgsync.rs:552–647` `apply_acl_record_verified`），vv 仅作
  同步面记账，内容裁决看 `updatedAt`/epoch——vv 计数语义变化**不影响**
  acl 合并规则；
- ~~**encrypted 集合**：value 密文、元数据（含 vv）明文（§20.2.2），vv
  语义修正对加解密面零影响~~（已随 C7 退役，留档）；
- **删除传播双通道**：墓碑既由 dlog（dlogAck 驱动）传播，墓碑 pmeta 又
  参与折叠——个人域同构，修复口径相同（序号统一 + 原子提交）。

## 2. 修复设计

### 2.1 数据结构：vv 从 per-key 计数改为 per-node 单调序号（复用个人域分配器）

**不新增任何存储结构**：org 域直接复用个人域序号分配器
`p2p:vvseq:{nodeId}`（`sync/personal.rs:23–30`）。序号是**节点全局**的
（该设备第 N 次受管写，跨个人域/组织域共享一条单调序列）——折叠与增量
语义只要求「同节点分量单调递增」，空洞无害；全局分配器还天然覆盖
org 多集合/多组织场景，无需按 (orgId, collection) 分桶。

规则（与个人域 Z.4 完全一致）：

- 任何使本机成为某记录写入记账点的操作（本地写、orgq 受理写/删），
  vv 分量 = `current_vv_seq(node) + 1`，且序号键与记录/pmeta/dlog 在
  **同一 batch** 原子落库；
- 远端合入（`apply_personal_remote_no_dlog`）保留远端 vv、不动本机
  分量——已是正确行为，不变。

### 2.2 D1 修复：orgq 删除受理改走序号分配器 + 原子提交

在 `sync/orgsync` 新增 org 域本地墓碑原语（建议放 `dlog.rs` 或新
`tombstone.rs`），语义对齐 `personal.rs:354–377 delete_personal`，差异
仅在 dlog 作用域：

```rust
/// org 域本地墓碑：per-node 序号 bump + tombstone pmeta + org 域 dlog +
/// 本体删除，同一 batch 原子提交。
pub fn org_tombstone_local<S: StorageBackend>(
    storage: &mut S, node_id: &str,
    org_id: &str, name: &str, version: &str,
    record_key: &str, now_ms: i64,
) -> SyncResult<DocMeta>
```

内部 = `get_personal_meta` → `current_vv_seq + 1` → `vv.insert(node_id,
seq)`、`ts`、`node_id`、`tombstone: true` → batch[ delete 本体, put pmeta,
`vv_seq_batch_op`, `org_dlog_append_ops` ]。

`inbound_dm/orgq.rs::apply_orgq_write` 删除分支整体替换为对该原语的调用
（入站 handler 持有裸存储，直接可用；替换后 :113–136 的手工 bump +
三次分散写一并消除）。

### 2.3 D2 修复：`generate_updated_meta` 对齐 per-node 序号

`sync/meta.rs::generate_updated_meta` 改为从 `current_vv_seq` 取号并随
调用方 batch 落序号键。因该函数当前自行读 meta、由调用方拼 batch，最小
改法：

- 函数内部 `vv[node] = current_vv_seq(storage, node) + 1`（替换
  `entry().or_insert(0) += 1`），并返回/暴露序号供调用方把
  `vv_seq_batch_op` 并入同一 batch（`collection/write.rs` 的 put/delete
  两处各加一行 push）。

不动 `meta:` 键空间、不动 DocumentCollection 的任何裁决逻辑
（append-only 幂等合并、LWW 对 per-node 序号天然兼容——语义严格更强）。

### 2.4 存储格式与迁移

- **零迁移、零新键族**：`p2p:vvseq:{nodeId}` 个人域已在用；
  `current_vv_seq` 自带升级种子逻辑（首读缺省 = 扫描全部 `pmeta:` 取该
  节点分量存量最大值，`personal.rs:36–57`）——存量 per-key 计数 ≤ 种子，
  新写恒大于种子，折叠/增量语义平滑衔接。org 域记录与个人域记录同处
  `pmeta:` 键空间，种子逻辑**自动覆盖存量 org 数据**，无需任何迁移代码；
- DocMeta 线形（`{vv, ts, nodeId?, tombstone?}`）不变。

### 2.5 协议信封与规格影响

- **线形零变化**：orgsync-hello/need/data、orgq-req/resp 的字段、形状、
  分批全部不变——变化的只是 vv 数值的生成语义（per-key → per-node）；
- `wiki/protocol/org/org-orgsync.md` §20.3/§20.4 已写「折叠 vv（逐 nodeId
  取 max，同 pdsync §5.1）」，语义上本方案是**向规格对齐**而非改规格；
  建议在 §20.2（或 §20.3 vv 首次出现处）补一句计数语义注记（「vv 分量
  为该节点 per-node 单调序号，同 pdsync」），属注释级澄清，需协议守护
  角色确认后落笔；
- golden vectors：线形不变故无既有向量失效；orgsync 向量组欠账见 §4.2。

## 3. 改动模块清单（文件级）

| 文件 | 改动要点 | 分级 |
| --- | --- | --- |
| `code/core/src/kernel/inbound_dm/orgq.rs` | `apply_orgq_write` 删除分支改调 `org_tombstone_local`；消除 per-key bump 与非原子三写 | **必须** |
| `code/core/src/sync/orgsync/dlog.rs`（或新 `tombstone.rs`） | 新增 `org_tombstone_local` 原语（§2.2） | **必须** |
| `code/core/src/sync/meta.rs` | `generate_updated_meta` 改 per-node 序号（复用 `current_vv_seq`），暴露序号给调用方并 batch | **本次一并**（小改动，消除双口径） |
| `code/core/src/collection/write.rs` | put/delete 两处把 `vv_seq_batch_op` 并入既有 batch | **本次一并**（随 meta.rs） |
| `code/core/src/sync/personal.rs` | 零改动（`current_vv_seq`/`vv_seq_batch_op` 已 pub，直接复用） | — |
| `code/core/src/sync/versioned.rs` | 零改动（已是 per-node） | — |
| `code/core/src/sync/orgsync/collect.rs` / `envelope.rs` / `access*.rs` / `orgq*.rs` | 零改动（折叠/增量/线形均与计数语义正交） | — |
| `code/core/src/kernel/org_sync/`（tick/dial/recovery/orgsync_hello） | 零改动（不产 vv，只消费折叠结果） | — |
| `code/core/src/org/replica.rs:229` TODO | 不在本方案范围（overview 记账切 orgsync 平面是独立挂账，见 org-data-sync §8） | 后续 |
| `wiki/protocol/org/org-orgsync.md` | §20.2/§20.3 补 vv 计数语义注记一句（协议守护确认） | **本次一并** |
| `wiki/architecture/sync/org-data-sync.md` | §8 挂账条更新为指向本文档（本方案落地动作） | 本文档交付时 |

## 4. 测试方案

### 4.1 需更新的现有测试

- `code/core/tests/kernel_orgsync_inbound/orgq.rs`：
  `orgq_online_delete_writes_tombstone_and_org_dlog`（:773）、
  `orgq_offline_delete_replay_writes_tombstone`（:810）断言墓碑 vv 值的
  用例——改为断言「vv = 序号分配器值」并新增断言 `p2p:vvseq` 键已推进；
- `code/core/tests/sync_apply_append_only.rs:240` 与
  `code/core/src/collection/tests.rs` 中对 `generate_updated_meta` 计数
  值的断言——fresh 存储下 per-node 序号初值序列同为 1,2,…，预期
  **无需改动**；若有用例在同一存储上跨 key 连续生成后断言 per-key 值，
  需按新语义修正（实施时以编译/回归结果为准）。

### 4.2 需新增的测试

- **org 折叠失明复现 + 修复回归**（核心验收，对齐个人域
  `tests/repro_grant_fold.rs` 的写法）：
  1. 数据账号 D 受理写入 k1 → 受理删除 k1（墓碑 `{D:S+1}`）→ 再写 k2；
      断言 k2 vv 序号 > 墓碑序号（无碰撞），且对「已收讫墓碑」的对端
      `collect_org_incremental` 必含 k2（修复前必失明）；
  2. 同集合两条普通记录先后写入，对「已持首条」成员的增量可见性
     （orgsync 平面版「第二条记录」用例）；
  3. 原子性：构造 dlog append 失败注入（或改后代码走查 + mock 存储），
     断言不出现「墓碑已写、本体未删」半态；
- **存量种子衔接**：预置 per-key 形态存量 pmeta（无 `p2p:vvseq` 键），
  首次走新路径写后断言序号 > 存量分量 max（复用个人域种子语义，补
  org 键形态的用例）；
- **双端收敛用例**（联调前置验收，org-data-sync §8 要求）：数据账号 ×
  成员两端（或两数据账号）经 hello→need→data 全链路交换，含「受理删除
  后继续写」序列，断言两端折叠 vv 与记录集收敛一致；
- **golden vectors 欠账**：建议**本次一并补 orgsync 组最小集**
  （hello/need/data 三信封线形各 1–2 条，构造器在
  `sync/orgsync/envelope.rs` 已纯函数化，向量化成本低）——联调验收需要
  协议面基线；orgkey/acl 组**后续补**（与 O4 流量审计验收一并）。

### 4.3 回归基线

core lib、kernel_orgsync_inbound（35）、unit_org、org_vectors（10）、
src-tauri 全绿 + cargo check 零 warning（对齐 org-data-sync §8 测试基线）。

## 5. 风险与兼容性

- **存量数据**：零迁移。种子逻辑保证新序号 > 存量任意分量；存量
  per-key 记录照常参与折叠/合并（vv 比较对生成语义不敏感）；
- **新旧节点混跑**：旧端（per-key）产生的「第二条记录失明」在**旧端
  本地**依旧存在，直到其升级——与 Z.4 个人域同口径（新端无回归）。
  新端收旧端记录：per-key 值 ≤ 该节点真实进度，折叠判「已见」属保守
  方向（漏推时由下一轮 hello 的 need 兜底收敛），不会错收；旧端收新端
  记录：新端序号单调更大，旧端按 vv 比较正常采纳。混跑期结论：
  **新端之间缺陷消除，涉及旧端的链路缺陷留在旧端**；
- **序号键损坏/丢失**：`current_vv_seq` 自动回退扫描种子，最坏结果
  重新从存量 max 起号，不会出现序号回退；
- **acl/encrypted 面**：acl 内容裁决不依赖 vv（§1.4），密钥面不涉及；
- **legacy `meta:` 平面种子盲区**（评审补记）：`current_vv_seq` 的种子扫描
  只覆盖 `pmeta:` 键空间；若某节点只有 legacy pluginDocs（`meta:`）流量、
  从未产生过 org pmeta，升级后新序号可能低于该节点历史 per-key 值，导致
  LWW 永久拒收其新写。触发条件苛刻（纯 legacy 流量且无 pmeta 的节点），
  且该平面已挂账退役，本次不处理，登记备查；
- **遗留不改**：旧 pluginDocs 平面（org-share/org-pull）的退役与
  `replica.rs` overview 记账切平面均为独立挂账，本方案不触碰；
- **防线**：实施后同账号同设备的 org 写入口应仅剩「VersionedStorage /
  put_personal / org_tombstone_local」三条，全部穿同一分配器——与个人
  域「任何写入口都过序号分配器」的结构不变量对齐；后续新增 org 写入
  口须在评审中检查该不变量。

## 6. 分级汇总

**本次必须做**（联调前置验收项）：

1. D1 修复：`org_tombstone_local` 原语 + orgq 删除分支切换（§2.2）；
2. 新增测试：折叠失明复现回归 + 双端收敛用例（§4.2 前两类）；
3. org-data-sync §8 挂账条状态更新（随本文档交付）。

**本次一并做**（小改动、低风险，避免双口径遗留）：

4. D2 修复：`generate_updated_meta` 对齐 per-node 序号（§2.3）；
5. 协议规格注记一句（§2.5，需协议守护确认）；
6. golden vectors orgsync 组最小集（§4.2）。

**可后续做**：

7. golden vectors orgkey/acl 组；存量 split-brain/半态数据巡检；
8. `replica.rs:229` overview 记账切 orgsync 平面（独立挂账）；
9. 旧 pluginDocs 平面退役后的 `generate_updated_meta`/DocumentCollection
   收口（届时整条 legacy 链一起评估）。
