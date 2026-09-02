# org-sync worker 出站停滞修复设计（F6）

> 状态：**已实施**（2026-09 立项并落地；评审
> [org-f6-review](../../review/org-f6-review)，1180 测试全绿 + 故障注入
> 场景 scenario_org_sync_stall PASS；e2e 复跑收口见
> [testing/org-o2-acceptance](../../testing/org-o2-acceptance) §5 F6）。
>
> 来源：e2e 终验间歇性故障（1–2/15），[testing/org-o2-acceptance](../../testing/org-o2-acceptance)
> §5 F6；日志归档 `temp/o2-acceptance/f6-worker-stall/`。测试工程师嫌疑点：
> reconcile 的 dm 往返、无 DHT 对等时 DHT 操作无超时兜底。本文是代码审计
> 后的根因裁决与修复设计。

## 1. 证据形态与约束

实测形态（验收记录 + 归档日志）：

- 多被邀请人 join 场景，A 的 orgsync-hello 出站**稀疏后归零**（A→B 全程
  4 次、A→C 1 次；健康口径 40s 约 20+ 次/端）→ 对端「预录成员快照未达」
  → join 失败；
- A 的成员表完好、连接面正常（8 连接 0 断开）、无 panic；**入站 host
  路径停滞期间正常响应**（`[HOST] handle_dm ENTRY` 持续）——排除全局
  锁死与 p2p 事件循环死亡；
- 归档日志是早期窗口快照（不含停滞段本身），停滞点不能从归档直接读出，
  最终确认依赖本次新增的完成心跳日志（§3.4）复现定位。

约束推论：orgsync-hello 出站的**唯一**驱动是 org-sync worker 串行队列的
`KeepaliveTick → maintain_org_tick` 末段（`org_sync/tick.rs:247`，watcher
驱动的即时 orgsync-hello 尚未接线，tick.rs:244–246 TODO）。入站正常 +
事件循环存活 + hello 归零 ⇒ 停滞点在 **worker 队列的 tick 处理链**上。

## 2. 根因审计

### 2.1 worker 链路全部 await 点审计

worker 主循环（`org_sync/mod.rs:273–284`）串行消费
`PushOrg / KeepaliveTick / SelfHelloNow`。逐点审计 tick/push 链路上的
await 有界性：

| 调用点 | 超时兜底 | 结论 |
| --- | --- | --- |
| `connect_peer` / `connect_peer_with_timeout`（pull.rs:74–77、push.rs:85–89、recovery.rs:91/:127/:150） | 10s（`CONNECT_TIMEOUT_SECS`） | 有界 |
| `org_pull_request`（pull.rs:106–111、:239–244） | 15s（api.rs:242） | 有界 |
| `org_share_direct`（push.rs:108–112） | 15s（api.rs:224） | 有界 |
| `dm_direct`（tick.rs:424/:473/:505/:521/:533、orgsync_hello.rs:162） | ~15s（api.rs:273） | 有界 |
| `dht_provide_record`（tick.rs:571–574）/ `dht_put_record`（tick.rs:641/:666）/ `dht_get_record`（recovery.rs:42、tick.rs:735） | 15s（api.rs:303/:316/:334） | 有界 |
| `wait_topic_subscriber`（push.rs:167–183）/ `wait_ack`（:148–163）/ pubsub 重试 | 5s 窗口 / 1.5s×5 | 有界 |
| **`local_node_info`**（tick.rs:198/:555、push.rs:173、pull.rs:31、recovery.rs:103/:167） | **无**（api.rs:280–284 裸 `rx.await`） | 无界 |
| **`broadcast`**（tick.rs:649、push.rs:128–131） | **无**（api.rs:124–132 裸 `rx.await`） | 无界 |

### 2.2 裁决：主根因 R1 = 串行队列无背压 + 单 tick 链路过长（事实停滞）

两个无界裸 await（`local_node_info`/`broadcast`）悬挂的前提是**事件循环
不再应答命令**；而命令 handler 全部是非阻塞注册式（event_loop.rs:741–797，
`begin_*` 登记即返回），入站正常证明循环存活——**R2（裸 await 悬挂）与
本次证据不吻合**，仅作硬化项保留（见 §3.3）。

最符合证据的机制是 **R1**：

1. KeepaliveTick 由事件泵按 keepalive 节奏**无界注入**
   （`kernel/p2p_ops.rs:258–260`，e2e 为 1s 一次），队列是 unbounded
   mpsc——**无任何背压/合并**；
2. 单个 tick 的串行链在半连接/对端繁忙时可达分钟级：reconcile 对 ≤2 个
   候选逐个 `connect(10s) + pull-list(15s) + 逐组织 pull(15s×N) +
   push_back（subscriber 5s + share 15s + pubsub ~8.4s）`——join 编排期
   （成员表频繁变更、对端正忙于入站合入）正是这些超时容易被吃满的
   窗口；
3. tick 耗时就近注入节奏 → 队列积压 → orgsync-hello（tick 末段步骤
   3.5）被排在前面的积压任务**无限推迟**，观测窗内表现为稀疏后归零；
   间歇性（1–2/15）由「当轮是否撞上半连接超时」解释。

R1 不是真死锁，是**事实停滞**（backlog 无限增长、出口被排到末尾的任务
饿死）——与全部观测吻合，且不要求任何单点永久悬挂。

次要候选 R2（裸 await）：本次证据不支持其为根因，但它们是链路上**仅有**
的无界点，修复成本低，一并收口（防未来事件循环带病场景下同一症状复发
且更难查）。

### 2.3 被排除的候选

- 事件循环命令悬挂：handler 全非阻塞（§2.2），且入站正常反证；
- DHT 无超时（测试工程师嫌疑点）：API 层 15s 超时齐全，provide 实际
  即时返回（`begin_dht_provide` → `republish_provided` 登记即发 Ok，
  dht.rs:140–149）——嫌疑排除，但 kad 查询内部超时（~60s 量级）长于
  API 超时，pending 表条目残留属资源洁癖问题，不致病；
- mutex 中毒/死锁：无 panic 日志，且入站 handler 共享同一批锁；
- `query_node_presence_addrs`（tick.rs:110）：在 `SelfHelloNow` 的 spawn
  分支，不占 worker 队列。

## 3. 修复设计

### 3.1 R1-a：KeepaliveTick 注入合并（背压）

事件泵注入点（`p2p_ops.rs:258–260`）加「tick 在飞」标记
（`Arc<AtomicBool>`）：已有未消费的 tick 时跳过注入。tick 是幂等周期
任务，积压 N 份与 1 份语义相同。worker 开始处理 tick 时清标记。
PushOrg/SelfHelloNow 是事件语义，不合并、不受限。

### 3.2 R1-b：tick 分阶段超时预算

`maintain_org_tick` 拆为四个阶段，各自包 `tokio::time::timeout`，超时即
放弃本阶段进入下一阶段（阶段间无依赖）：

| 阶段 | 内容 | 预算 | 取值依据 |
| --- | --- | --- | --- |
| S0 网关/地址发布 | `refresh_gateway_providing` + `refresh_org_address_publishing` | 10s | 正常为本地读写 + 即时返回的 provide；容忍一轮 dht API 超时（15s）内的部分场景，取 10s 截断（provide 即时、put 罕见） |
| S1 自设备链路 | `maintain_self_device_link`（含 Resync 快照 4 连发） | 10s | 正常 <100ms；最坏 4×dm 超时，截断到 10s |
| S2 反熵对账 | reconcile × ≤2 候选 | 20s | 正常已连接往返 <1s；给一次 connect+list 超时的完整余量，吃满即放弃本轮 |
| S3 orgsync-hello | `maybe_send_orgsync_hello` | 10s | 逐端点 dm 直发，正常 <100ms |

**S3 独立保障**：hello 是 tick 的出口语义，前序阶段超时放弃不得跳过
S3——阶段化后 S3 恒执行。总预算 ≤50s（外加 S1/S2 前一次 5s 兜底的
`local_node_info` 读取，真实上限 ≈55s——评审修正口径，org-f6-review
§3.1），约小于生产 keepalive 间隔（60s，mod.rs:158 注释「最坏 ~60s」）；
e2e 1s 注入下超时轮次被 3.1 的合并吸收，不积压。

### 3.3 R2：裸 await 补超时（硬化，非本次根因）

`p2p/node/api.rs` 的 `local_node_info`、`broadcast`（连带同形态的
`announce_now`/`publish_plugin_announce`/`relay_status`/`challenge_peer`
一并审计补齐）包 5s 超时。取值依据：命令应答是本地事件循环往返，正常
亚毫秒；5s 容忍事件循环极端繁忙，又不构成可感停滞（对齐既有
connect 10s / pull 15s 量级之下限）。

### 3.4 可诊断性：worker 完成心跳（测试工程师建议采纳）

- worker 每完成一个请求打一行 INFO：`[ORG_SYNC] request done |
  kind=<KeepaliveTick|PushOrg|SelfHelloNow> elapsed=<ms> queue_depth≈<n>`
  ——停滞复现时从「最后一条 done 的 kind + 下一阶段未出现」直接读
  出卡点；
- tick 各阶段进入/完成打 DEBUG，阶段耗时超 5s 升 WARN（
  `[ORG_SYNC] tick stage slow | stage=S2 elapsed=…`）；
- 阶段超时时打 WARN 明示放弃（`stage S2 budget exceeded, skipped`）——
  与「静默缓慢」区分。

### 3.5 协议与兼容性

纯内核实现层修复：零协议/线形变化、零存储格式变化、无新旧混跑问题。
`wiki/protocol` 无需修订。

## 4. 改动文件清单（预估）

| 文件 | 改动 | 分级 |
| --- | --- | --- |
| `code/core/src/kernel/p2p_ops.rs` | tick 注入合并（在飞标记，:258–260） | **必须** |
| `code/core/src/kernel/org_sync/mod.rs` | worker 循环：tick 开始清在飞标记 + 请求完成心跳日志 | **必须** |
| `code/core/src/kernel/org_sync/tick.rs` | `maintain_org_tick` 四阶段化 + 各阶段 timeout + 阶段心跳/S3 恒执行 | **必须** |
| `code/core/src/kernel/org_sync/pull.rs` | reconcile 适配阶段预算（外层 timeout 由 tick 包，内部无需改；如需更细可在候选循环间检查剩余预算） | **必须**（随 tick） |
| `code/core/src/p2p/node/api.rs` | 裸 `rx.await` 补 5s 超时（local_node_info/broadcast 等） | **必须**（硬化） |
| `code/core/src/kernel/org_sync/push.rs` / `recovery.rs` / `orgsync_hello.rs` | 零逻辑改动（均已走有界 API；心跳日志可选加） | — |
| `code/core/examples/e2e_node` + `code/scripts/e2e` | 故障注入测试命令（§5） | **必须**（间歇故障的复现手段） |

## 5. 测试方案（间歇性故障的验证口径）

间歇故障不能靠「复跑 N 次没复现」验收——采用**故障注入 + 超时缩短复现**：

- **单测（worker 语义）**：tick 合并——连续注入 3 个 KeepaliveTick 只执行
  1 次（在飞标记）；PushOrg/SelfHelloNow 不被合并；
- **单测（阶段超时）**：mock/假 P2pNode 使 `org_pull_request` 挂起至超时，
  断言 tick 在 S2 预算内放弃且 **S3 仍执行**（hello 照发）；
- **故障注入 e2e**：e2e_node 加测试命令（如对端「收到 org-pull 不应答」
  开关），复现半连接长超时 → 断言 A 的 orgsync-hello 出站间隔 ≤ 总预算
  上限、队列不积压（凭心跳日志/`queue_depth` 判定）、join 在窗口内完成；
- **复跑收口**：org_orgq 连跑 ≥15 次（覆盖原 1–2/15 发生率）全绿；
  若仍复现，心跳日志直接给出停滞阶段，进入下一轮定位；
- **回归**：core lib / kernel_orgsync_inbound / run_all 全绿。

## 6. 分级

**本次必须做**：§3.1 tick 合并、§3.2 阶段预算（含 S3 恒执行）、§3.3 裸
await 超时、§3.4 心跳日志、§5 故障注入与复跑收口。

**可后续做**：reconcile 候选循环内的剩余预算检查（更细粒度放弃）；
orgsync-hello 的 watcher 驱动即时触发（tick.rs:244 TODO，独立于本修复）；
kad pending 表残留条目的周期清扫（资源洁癖）。
