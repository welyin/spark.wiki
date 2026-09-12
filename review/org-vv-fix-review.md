# org 域 vv 折叠失明修复 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：`code/` 下未提交改动（生产 5 文件 + 测试/规格 8 文件 + wiki 2 文件）
> 设计依据：[org-vv-fix](../architecture/sync/org-vv-fix.md) ｜ 规范依据：
> `coding-standards`（已迁 code 仓库 docs/dev/）

## 1. 评审范围

- 生产代码：`core/src/sync/orgsync/dlog.rs`（新增 `org_tombstone_local`）、
  `core/src/sync/orgsync.rs`（导出）、`core/src/kernel/inbound_dm/orgq.rs`
  （删除分支切换）、`core/src/sync/meta.rs`（`generate_updated_meta` 签名
  与计数语义）、`core/src/collection/write.rs`（put/delete 并入序号键）。
- 测试与规格：`tests/repro_org_fold.rs`（新）、`tests/orgsync_vectors.rs`
  （新）、`spec/vectors/orgsync.json`（新）、
  `tests/kernel_orgsync_inbound/{main,orgq,sync,tombstone}.rs`、
  `tests/sync_apply_append_only.rs`、`tests/kernel_docs.rs`。
- 文档：`wiki/protocol/org/org-orgsync.md` §20.3 注记、
  `wiki/architecture/sync/org-data-sync.md` §8 挂账条。

## 2. 检查项与结果

### 2.1 正确性

| 检查项 | 结论 |
| --- | --- |
| `org_tombstone_local` 单 batch 原子性 | ✅ 四类写（本体 delete + 墓碑 pmeta + `p2p:vvseq` 序号键 + org dlog 两个键）合入一个 `storage.batch`；真实后端 sled `apply_batch` 原子（`storage/sled.rs:82`），MemoryStorage 无失败路径。batch 失败时无任何落库（有注入失败测试钉住） |
| 序号分配竞态/回退 | ✅ Kernel API 同步、`&mut storage` 单线程访问，读序号→写序号键无并发窗口；与 `delete_personal` 同构。序号键损坏时 `current_vv_seq` 回退扫描 pmeta 种子，不会回退（设计 §5 已述） |
| `generate_updated_meta` 全部调用方处理序号落库 | ✅ 调用方仅 `collection/write.rs:58`（put）与 `:114`（delete），两处均把 `vv_seq_batch_op` push 进与 meta 落库的同一 batch（`write.rs:83/:145` 单次 `storage.batch` 提交）。测试调用方（`sync_apply_append_only.rs`）已显式落序号键并注释说明契约 |
| 结构不变量（org 写入口收敛） | ✅ 全仓扫描 `vv.entry/or_insert(0) += 1`、`tombstone: Some(true)`：org 域本地写入口仅剩 VersionedStorage / `put_personal` / `org_tombstone_local` 三条，均穿同一分配器；其余 tombstone 站点均为远端合入（保留远端 vv，正确）或测试构造 |
| dlog 序号与墓碑同 batch | ✅ `org_dlog_append_ops` 纯计算返回 ops（`dlog.rs:133`），与墓碑同 batch；batch 失败则 dlog seq 不落库、无空洞 |

### 2.2 一致性

- 实现与设计文档 §2.2/§2.3 逐条对齐（原语签名、落点 dlog.rs、tuple 返回暴露
  序号、零迁移零新键族）。✅
- 协议线形零变化，golden vectors 只钉字段与形状。✅
- 注释同步：`meta.rs`、`orgq.rs`、`orgsync.rs` 头注均已更新描述新行为；
  **例外两处见 §3 发现的问题**（已修）。
- `cargo check --all-targets`：本次改动文件零警告（存量警告 2 处：
  `tests/kernel_epoch.rs:883` unused Result、`examples/gen_pwv_vectors.rs`
  deprecated `from_slice`，均非本次引入）。

### 2.3 测试质量

- `repro_org_fold.rs` 四用例均钉修复性质而非凑绿：
  - 复现回归：断言 `p2p:vvseq` 键随墓碑推进（修复前该键不动，断言必红）、
    k2 序号严格大于墓碑序号、对已持墓碑 knownVv 的增量采集必含 k2 ——
    修复前在「序号键」「k2 序号」「增量含 k2」三处必红；
  - 原子性用例用 `FailBatchStorage` 注入 batch 失败，断言四类写全无半态；
  - 种子用例预置 per-key 存量 pmeta（无序号键），断言首读种子 = 存量 max。
- 双端收敛用例（`kernel_orgsync_inbound/sync.rs`）钉的是**中间性质**
  （A 的 data 批次必含 k2）而非仅终态，修复前 Equal 跳过必红；终态再断言
  两端 k2 vv 与折叠分量一致。关系式断言无漏洞。
- `kernel_docs.rs` 改断言「doc meta vv == 持久化序号键值」，比原「计数 == 2」
  更准（直接钉存储契约）。
- golden vectors 三信封各 1 条 + parse 往返，覆盖普通记录与墓碑记录两形态
  （墓碑钉住 value 恒 null、dseq 携带、nodeId 省略）。

### 2.4 副作用（meta.rs 共用面）

- 签名变化 `(DocMeta, i64)` 的全部调用方已核查无遗漏（grep 全仓）。
- legacy pluginDocs 平面裁决（`sync/apply.rs` LWW/append-only）逻辑未动；
  远端合入保留远端 vv，不受本地计数语义影响。
- **发现一个边界风险**（见 §3 建议 1）：种子扫描只覆盖 `pmeta:` 前缀，
  不覆盖 legacy `meta:` 键空间。

## 3. 发现问题与处置

### 必须修（均已由评审直接修复）

1. **`dlog.rs` 文件头注释未同步新职责**（规范 §2.3「代码改了注释必须同步改」）：
   头注仍只写「复制组判定 + dlog 辅助与 GC」，未提新增的墓碑原语。
   → 已补一行职责说明并指向设计文档 §2.2。
2. **`tests/kernel_orgsync_inbound/sync.rs:211` 双空行**（风格瑕疵）。
   → 已收敛为单空行。

### 建议（不阻塞，后续处理）

1. **legacy `meta:` 平面的种子盲区**：`current_vv_seq` 首读种子只扫描
   `pmeta:` 前缀。若某节点仅有 legacy DocumentCollection 数据（per-key
   计数）而无 pmeta 流量，升级后新写序号从 1 起，可能低于该节点历史
   per-key 值 → 对端 LWW 比较判旧、永久拒收该文档的后续写。触发条件苛刻
   （legacy 文档单键写次数 > 该节点 pmeta 种子），且该平面已挂账退役、
   项目处联调前阶段，接受现状合理；建议在设计文档 §5 风险节补记此边界，
   或在 legacy 平面退役评审时复核。
2. **orgq 非删除分支吞错**（存量行为，本次未触及）：`orgq.rs:102`
   `let _ = put_personal(...)` 失败仍 `return true`。删除分支本次已改为
   如实上报失败，建议后续把写分支对齐。
3. **仓库级 rustfmt 漂移**：本机 rustfmt 1.9.0-stable 与全仓既有风格不一致
   （`cargo fmt --check` 报 300+ 处，含大量未改动文件），非本次引入。
   建议团队统一 rustfmt 工具链版本或在 CI 固定，否则 fmt 检查无信号价值。
4. **协议注记待会签**：`org-orgsync.md` §20.3 的 vv 计数语义注记已落笔，
   设计文档要求「需协议守护角色确认后落笔」——本次评审未见确认记录，
   建议协议守护角色会签后在挂账条销记。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo check --all-targets`：通过，本次改动文件零警告。
- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1155 passed / 0 failed**
  （含新增 repro_org_fold 4 用例、orgsync_vectors 3 用例、双端收敛用例）。
- 测试运行环境：Windows，并行链接未触发 os error 1455（已用 BUILD_JOBS=2 预防）。

## 5. 结论

**修复后通过**。两处必须修（注释同步、空行）已由评审直接修复并重跑全量
测试确认全绿；核心正确性（原子 batch、序号分配、调用方序号落库、结构
不变量）核查无硬伤；测试真实钉住修复性质。建议项 4 条不阻塞合并，其中
协议注记会签（建议 4）建议在本轮提交前知会协议守护角色。
