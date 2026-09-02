# org:meta 读-改-写脱节修复设计（F8：vv/内容脱节覆盖丢成员）

> 状态：**已收口**（2026-09 落地，1184 测试全绿；评审
> [org-f8-review](../../review/org-f8-review.md) 通过；联调收口 2026-09-03：
> org_orgq 连跑 15 轮全绿 + 8 场景全量 8/8，收侧「members 减少」WARN 观测
> 归零，见 [testing/org-o2-acceptance](../../testing/org-o2-acceptance) §3 F8）。
> 实施后回写：§2.3/§4 自愈链描述已按现实通道修正（orgsync 回推被信封
> 前置挡死，见 §2.3 推论）；§3 清单 create.rs/delete 偏差经裁决接受
> （见 §3 注记）。
>
> 来源：[testing/org-o2-acceptance](../../testing/org-o2-acceptance) §3 F8
> （证据 `temp/o2-acceptance/f8-member-drop/`，含仪器化复现脚本
> `diag_f6b_join.py` 与无 B 对照组 4/4）。本文核实机制、裁决测试工程师
> 建议的 ①（写侧原子化）②（收侧防卫）两方向。

## 1. 根因精确描述

### 1.1 脱节机制（已核实）

`org:meta:{orgId}` 的每条本地写路径都是**两个时点分离**的读-改-写：

1. **内容读时点**：service 层 RMW 在操作开始时读记录内容
   （`require_organization`/`get_record` → 改 → `save_record_pdsync`）；
   或编排路径先经网络 await 拿到远端快照，再合入
   （`accept_invite` 的 connect/pull `block_on` 段，kernel/org_ops.rs:388–426；
   worker 侧 `pull_org_apply` 的 `org_pull_request`，org_sync/pull.rs:239–244）；
2. **pmeta 读时点**：版本化中间件在 **batch 提交时**才读当时最新的 pmeta
   做 bump（`sync/versioned.rs:166–178` `bump_local` 内
   `get_personal_meta(&self.inner, key)`）。

两时点之间若**入站合入**（`handle_orgsync_data` → F1 分流，
`kernel/inbound_dm/orgsync.rs:474–489`）落地了对端新版本（含新成员 C），
则写出 = **旧内容（无 C）+ 新 pmeta（vv 覆盖 A 的 add-C 分量）**——vv/内容
脱节记录。对端（A）收到后判 Remote 领先，走 F1 分流的快路径**整值覆盖**
（`apply_org_meta_record_merged` 的 `fallback_lww`，orgsync.rs:608–615），
不进 Concurrent 合并——C 从 A 的成员表消失。F1 合并面本身工作正常
（A 的 sled 留有合并后 pmeta `{A:14, B:9}`），脱节产生在写入侧。

### 1.2 原子性缺口的两个层面（文件:行号）

- **io_lock 不覆盖跨 await 段**：facade 的编排段明确不持锁
  （`org_respond_invite` 只在末段持锁，org_ops.rs:674–686；`accept_invite`
  网络段无锁）——入站落库（持 io_lock，kernel/host/mod.rs:130–132）可与
  其交错；
- **worker 侧写 org:meta 完全不持 io_lock**：`pull_org_apply` →
  `apply_incoming_snapshot`（org_sync/pull.rs:267–271，
  `self.storage.clone()` 直写）、`handle_pull_list_request` 的 claim 回填
  （`apply_node_info_claim`，org/service/snapshot_apply.rs:29–122，
  org/pull.rs:178 调用）——同步代码内部多次存储读写之间也可被入站线程
  穿插（无共享锁）。

即：即便把单个 service 函数写成「同步一口气」，只要写路径与入站路径不共享
同一把锁、且提交前不校验「我读到的基线是否已被外部推进」，脱节窗口就在。
F8 的具体触发操作（测试工程师仪器化结论为 B 侧 claim/回填写类 RMW）由实施
时新增的阶段日志复核确认——修复方案不依赖单一调用点，统一收口全部
org:meta 写路径。

## 2. 裁决：①治本必须 + ②降级为观测/自愈（硬拒绝不可行）

### 2.1 为什么②不能做「缺成员即拒绝/降级」的硬判定

收侧判别「远端内容缺的成员是被踢还是脱节」需要该成员的移除证据，而
**组织事务是纯本地审计日志、不跨节点传播**（`org/tx.rs:3–4`：快照构建
transactions 实参为 `[]`，接收侧不写 `org:tx:`）——收侧没有任何信息区分
两者。硬降级为合并会让 members 并集**复活被合法踢出的成员**（removeMember
在 orgsync 面永不生效），属功能性破坏。**否决硬判定**。

### 2.2 ①写侧治本（本次必须）：「原子段原语 + 提交前重读 + 三路合并」

形态裁决：**不做 io_lock 长持**（网络编排段持锁会堵死入站落库，死锁级
风险），做「同步段持锁 + 提交前校验」两层：

1. **统一原子段原语**（org service 新增，如
   `OrganizationService::update_record_atomic`）：全部 org:meta 变更收敛到
   单一入口，内部**同步完成**：读记录 + 读 pmeta（记 base_vv）→ mutate →
   **提交前重读 pmeta**——若 ≠ base_vv（外部已合入新版本）→ 重读当前
   记录，用 F1 的 `merge_org_meta_record`（`org/meta_merge.rs`）把
   「我的产出」（base + 我的变更）与「当前记录」（base + 外部变更）做
   三路合并 → 经版本化句柄写（bump 基于**最新** pmeta，产出 vv 支配双方
   → 对端判 Remote 时内容与 vv 一致，脱节结构性消除）。该段为毫秒级
   sled 操作，持 io_lock 与入站互斥；
2. **跨 await 编排路径拆段**：网络取数（accept_invite 的 pull、worker 的
   org_pull_request）在原子段外完成，取回的快照作为 mutate 输入进原子段
   内 `merge_organization_sync_snapshot` + 落库——读取基线永远取**提交
   时刻**的记录，不再有「编排开始时读、结束时写」；
3. **worker 侧纳入 io_lock**：`pull_org_apply` / claim 回填等 worker 写
   路径经同一原语（原语持锁点由 kernel 装配注入，与 facade/入站同一把
   `io_lock`）。

### 2.3 ②收侧（本次一并，观测 + 自愈确认）

- **观测 WARN**：`apply_org_meta_record_merged` 的 Remote 整值覆盖若导致
  members 减少，打 WARN（from + 缺失成员 rootId 前缀）——合法踢出同触发
  但低频且可辨识（管理员显式操作），作为脱节回归的线上监控信号；
- **自愈链钉测试**：①落地后脱节不再产生；存量/异常脱节的自愈通道
  （**实施后按现实修正**）——原设计写「脱节记录到第三端（C）判
  Concurrent → C 合并复活 C → C 回推 → A 判 Remote 整值覆盖康复」，实测
  末段被信封鉴权挡死：`handle_orgsync_data`/`hello`/`need` 的公共前置
  「from ∈ 成员表」（`kernel/inbound_dm/orgsync.rs:52–57/:249–253/
  :357–361`）按**接收方本地**成员表判定——A 的成员表被脱节记录抹掉 C
  之后，C 的 orgsync 信封一律被拒，回推通道不存在。现实自愈通道：
  **A 经 org-pull 反熵从仍持有完好成员表的成员拉回**
  （`pull_org_apply` → `apply_incoming_snapshot` 成员级并集合并，
  org_sync/pull.rs:267–271——pull 响应合入是对本机请求的应答处理，
  无 from∈成员表 前置），或管理员重录兜底。此链路补集成测试钉住
  （见 §4）；
  > **推论（设计约束，回写）**：脱节丢成员后，**orgsync 推送面对被丢
  > 成员关闭**（信封前置按本地成员表判定）——任何依赖「被丢成员主动
  > 回推自愈」的设计都不可行；自愈只能走请求-响应通道（pull 响应/快照
  > 合入无该前置）或管理员操作。同一约束适用于一切「成员表整体损坏」
  > 类事故恢复设计；
- **真解挂后续**：成员级 provenance（条目携带引入它的 vv 分量）或
  per-member 记录分拆，与 [org-meta-lww-fix §6](org-meta-lww-fix) 第 4 条
  合并立项——届时收侧才能精确区分踢出/脱节，WARN 可升级为拦截。

### 2.4 协议与兼容性

零协议/线形变化、零存储格式变化：合并复用 F1 已有函数（实现层语义）；
新旧混跑下旧端仍可能产脱节记录，但新端自愈链（§2.3）与旧端兼容。
`wiki/protocol` 无需修订。

## 3. 改动文件清单（预估）

| 文件 | 改动 | 分级 |
| --- | --- | --- |
| `code/core/src/org/service/mod.rs`（或新 `org/service/atomic.rs`） | 新增 `update_record_atomic` 原子段原语（重读校验 + 三路合并 + 版本化写） | **必须** |
| `code/core/src/org/service/members.rs` / `members_access.rs` / `settings.rs` | 各 org:meta 变更入口（`save_record_pdsync` 调用点）改走原语 | **必须** |
| `code/core/src/org/service/create.rs` | ~~改走原语~~ **裁决：接受不收敛的偏差**（实施后回写）——create 写全新记录（无基线可读，无脱节面）；delete 删内容本身（脱节语义不适用）。两入口维持原路径，清单按现实修正 | 偏差接受 |
| `code/core/src/org/service/snapshot_apply.rs` | `apply_incoming_snapshot` / `apply_node_info_claim` 收敛到原语 | **必须** |
| `code/core/src/kernel/org_ops.rs` | `accept_invite` 编排拆段（网络段与提交段分离，提交走原语） | **必须** |
| `code/core/src/kernel/org_sync/pull.rs` + `kernel/p2p_ops.rs` | worker 写路径走原语；io_lock 注入 OrgSyncContext（装配处） | **必须** |
| `code/core/src/kernel/inbound_dm/orgsync.rs` | Remote 覆盖致 members 减少的 WARN 观测（§2.3） | **本次一并** |
| `code/core/tests/`（kernel_orgsync_inbound / unit_org）+ e2e | §4 测试 | **必须** |
| `wiki/protocol/` | 零修订 | — |

## 4. 测试方案（竞态的确定性复现）

间歇竞态不靠复跑赌命中率，用**确定性调度/故障注入**：

- **原语级确定性复现**：`update_record_atomic` 留测试钩子（mutate 与提交
  之间注入回调模拟一次入站合入推进 pmeta）——断言提交产出 = 三路合并
  结果（含外部新增成员）、vv 支配双输入、本机分量按最新 pmeta bump；
  无注入时行为与现状逐字节一致；
- **F8 场景单测**（三存储模拟，自愈链按 §2.3 修正后的现实通道）：B 产
  脱节记录（用钩子构造）→ A 整值覆盖丢 C → **C 的 orgsync 回推被
  from∈成员表前置拒绝（钉住该推论）** → A 经 org-pull 反熵从完好成员
  拉回（快照成员级并集合并，C 复活）——钉住自愈链全环；管理员重录
  兜底路径一条用例；
- **收侧 WARN 用例**：Remote 覆盖丢成员触发 WARN；踢出场景不拦截（仅
  WARN）不破坏 members 终态；
- **回归**：core lib / kernel_orgsync_inbound / unit_org / org_vectors 全绿；
- **e2e 收口**：保留 `diag_f6b_join.py` 为回归脚本；F8 修复后 org_orgq
  连跑 ≥15 次全绿（承接 F6 未达成的收口条件），顺带完成 F6 收口。

## 5. 风险

- 三路合并复用 `merge_org_meta_record`——其确定性/幂等性已被 F1 测试
  钉住，但「写侧产出 vs 当前记录」的输入语义与「双远端合入」略有差异
  （一侧含未提交的本地变更），实施时补方向无关性用例；
- 原语持 io_lock 的临界区仅限同步 sled 操作——严禁在原子段内引入任何
  await/网络调用（评审检查点；跨 await 路径一律按 §2.2-2 拆段）；
- `merge_org_meta_record` 对 members 取并集：三路合并下「我的产出」若
  是合法踢出（我删了 X）而当前记录仍含 X → 并集复活 X。**裁决**：本次
  接受该残余（踢出与并发合入的交错窗口极窄，且 removeMember 的传播
  主通道是 org-pull `removed` 状态，org.md §9.4）——真解随 provenance/
  分拆后续项收口，届时本备注删除；
- 存量已脱节记录（升级前已覆盖丢成员的部署）：不自主动作，靠 §2.3
  自愈链在下一轮同步收敛；全线未发版，影响面仅限联调环境。

## 6. 分级

**本次必须做**：原子段原语 + 全部 org:meta 写路径收敛（§2.2）+
确定性复现/自愈链测试 + org_orgq ≥15 连绿收口（§4）。

**本次一并做**：收侧 WARN 观测（§2.3）。

**可后续做**：成员级 provenance / per-member 分拆（与 F1 §6.4 合并立项，
届时收侧 WARN 升级拦截、踢出-合并残余收口）；worker 侧 io_lock 注入的
覆盖面普查（确认无其他裸写路径）。
