# org 后续项阶段二·补漏批 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：阶段二补漏批（`code/` 工作区最新未提交部分）——overview
> K 口径细分 + friend 两点补记账。
> 裁决依据：[org-followups-batch2](../architecture/sync/org-followups-batch2.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-batch2-review](org-batch2-review.md) 等六轮。

## 1. 评审范围

- K 口径：`sync/orgsync/orgq_online.rs`（履职观测键族 `orgq:da-duty:`）、
  `kernel/inbound_dm/orgsync/mod.rs`（hello 入站落观测）、`org/replica.rs`
  （`DutyObservation` + `compute_org_sync_overview` 改签名 + `k_applicable`
  + `is_replica_sufficient` 新口径）、`plugindata/decl_converge.rs`
  （`org_has_data_account_collections`）、`kernel/org_overview.rs` 门面、
  `kernel/org_sync/replica.rs::plan_replica_push_targets`、
  `kernel/org_sync/push.rs` 调用点、`app/src-tauri` DTO 加 `kApplicable`。
- friend 补记账：`kernel/inbound_dm.rs::merge_friend_record` 与
  `inbound_dm/friend.rs:189` 改显式 `put_personal`。
- 测试：`unit_org/replica.rs`（K 口径 6 例）、`kernel_message.rs`
  （friend 2 例）、`orgq_online.rs`（观测键读写）。

## 2. 检查项与结果

### 2.1 K 口径

- **30 天窗口边界**：`is_pc_fresh` 为 `now - observed <= 30d` 闭边界，
  测试钉住「恰好 30 天计入 / +1ms 不计」。✅
- **去重**：`HashSet<(rootId, peerId)>` 设备粒度去重，重复观测算一对
  （测试钉住）。✅
- **本机自证**（自承偏差 2）：本机是数据账号且为 PC → 恒计 1 对。核实
  不会掩盖「唯一 PC 刚上线」场景——该场景本就只有 1 对，判定仍不达标
  （1<3 或空心账号），提醒照常；自证不与观测重复计（hello 来自他端，
  本机不会自观测）。✅
- **K 适用性组织级判定**（自承偏差 1）：组织含任一 data-accounts 声明
  即适用——`org_has_data_account_collections` 扫 `org:coll:{orgId}:`
  前缀按 `accounts` 轴判定，声明墓碑/损坏记录被 `filter_map` 跳过……
  **注意点**：墓碑化声明的记录本体已删除（scan 不到），不参与判定，正确；
  但「曾声明后整集合废弃」的边界依赖声明记录存续，与设计口径一致。✅
- **plan_replica_push_targets 行为变化**（自承偏差 3）：纯 all-members
  组织恒达标不补推——成立（全员全量经 orgsync 反熵自愈，补推无意义）；
  K 适用组织在无任何履职观测时判定不达标 → **多推**（bootstrap 期补推
  更积极），回归面偏向安全方向（多推不错推）。✅
- DTO camelCase（`kApplicable`）与既有规范一致。✅

### 2.2 履职观测键

- 键形 `orgq:da-duty:{orgId}:{rootId}:{peerId}`：`orgq:` 前缀非受管
  （不进 pdsync/orgsync 流量）✅；右向解析（rootId/peerId 无冒号）✅；
  peerId 取连接层 `ctx.remote_peer_id` 而非自报值 ✅；deviceClass 为发送
  方自报——K 是本地记账/提醒面非安全面，可接受（注释已明）。
- **无老化**：观测键只写不清。量级 = 数据账号数 × 设备数，组织成员更替
  有界；陈旧条目由读取侧 30 天窗口过滤。可接受（本地小键族），若未来
  有成员移除清理需求可挂 `org_dlog_remove_member_marks` 同族点位——记
  观察项，不阻塞。

### 2.3 friend 补记账

- **时机/半态**：两点均为「改记录 → put_personal → 后续步骤（优先集合
  回填/auto-accept 装配）」——put 失败经 `?` 整体报错且此前无其它写，
  无半态；后续步骤失败仅日志（既有口径）。✅
- **无回声论证核实**：`put_personal` 直调 raw 不 touch
  `last_local_write_ms`（只对 VersionedStorage 句柄写产生）——代码核实
  成立；双方写不同键（`ct:friend:{对方}`）。测试真钉住不动点：
  对端 `apply_personal_remote` 合入 → 双方折叠逐字节相等 + 收敛后增量
  为空 + 重推判 Equal 幂等。✅
- 重确认刷新（friend.rs:189）保持「仅 avatar 存在才写」的既有语义，
  pmeta 分量推进有断言（vv_after > vv_before）。✅

### 2.4 规范与注释

- 新代码注释密度与「为什么」口径与周边一致；`compute_org_sync_overview`
  签名变更的全部调用方（org_overview 门面 / plan_replica_push_targets /
  测试夹具）已适配；旧 `replica_sufficient` 独立助手保留给网络状态判定
  并注释标明口径归属。✅

## 3. 发现问题与处置

### 必须修

无。

### 建议（不阻塞）

1. 履职观测键无老化清理（接受，见 §2.2）——若成员移除/设备退役场景
   累积可观，后续可挂成员移除清理点位。
2. 存量 flaky 用例（batch1 记录建议 4）本批未触碰，继续观察。
3. rustfmt 全仓专项依旧挂账。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1204 passed /
  0 failed**（与开发自报一致：1195 + K 口径 6 + friend 2 + 观测键 1）。
- 无新增编译警告。

## 5. 结论

**通过**（零必须修）。K 口径三例（(1,1,1)/(3)/(2,0)）+ 窗口边界 +
mobile 排除 + 去重 + 自证均有测试钉住；friend 补记账的无回声论证经
代码与不动点测试双重核实；自承三项偏差均核实为合理且在安全方向。
