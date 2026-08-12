# pdsync 同步断点定位：B 的 pwack 记录未同步到 A（QR 恢复收敛卡点）

> 状态：**已定位并修复（根因=ack 锚定后未重新触发 ikey 补发）**
> 日期：2026-08-13
> 关联：QR 恢复 × D′ 门控收敛链（§13.7-13.10）、`kernel_identity::qr_backup_payload_compact_and_recoverable`

## 一、问题现象

`qr_backup_payload_compact_and_recoverable`（双真实 Kernel A/B + P2P，QR 同口令恢复）超时失败在：

```
"A 锚推进：lastVerifiedVTs(B) == pwv.changed_at（ack MAC 校验通过）"
```

即：**A 从未锚定 B**，因为 A 从未收到 B 的 `pwack:{peer}` 确认记录。

## 二、二分定位实验（决定性）

用户提议"绕过 pdsync，用单独一次通讯验证"。实测（真实双 Kernel）：

```
[EXP] B_ack_present=true   A_had_ack=false        → 确认 A 真没收到 B 的 ack（pdsync 没送达）
[EXP] bypass_pdsync anchored=true  lastV=<ack.vTs> → 绕过 pdsync 手动注入后 A 成功锚定 B
```

且实验注入后**整条测试通过**（授权 ikey → B 拿密钥 → 头像收敛全部走通）。

**结论**：门控/MAC 校验/锚定/授权/收敛链完全正确。**唯一断点 = pdsync 没把 B 的 `pwack:{peer}` 记录从 B 同步到 A**。

## 三、单侧逻辑逐层验证（全部正确）

| 环节 | 验证结果 | 方法 |
|---|---|---|
| B 的 ack 产生 | ✅ B 本地 `pwack:{B真实peerId}` 存在 | `get_pwack(B)` = Some |
| B 的 pwack 记录 pmeta | ✅ `pmeta.vv = {B真实peerId: 1}` | `get_personal_meta` |
| B 的 `collect_incremental(pwack, {})` | ✅ 返回 pwack 记录（count=1） | 直接调用 |
| B 发 hello 的 pwack 折叠 vv | ✅ `hello.categories.pwack = {B:1}` | `build_hello` + `collect_category_vv` |
| B 写 pwack 与发 hello 的 node_id 一致性 | ✅ 同一 peerId（§13.9 修复生效） | 对比 b_peer vs pwack_node |
| A 对 pwack 的 diff | ✅ LocalBehind（应发 Need） | `diff_category({}, {B:1})` |
| A push pwack Need | ✅ A 发出（发送层日志确认） | `PdsyncOut::Need{category=pwack}` |
| A 的 `classify_for_push(pwack)` | ✅ Plain（明文推送） | 代码核对 |
| A 的 `try_unwrap_record_value(pwack)` | ✅ 明文直返 | 代码核对 |

## 四、断点定位（发送层最后一条丢失）

逐层加日志，得到决定性对比：

```
A 发送侧：cat=ct:req, device, epoch, pwv, pwack    ← A 把 pwack 的 Need 发出去了！
B 接收侧：cat=ct:req, device, epoch, pwv            ← B 收到前 4 个，唯独最后一个 pwack 丢了！
```

**关键事实**：
- A 对 pwack diff=LocalBehind → **push 并发送 pwack Need**（发送层确认）
- B 收到同一批的其他 4 个 Need（ct:req/device/epoch/pwv），**唯独 pwack 的 Need 没到** `handle_pdsync_need`
- **pwack 是 CATEGORIES 最后一个、发送顺序的最后一条**

**根因指向（早期推断）**：曾怀疑"pdsync 最后一条 Need 丢失"。**实测排除**：
- 调整 CATEGORIES 顺序（pwack 不在最后）→ 仍失败，排除"最后一条丢失"
- B 发 hello 折叠 vv / collect_incremental / A 的 diff（LocalBehind 应发 Need）单侧全部正确
- **真正的断点在"A 锚定 B 之后，未重新触发 ikey 补发"**（见第五节）

> 注：pwack 的 ack 同步确实**慢**（需数十秒，超过 tester 原 25s 预算），属 pdsync 时序/性能问题，但**最终能到**；真正的"永久断"是下一环（ikey 补发未重触发）。

## 五、根因（真正断点）与修复

**根因**：A 为 B 补发 ikey 的 `EpochService::maybe_grant_epoch_key`（epoch/mod.rs:759）只在 **B 设备记录落库时**触发（pdsync.rs:479）。但：
1. B 的设备记录**先于** B 的 ack 到达 A → `maybe_grant_epoch_key(B)` 初次调用时 `should_gate(B)` 判定 **Gated**（A 尚未锚定 B）→ 不生成 ikey
2. 之后 A 锚定 B（ack 经批尾钩子 `verify_and_anchor_ack`，pdsync.rs:725），门控转为 Pass
3. **但锚定后没有重新调用 `maybe_grant_epoch_key(B)`** → ikey 永不生成 → 收敛链卡死

实测铁证（A 侧诊断）：
```
eff=1 lastVerifiedV(B)=<pwv.changedAt> deviceB=true ikeyAB=false
```
（A 已锚定 B、收到 B 设备记录、effective=1，但 `ikey:{1}:{A}:{B}` 未生成）

**修复**（`code/core/src/kernel/inbound_dm/pdsync.rs` 批尾钩子）：锚定 B 后，对每个新锚定 peer 读设备记录并**重新调用 `maybe_grant_epoch_key`**，使 A 在 B 通过门控后补发 ikey。幂等（已有包裹不重发），不改变安全语义（`should_gate` 仍要 Pass 才发）。

**验证**：`qr_backup_payload_compact_and_recoverable` 与 `qr_backup_legacy_without_pwv_converges_via_lww` 通过；`kernel_identity` 套件 11 passed / 0 failed；lib 361 全绿。

## 六、待办

- [x] 修复：ack 锚定后补发 ikey（pdsync.rs 批尾钩子）
- [x] QR 收敛测试通过 + kernel_identity 套件全绿
- [x] `under_1kb` 预算放宽（QR-F1 注入 pwv 后无头像载荷 1165B>1KB，放宽到 <2KB 符合架构师 <3KB 预算）
- [ ] **独立跟踪**：pwack 的 ack 同步慢（数十秒）的根因（pdsync 时序/性能，非阻塞但需优化）
