# 评估：删除优先类目 rediscovery 退避状态机

> 状态：**架构评估结论（只读分析，不改实现代码）**。产出设计判断，实施由执行 Agent 落地。
> 关联：本评估是 [连接策略](connection-policy)（M6/M8 裁决）对 [节点重新寻址](peer-rediscovery) §4.8 退避状态机的最后一块裁剪。删除对象：`code/core/src/p2p/node/tick.rs:88` 的 `poll_rediscovery_retries()` 调用 + rediscovery.rs 的退避状态机。
> 术语：空间 space / 会话 conversation / 成员 member，与全仓库统一。

---

## 一、评估结论

**该改动安全、可行、符合项目连接哲学，准予实施，但有一个必须保留的关键职责（非阻断，是实施边界）。**

整体方向与 connection-policy M6/M8「tick 内零主动拨号、彻底事件驱动、失败即沉默」的裁决完全一致。优先类目 rediscovery 的退避状态机（`RediscoveryState::Backoff/Offline`、`poll_rediscovery_retries`、`rediscovery_backoff_ms`、`REDISCOVERY_MAX_FAILURES`、`REDISCOVERY_BACKOFF_MAX_MS`）本质是「tick 到点自动重试」，与 M8 删除 `OverlayDialBackoff` 是同一类周期重试，应当一并删除。

**⚠️ 唯一强制保留点**：`fail_rediscovery_attempt` 不可整个删除，须改写为「失败即回 Idle 静默」的 `abort_rediscovery_attempt`。理由是它同时承担竞速状态收尾职责（见问题清单 2），删除会导致 peer 卡死在 `Racing` 状态、后续 `start_rediscovery` 被守卫永久拒绝。这是本评估唯一的 🔴 阻断（若按「直接删状态机」实施则阻断；按本评估的实施边界则无阻断）。

无其它 🔴 阻断项。无需要用户额外拍板的取舍（两处既有的文档/代码语义分歧已在 connection-policy-implementation §3.3 记录，与本次改动正交，不属本评估范围）。

---

## 二、问题清单（逐条）

### 1. 删除退避后，优先类目 peer 断线的恢复路径是否足够兜底？

**结论：足够。不存在「长时间离线后无法重新连上」的死锁。**

事件驱动恢复路径清单（删除退避后仍全部保留）：

| 恢复路径 | 触发事件 | 触发点 | 兜底覆盖场景 |
|---|---|---|---|
| 登录一次性刷新+拨号 | 启动/登录 | `bootstrap_login_dials`（M2） | 启动时对全量优先 peer DHT 刷新地址拨一次 |
| 网络恢复重拨 | 本机网络变化确认 | `redial_priority_peers`（event_loop.rs:368，事件驱动）+ `bootstrap_overlay_dial` | **双端同时离线后同时上线**的关键路径 |
| 发送时懒触发 | 本账号要主动发数据 | DM `begin_dm_attempt` / 自设备 `self_hello_now` / org 写入 | **用户一操作即会合**，失败入离线队列 |
| 对端拨入 | 对端也执行本流程 | 被动接受入站 | 双端任一先动作即收敛 |
| mDNS | 局域网发现 | 既有 | 同网段即连 |
| DHT 记录刷新 | `ExternalAddrConfirmed`/周期重发 | 让别人能找到我 | 维持可达性 |

关于「设备长时间离线后无法重新连上」的担忧：**该担忧在删除退避前就已不存在，且与退避无关。** 退避的封顶是 10 分钟且连续 5 次失败就 `Offline` 永久沉默——也就是说，在**现有退避机制下，设备离线 ≥ 50 分钟（5×10min）后，rediscovery 自己就永久放弃该 peer 了**。真正的「恢复」从来不是靠退避周期重试，而是靠 §4.1.2 切网事件 / 发送懒触发 / 对端拨入。删除退避后，`Offline` 这个「永久放弃」也一并消失——反而**消除了一个「长时间离线后拒绝重试」的隐患**。

补充论证：connection-policy §9 风险 1 已裁决「双方同时离线后同时上线」由网络恢复事件补拨解决（§11.1 已决，`redial_priority_peers` 保留）。这正是优先类目断线恢复的主兜底，与退避无关且已落地。

### 2. 退避状态机除「定时重试」外是否承担其它职责？删除后由谁承接？

**结论：承担了一个必须保留的职责——竞速状态收尾（失败后离开 Racing）。**

`fail_rediscovery_attempt`（rediscovery.rs:239-261）有三个职责：

1. **退避调度**：递增失败计数 → 计算 `rediscovery_backoff_ms` → 置 `Backoff{next_retry_at}` → `Offline`。← **可删**
2. **竞速状态收尾**：把所有失败路径从 `Racing` 迁出。其注释（rediscovery.rs:124、230-232）明确：「所有命中但确认失败的路径都必须推进状态机，不能停留在 Racing——否则该 peer 的竞速永不结束」。← **必须保留**
3. **Offline 去重**：`Offline` 状态阻止重复 miss 复活。← 随退避删除后不再需要（无周期触发即无重复）

**承接关系**：
- 职责 2（竞速收尾）**必须由改写后的 `abort_rediscovery_attempt` 承接**——删除退避分支后，失败路径直接 `RediscoveryState::Idle`（或直接 `remove`），并清理 `pending_rediscovery_confirm` / `rediscovery_failures` 暂存。这是本次改动唯一不能省的核心。
- 职责 3（去重）由 `start_rediscovery` 的 Racing 守卫承接（见问题 3）。

### 3. `start_rediscovery` 的守卫删除退避后是否仍需保留？

**结论：需保留 Racing 守卫，删除 Offline/Backoff 分支。否则会引入重复竞速。**

当前守卫（rediscovery.rs:44-51）：
```rust
if self.rediscovery_states.get(&peer)
    .is_some_and(|s| !matches!(s, RediscoveryState::Idle | RediscoveryState::Offline))
{ return; }
```
语义是「拒绝非 Idle / 非 Offline」，即拒绝 `Racing` 和 `Backoff`。

- **`Racing` 守卫必须保留**：删除后，若该 peer 已有一轮竞速在途（本地拨号 + DHT 查询未收尾），新一轮事件（网络恢复、发送懒触发、对端信息刷新）再次触发 `start_rediscovery` 会发起重复竞速——DHT 重复查询 + 重复拨号。这正是原设计 §4.8 引入状态机要解决的「避免重复查询和无限重试」。
- **`Backoff`/`Offline` 分支删除**：删除退避状态机后这两个变体不再产生，`matches!` 里 `Offline` 分支是死分支，`Backoff` 变体直接消失。守卫收敛为「拒绝 `Racing`」即可。

`redial_priority_peers`（event_loop.rs:383-391）内部有**同款守卫**，需同步收敛为「拒绝 Racing」。注意 `redial_priority_peers` 在「有缓存地址」分支是**直接拨号并手动置 Racing**（event_loop.rs:417-423），不走 `start_rediscovery`——它也会因为状态停留在 `Racing` 而被自己的守卫挡住后续触发，所以守卫的「竞速在途去重」语义对该路径同样重要。

**竞速状态的生命周期收敛**（关键）：`Racing` 状态必须在竞速有明确结果时离开——成功（`ConnectionEstablished` → `complete_rediscovery_confirm` → Idle）、失败（`abort_rediscovery_attempt` → Idle）、DHT 未命中（`on_rediscovery_dht_miss` → 改写后的 abort → Idle）。任何一条失败路径都不能停在 Racing，否则后续事件被守卫永久拒绝（正是问题 2 强调的收尾职责）。

### 4. 只删 tick.rs:88 调用 vs 彻底删状态机，哪个是正确最小改动？

**结论：必须彻底删除退避状态机，只删调用是错误的最小改动，会留死代码隐患。**

- **只删调用（中间态）**：`poll_rediscovery_retries` 无调用方 → `Backoff` 变体仍被 `fail_rediscovery_attempt` 产生、`poll_rediscovery_retries` 逻辑死代码（编译器 `dead_code` 告警），`rediscovery_backoff_ms` / 常量无消费方。更严重：**`Offline` 仍会被产生**（fail 计数到 5），`start_rediscovery` 的 Offline 守卫分支仍存活，但 Offline 之后**没有任何机制能复活**（poll 删了）——peer 永久静默，这是**比现状更差的隐藏 bug**。所以「只删调用」不但不干净，反而制造一个真正的死锁。
- **彻底删除**：删 `Backoff`/`Offline` 变体、`poll_rediscovery_retries`、`fail_rediscovery_attempt` 的退避分支（改写为 `abort_rediscovery_attempt`）、`rediscovery_backoff_ms`、常量 `REDISCOVERY_MAX_FAILURES`/`REDISCOVERY_BACKOFF_MAX_MS`、tick.rs:88 调用。状态机收敛为仅 `Idle`/`Racing` 两态。这才是与 M8 删除 `OverlayDialBackoff` 一致的干净改动。

### 5. 测试影响范围

**结论：tests.rs 3 个退避/Offline 相关测试删除或改写，rediscovery.rs 单测清理，另需补「竞速收尾」回归测试。**

| 测试 | 处置 | 理由 |
|---|---|---|
| `rediscovery_backoff_schedule`（rediscovery.rs:305） | **删除** | 测试 `rediscovery_backoff_ms`，函数删除 |
| `rediscovery_backoff_can_retry_after_deadline`（tests.rs:327） | **删除** | 测 `poll_rediscovery_retries` + Backoff 重试，机制删除 |
| `rediscovery_exhaustion_reaches_offline`（tests.rs:348） | **删除** | 测 Backoff/Offline 封顶，机制删除 |
| `rediscovery_dial_failure_attribution`（tests.rs:401） | **改写** | 断言「计一次失败进 Backoff + failures=1」改为断言「竞速拨号失败后清暂存 + 回 Idle（竞速收尾）」，保留「无状态 peer 不受影响 / 并行 A 阶段不影响」两段 |
| （新增）`rediscovery_failure_aborts_to_idle` | **新增** | 覆盖问题 2/3：DHT 未命中、确认失败、竞速拨号失败后，peer 从 Racing 回 Idle（而非卡死），且后续可再次 `start_rediscovery` |

同时 `mod.rs` / `tests.rs` / `event_loop.rs` 里 `rediscovery_failures` 字段初始化、`RediscoveryState::Backoff/Offline` 引用随变体删除一并清理（`#[allow(dead_code)]` 的 `dht_query_id` 保留以对齐文档——见文档修订清单）。

### 6. peer-rediscovery.md 文档是否需要同步修订？

**结论：必须修订，否则文档与实现漂移。**

- **§4.3**「未命中 → 指数退避重试（1/2/4 min，上限 10 min）连续 5 次 → 标记 offline」：改为「未命中 → 静默，等下一个真实事件（网络恢复 / 发送懒触发 / 对端拨入）」。触发时机已由 connection-policy §5.3 改为「发送时懒触发」，非「断线即竞速」——§4.3 顶部「连接断开（ConnectionClosed）→ 立即并行竞速」的表述也需同步为「发送时/网络恢复时懒触发」。
- **§4.8**「竞速状态机」整节：状态机收敛为 `Idle`/`Racing` 两态，删除 `Backoff`/`Offline` 及退避节奏描述，补「失败即回 Idle 静默」的收尾语义与「Racing 守卫去重」。
- **§5.2 隐私**「查询仅在断开时触发、频次低」：因触发时机已改，措辞对齐「查询仅在懒拨号/网络恢复事件触发」。
- 附带的实施追踪文档（peer-rediscovery-implementation.md §1 第 7 步、§6.1 参数表、§7 测试清单）也需同步，避免文档链漂移。

### 7. 最终架构裁决

**裁决：安全、可行、符合项目连接哲学，准予实施。**

- 符合性：M6/M8 裁决「tick 内零主动拨号、失败即沉默、去重靠排序制不靠失败记忆」的同类延伸。退避状态机是「tick 到点自动重试」，是最后一块未清理的周期重试，删除后 p2p tick 内主动拨号路径彻底清零。
- 一个 🔴（按错误实施方式才会触发）：若实施时把 `fail_rediscovery_attempt` 整个删除而不保留「失败回 Idle」收尾，会让 peer 卡死在 Racing 导致永久无法重拨。正确实施（见实施边界）无阻断。
- 无需要用户确认的取舍。

---

## 三、实施边界（删什么 / 留什么 / 改什么）

### 删除
| 项 | 位置 |
|---|---|
| `tick.rs:88` `self.poll_rediscovery_retries()` | `p2p/node/tick.rs` |
| `RediscoveryState::Backoff{..}` / `Offline` 变体 | `p2p/node/rediscovery.rs` |
| `poll_rediscovery_retries()` | `p2p/node/rediscovery.rs` |
| `rediscovery_backoff_ms()` | `p2p/node/rediscovery.rs` |
| `fail_rediscovery_attempt` 的退避分支（计数/Backoff/Offline） | 见下方「改写」 |
| `REDISCOVERY_MAX_FAILURES` / `REDISCOVERY_BACKOFF_MAX_MS` | `p2p/constants.rs` |
| 测试：`rediscovery_backoff_schedule` / `rediscovery_backoff_can_retry_after_deadline` / `rediscovery_exhaustion_reaches_offline` | 见测试清单 |

### 保留
| 项 | 位置 | 理由 |
|---|---|---|
| `Racing` 状态 + `start_rediscovery` 的 **Racing 去重守卫** | `rediscovery.rs` | 防重复竞速（问题 3） |
| `start_rediscovery` 的并行竞速本体（缓存拨号 ∥ DHT 查询） | `rediscovery.rs` | 事件驱动恢复的核心手段，不删 |
| `on_rediscovery_dht_hit` / `on_rediscovery_dht_miss` / `on_rediscovery_dial_failed` 的调用接线 | `dht.rs`/`swarm_events.rs` | 事件回调路径，保留 |
| `redial_priority_peers` 及其内部守卫 | `event_loop.rs` | 网络恢复事件补拨，M8 保留项 |
| `Racing` 中 `dht_query_id` 字段 + `#[allow(dead_code)]` | `rediscovery.rs` | 对齐文档状态定义，保留 |

### 改写
| 项 | 现语义 | 改为 |
|---|---|---|
| `fail_rediscovery_attempt` → **`abort_rediscovery_attempt`** | 失败计数 + 退避调度 + Offline | **失败即回 Idle 静默**：清理 `pending_rediscovery_confirm` / `rediscovery_failures`，`rediscovery_states` 置 `Idle`（或 `remove`）。保留「竞速收尾，不卡 Racing」职责 |
| `start_rediscovery` 守卫 | `!matches!(s, Idle \| Offline)` | `matches!(s, Some(Racing{..}))` 时 return（仅 Racing 去重） |
| `redial_priority_peers` 守卫（event_loop.rs:383-391） | 同款 Idle/Offline 排除 | 收敛为「拒绝 Racing」 |
| `confirm_dht_node_record_for_rediscovery` 的 fail 闭包 | 调 `fail_rediscovery_attempt` | 调改写后的 `abort_rediscovery_attempt` |
| `on_rediscovery_dht_miss` | 调 `fail_rediscovery_attempt` | 调改写后的 `abort_rediscovery_attempt` |

**注意**：`RediscoveryState` 从 4 态收敛为 2 态（`Idle`/`Racing`），这是**纯内部内存态收敛，不触碰任何协议线形 / 存储键 / 对外契约**，属「零契约改动」。

---

## 四、文档修订清单

| 文档 | 修订点 |
|---|---|
| **本评估文档** | 本文为评估结论交付物（不挂 Sidebar，属过程记录） |
| `connection-policy.md` | §8 裁决表 Backoff/Offline 行补「已落地」标记；状态头 M8 追加裁决（可选） |
| `connection-policy-implementation.md` | 新增 M10 实施记录：删优先类目退避状态机（对齐 §8 裁决） |
| `peer-rediscovery.md` | §4.3 触发时机与失败语义、§4.8 状态机收敛、§5.2 隐私措辞 |
| `peer-rediscovery-implementation.md` | §1 第 7 步、§6.1 参数表、§7 测试清单同步 |
| `wiki/_Sidebar.md` | 无需新增条目（复用既有 p2p 链接） |

---

## 五、实施拆分（给执行 Agent）

| 步 | 内容 | 依赖 | 涉及层 |
|---|---|---|---|
| S1 | 改写 `rediscovery.rs`：删 Backoff/Offline 变体、`poll_rediscovery_retries`、`rediscovery_backoff_ms`；`fail_rediscovery_attempt` 改写为 `abort_rediscovery_attempt`（失败回 Idle + 清暂存）；`start_rediscovery` 守卫收敛为仅拒绝 Racing | 无 | p2p 纯逻辑 + 事件循环 |
| S2 | `tick.rs:88` 删 `poll_rediscovery_retries()` 调用；`constants.rs` 删 `REDISCOVERY_MAX_FAILURES`/`REDISCOVERY_BACKOFF_MAX_MS` | S1 | p2p 事件循环 |
| S3 | `event_loop.rs` `redial_priority_peers` 守卫收敛为仅拒绝 Racing；清理 `rediscovery_failures` 字段初始化与引用 | S1 | p2p 事件循环 |
| S4 | 测试：删 3 个退避/Offline 测试，改写 `rediscovery_dial_failure_attribution`，新增 `rediscovery_failure_aborts_to_idle` | S1–S3 | 测试 |
| S5 | 文档：修订 peer-rediscovery.md、connection-policy-implementation.md（新增 M10 记录）、connection-policy.md（M8 状态头）、peer-rediscovery-implementation.md | S1–S4 | 文档 |

每步独立可验证、可回滚。S1 是核心（含唯一强制保留点），S5 文档须与代码同批落地避免漂移。
