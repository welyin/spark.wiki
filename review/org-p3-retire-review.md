# 阶段四A·P3 legacy 出站停发 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：P3（`code/` 工作区未提交部分）——org_sync 五模块删除、
> PushOrg 语义改即时 hello、能力探测拆除、wipe 账号级传播、dm 限流豁免
> 修正、测试换骨。
> 设计依据：[org-member-split-and-legacy-retirement](../architecture/sync/org-member-split-and-legacy-retirement.md) §P3+§11 ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-p2-rulings-review](org-p2-rulings-review.md) 等。

## 1. 评审范围

- 删除：`org_sync/{pull,push,replica,dial,recovery}.rs`（-2516 行主体）、
  tick.rs S2 段、能力探测回退全链（`orgsync_capable_member_peers`）。
- 改写：`org_sync/mod.rs`（PushOrg → 即时 hello）、`orgsync_hello.rs`
  （`orgsync_round_with_peer` + `orgsync_hello_now`）、`org_ops.rs`
  （sync_org_to_member 删除、sync-now 改 orgsync 触发）、
  `member_entries.rs`（wipe 账号级传播）、`p2p/direct/dm.rs`（限流豁免）。
- 保留面：host 的 org-pull 响应 / org-share 合入 / ack 接收 / legacy join
  回退开关（P4 待删）。
- 测试：deliver/kernel_network 换骨为邀请流 join、kernel_invite、
  stall_tests 删减、member_split/split 适配。

## 2. 检查项与结果

### 2.1 删除完整性

- 残留普查：被删模块的符号（`reconcile_from_peer` / `sync_org_to_member` /
  `orgsync_capable_member_peers` / `plan_replica_push_targets` /
  `connected_gateway_candidates` / `self_node_info_claim` /
  `push_org_to_known_members` 等 11 个）grep 全仓——编译器收尸干净，
  仅一处注释残留（mod.rs:160 提到已删函数，评审已修）。✅
- 注意鉴别：`recovery_ops.rs`/`RecoveryState` 是**账号恢复**功能（pw 域），
  与被删的 org_sync/recovery.rs（失联恢复）同名不同物，保留正确。✅
- 保留面与设计 §11 冻结清单吻合：legacy 入站 handler 仍在且有存量测试
  护航（unit_org/pull + service/incoming 绿）；join 回退单一开关
  `JOIN_VIA_ORGSYNC` 在位；§11「休眠面集中开关」落实为既有开关——
  入站 handler 须保持活跃以服务回退路径，与裁决一致。✅

### 2.2 限流豁免（dm.rs）

- 豁免 org-invite-reply / org-member-removed / orgq-resp（friend-accept
  同族先例）：三者处理均廉价幂等（终态不重置 / admin 校验后幂等擦除 /
  无在途即弃），洪泛成本有界；org-invite 与 **orgq-req 不豁免**（O3 口径
  未动，洪泛面由 req 侧守住）——测试清单两族断言均更新。✅
- 原 bug（join 编排 reply+hello 连发共享 1s 桶被误限流）的修正理由在
  注释写明。✅

### 2.3 PushOrg 语义变化

- 「写入 → 即时 hello（only_org 过滤，connected ∩ 复制组）」：未连接成员
  靠其上线后 tick/对方 hello 收敛——时延从「推送（可能失败）」变为
  「反熵兜底 ≤1 tick」，语义更弱但更稳（快照推送本就可能失败，对齐
  设计 §P3）；风暴面 = 每写一次一封 hello，与 P2 的踢法同源同量。✅

### 2.4 wipe_org_local 账号级传播

- org:meta 改经 `delete_personal`：本机分量 bump + 个人域 dlog → 自设备
  pdsync 收墓碑同步擦除（个人域墓碑传播口径正确；org 域 dlog 不写——
  被移除者信封过不了对端前置，正确）。✅
- 自设备收墓碑后：whole 值删 → 装配视图整体消失（条目残留不可见，
  无害）——注释已写明该口径。✅
- 调用方（handle_org_member_removed）补传 node_id/now_ms ✅。

### 2.5 测试换骨

- deliver.rs / kernel_network.rs 的 join 前提从「预录+回拉」换为**邀请流
  join**（P2 真链路：stub 自举 + orgsync 收敛）——覆盖更强（直接压测
  新通道）；sync-now 新语义断言（attempted=1、pull 字段恒 0）钉住降级
  形状。✅
- **建议 1**：stall_tests 删除的 S2 两例带走「阶段挂起时 S3 恒执行」的
  护栏——S3 恒执行是 F6 的硬修复，建议测试工程师改写为 S0/S1 挂起
  形态（如 DHT 命令挂起）重建护栏；同理 e2e `scenario_org_sync_stall.py`
  的故障注入目标（org-pull）已不存在，需评估改写或退役。

### 2.6 sync-now 返回形状降级

- 形状保持（`{attempted, synced, pullChecked, pullSynced, removed,
  skipped}`），pull 字段恒 0；前端消费面核实：NetworkStatusBar /
  OrgSettingsPanel / PurgeDataPanel 只读 overview（syncedPeers 等），无
  组件读 sync-now 的 pull 统计做行为判定——零前端影响。✅

### 2.7 规范与注释

- 删除后头注同步（mod.rs/tick.rs/host/mod.rs 的 P3 段落）大体到位；
  评审补两处残留（§3-2/3）。`actor_root_id` 保留签名兼容并注明 P4
  清理——与设计清单一致。✅

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. `org_sync/mod.rs:160` 注释引用已删函数 `push_org_to_known_members`；
2. 同文件头注「失联恢复在 recovery、懒拨号候选排序在 dial」指向已删
   模块——两处均已改写为 P3 现状口径。

### 建议（不阻塞）

1. S3 恒执行护栏测试随 S2 删除流失 + e2e `scenario_org_sync_stall.py`
   注入目标（org-pull 出站）已不存在——移交测试工程师改写/退役评估。
2. `orgsync_round_with_peer` 返回 `synced: 1`（hello 发出即记）语义
   膨胀——注释已如实写明，前端无消费，可接受；P4 清理时复核。
3. 协议落笔（org-pull.md、org-sync.md §7 注记）待协议守护会签。
4. 存量 flaky 用例与 rustfmt 专项：依旧挂账。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1216 passed /
  0 failed**（与开发自报一致；净 -16 用例随删码消失 + 换骨）。
- 评审的注释修复为注释级，不影响测试结果。

## 5. 结论

**修复后通过**（两处必须修均为注释残留，已直接修复）。删除完整性经
编译器 + 符号级 grep 双重普查；保留面与 §11 冻结清单吻合；限流豁免
安全面成立；测试换骨不降标（邀请流 join 覆盖更强）。P4 门禁与触发
条件按 §11 执行。
