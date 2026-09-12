# org F6 worker 出站停滞修复 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：F6 批次（`code/` 工作区 F7 之后的新增部分）——KeepaliveTick
> 注入合并 + tick 四阶段超时预算 + p2p api 裸 await 超时硬化 + org-pull
> 黑洞故障注入。
> 设计依据：[org-sync-stall-fix](../architecture/sync/org-sync-stall-fix.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-vv-fix-review](org-vv-fix-review.md)、[org-f123-review](org-f123-review.md)、
> [org-f7-review](org-f7-review.md)

## 1. 评审范围

- `kernel/org_sync/mod.rs`：`inject_keepalive_tick`（AtomicBool 在飞标记）+
  `TickStageBudgets`（10/10/20/10s）+ worker 完成心跳日志。
- `kernel/p2p_ops.rs`：事件泵注入点改走 `inject_keepalive_tick`；
  `p2p_set_org_pull_blackhole` 门面。
- `kernel/org_sync/tick.rs`：`maintain_org_tick` 四阶段化 +
  `run_tick_stage` 超时包装，S3 hello 恒执行。
- `kernel/org_sync/orgsync_hello.rs`：hello 出站 INFO 日志。
- `p2p/node/api.rs`：裸 `rx.await` 全部补 5s 超时（broadcast/announce_now/
  publish_plugin_announce/local_node_info/relay_status + 设计外的
  disconnect_peer）；`Command::SetOrgPullBlackhole`；Command 枚举升
  pub(crate)。
- `p2p/node/event_loop.rs` + `org_direct.rs` + `mod.rs` + `tests.rs`：
  org_pull_blackhole 故障注入（扣住 org-pull 应答通道）。
- `examples/e2e_node`：`fault-org-pull-blackhole` 命令；`scripts/e2e`：
  `scenario_org_sync_stall.py`（新）+ node.py 助手。
- 新测试：`kernel/org_sync/stall_tests.rs`（3 用例）。

## 2. 检查项与结果

### 2.1 并发正确性（tick_in_flight）

- 置位/清除时序：注入侧 `swap(true)` 抢占（已在飞则跳过），send 失败回退
  false；worker **开始处理**时清除——处理期间到达的 tick 事件可再注入一
  份，队列至多「1 份在飞 + 1 份积压」。不变量 `flag=true ⟺ 队列中有未
  开始处理的 tick` 在所有路径上成立（send 失败回退闭合唯一破绽）。✅
- 丢 tick 分析：tick 是幂等周期任务，合并丢的是冗余副本而非语义；唯一
  注入点（`p2p_ops.rs` 事件泵）已核实无旁路。清除时机选「开始处理」而非
  「处理完成」是正确选择——长 tick 处理期间恢复注入能力，停滞消除后
  立刻有下一份可排队。✅
- PushOrg/SelfHelloNow 事件语义不合并、不受限（stall_tests 用例 1 钉住）。✅

### 2.2 阶段超时

- 被放弃阶段的半成品：S0 发布幂等（下轮重发）、S1 状态机下轮重估、S2
  reconcile 部分拉取天然幂等；`timeout` drop future 的取消安全成立
  （oneshot 接收端 drop → 事件循环侧 send 失败被忽略）。✅
- S3 恒执行的语义变化：无候选时不再提前 return、hello 阶段照跑——
  hello 目标取 `connected ∩ 复制组端点`，无候选即无目标 no-op，无副作用；
  反而修正了「无候选时 hello 被跳过」的旧行为（与设计 §3.2 一致）。✅
- **注释精度**：两处「总预算 ≤50s」未计入 S1/S2 前一次 `local_node_info`
  读取（API 5s 兜底）——真实上限 ≈55s（e2e 的 MAX_HELLO_GAP=55s 正是
  按此取值）。已由评审修正注释（§3 必须修 1）。

### 2.3 api.rs 超时

- 全量核查：api.rs 已无裸 `rx.await`（grep 验证）；challenge_peer 原有
  10s 超时不变。5s 取值依据（本地事件循环往返正常亚毫秒、对齐 connect
  10s/pull 15s 下限）合理。✅
- 超时后错误路径：统一映射为 `P2pError::Protocol(...)`，调用方均按 opaque
  error 处理。设计外补的 `disconnect_peer` 唯一调用方
  （`device_ops.rs:245`）是 best-effort 日志后继续——超时与 NotStarted
  同等对待，妥善处理。✅

### 2.4 故障注入

- 生产零开销零风险：`org_pull_blackhole` 默认 false，两个 EventLoop 构造
  点（生产 `mod.rs` + `tests.rs`）均补齐初始化；正常路径每 org-share
  请求仅多一次 bool 检查；黑洞只扣 OrgPullList/OrgPullOrg，org-share
  应答面不瘫痪。✅
- `stub_for_test` 为 `#[cfg(test)]`，Command 升 pub(crate) 仅限 crate 内
  （测试扮演假事件循环所需）。✅
- 黑洞 off 切换不冲刷已扣通道——语义自洽（那些请求方已走读超时），
  e2e 专用可接受。

### 2.5 测试质量

- `stall_tests.rs` 三用例真钉行为：合并语义（3 注入 → 队列 1 份 + 事件
  语义不合并 + 清标记后放行）、worker 清标记（真 worker + 轮询等清除，
  无固定 sleep）、S2 挂起预算内放弃且 S3 hello 照发（假事件循环真挂起
  OrgPullRequest，断言总耗时 <3s 且 hello 信封出站）。✅
- e2e 场景断言可观测指标（hello 间隔 ≤55s、queue_depth ≤3、心跳条数、
  黑洞关闭后自愈），阈值带宽余不易抖；`run_all.py` 经 glob 自动收录。✅

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **注释精度**（规范 §2.3）：`org_sync/mod.rs` TickStageBudgets 与
   `tick.rs::maintain_org_tick` 两处「总预算 ≤50s，小于 keepalive 60s」
   未计入 S1/S2 前的 `local_node_info` 读取（5s 超时兜底）——真实上限
   ≈55s 已逼近 60s 间隔，注释按原样读会低估。已改为「≤50s（外加一次
   5s 兜底的 local_node_info 读取），约小于 60s」。

### 建议（不阻塞，后续处理）

1. 超时错误复用 `P2pError::Protocol` 略牵强（本地命令超时非协议错误）；
   可后续加 `P2pError::Timeout` 变体（对调用方透明）。
2. 设计 §3.2 的「总预算 ≤50s」口径同上——建议设计文档回写时把
   local_node_info 的 5s 兜底计入（本轮已在代码注释修正）。
3. 仓库级 rustfmt 漂移依旧（前轮已记）。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1180 passed /
  0 failed**（与开发自报一致；含 stall_tests 3 用例）。
- 故障注入 e2e（`scenario_org_sync_stall.py`）为开发自报 PASS（48.9s，
  S2 budget exceeded WARN 实际触发）——评审未复跑 e2e（需起双节点网络），
  代码面已核对其断言逻辑与阈值口径。
- 本次改动文件无新增编译警告。

## 5. 结论

**修复后通过**（必须修仅注释精度一处，已直接修复）。R1 背压合并与
R1-b 阶段预算的并发语义经逐路径走查无丢 tick/死锁窗口；S3 恒执行安全；
裸 await 硬化全覆盖且调用方错误处理核实；故障注入严格限于测试/e2e 路径。
设计 §5 的「org_orgq 连跑 ≥15 次」复跑收口属测试工程师职责，按验收记录
推进。
