# 阶段四A·§10 两项裁决落地 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：§10.1 stub pmeta.ts=0 + §10.2 对账触发收紧（`code/` 未提交
> 增量；P2 主体以 [org-p2-channel-review](org-p2-channel-review.md) 为准）。
> 裁决依据：[org-member-split-and-legacy-retirement](../architecture/sync/org-member-split-and-legacy-retirement.md) §10 ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/）

## 1. 评审范围

- `kernel/org_join_ops.rs`：stub 落库后 raw 补写 pmeta（ts=0、vv 不动，
  whole + 两个成员条目）。
- `org/service/invite_records.rs`：`reconcile_outbound_invites_with_members`
  加 `incoming_vv` 参数三条件判定；`inbound_dm/orgsync/data.rs` 两挂点
  统一传 `&record_item.meta.vv`。
- `sync/personal.rs`（ts=0 裁决用例）、`kernel/mod.rs:205` 注释清理、
  两个测试文件新增 3 用例。

## 2. 检查项与结果

### 2.1 §10.1 stub pmeta.ts=0

- 裁决字面（whole 压 ts）+ 开发超字面部分（两个成员条目同压）的理由
  **成立**：`merge_member_record` 的条目秩 = (pmeta.ts, 字节)——条目不压
  则 stub 条目的字段组可凭 ts=当下赢真实条目，与 whole 同病同源。✅
- 安全性核实：折叠只看 vv（ts=0 不影响）；`apply_personal_remote` 无 ts
  窗拦截；vv 保留 → 传播/后续合并正常。personal.rs 新增裁决用例
  （ts=0 必输 + ts>0 对照胜）钉住。✅
- **发现并已修（必须修 1）**：版本化落库与 raw 补写 ts=0 之间非原子——
  原实现不持 io_lock，入站合入线程可穿插：真实 whole 合并落地后被 ts=0
  补写回盖成 stub pmeta（vv 回退 + 内容/vv 脱节，F8 类病灶）。
  → 修复：步骤 1 整段持 io_lock（与入站合入互斥；锁域严格只包步骤 1，
  步骤 2 的 block_on hello 与步骤 3 的 10s 轮询不持锁——锁序
  Mutex<Kernel> → io_lock 不变）。`cargo check` + 相关套件绿。

### 2.2 §10.2 对账触发收紧

- 三条件判定实现与裁决逐字对齐（applied + 在成员表 + incoming_vv ∩
  invitee 已知端点）；两挂点统一传**本次合入记录**的 vv（非合并落库
  结果——裁决要点，合并结果会混入本地分量）。✅
- **误伤核查（本人多设备漏标场景）**：X 在设备 A 写条目、本地只知端点
  B——不漏标：合入在判定**之前**完成（fresh 重读），条目内容自带写入
  设备的 nodeInfo（`upsert_own_member_entry` 恒写本机端点）→ 判定时的
  端点集已含 peerId-A → 条件 3 命中。裁决文档的「保守边界」实际比
  字面更窄；残余漏标（端点内容缺失的异常条目）由第一层补投 + 端点
  刷新后收敛兜底，非永失。✅
- legacy 路径成立性核实：legacy join 的快照合入经 `update_record_atomic`
  版本化句柄 bump 本机分量 → 回流 whole 携带 invitee 分量 ✓（与裁决
  脚注一致）。
- 测试精度：负面对照（预录/中继两挂点不误标 + declined 回执正常落账）
  + 正向（whole 携本人分量）+ 两段式钉法——误标与误不标两个方向都
  有断言。✅

### 2.3 规范

- kernel/mod.rs:205 注释清理到位；org-join.md §6 注记随协议守护会签
  流程（既有先例）。✅

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **stub 落库与 ts 压 0 之间的非原子窗口**（入站合入可穿插造成 pmeta
   回盖/vv 回退）——步骤 1 整段持 io_lock（见 §2.1）。

### 建议

无新增。（§10.2 的保守边界经核实比裁决文档字面更窄，可由架构师顺手
回写一句，非必须。）

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1232 passed /
  0 failed**（与开发自报一致；评审修复未增减用例数）。
- 修复后 kernel_invite / kernel_org / kernel_orgsync_inbound 单跑绿。

## 5. 结论

**修复后通过**。两项裁决实现与设计逐字对齐；条目压 ts 的超字面扩展
理由核实成立；唯一硬伤（非原子窗口）已由评审持锁修复。P3 门禁条件
不变。
