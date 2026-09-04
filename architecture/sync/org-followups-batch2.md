# org 系后续项·阶段二批裁决（overview K 口径 / friend 系 raw 调用点普查）

> 状态：**方案已定，待实施**（2026-09；「记录在案的后续项全部收口」的
> 阶段二批）。阶段一批见 [org-followups-batch1](org-followups-batch1)，
> 阶段三批见 [org-followups-batch3](org-followups-batch3)。

## 1. overview 的 K 口径细分（org/replica.rs 原 TODO 的语义部分）

### 1.1 现状

`compute_org_sync_overview`（`org/replica.rs:235` 起）按**成员**计副本：
`everSynced` = 30 天窗口内同步过（`ORG_REPLICA_FRESH_WINDOW_MS`，
replica.rs:23）或 sync-state 版本覆盖当前版本；本机恒计入。这是旧模型
「按成员节点计副本」的口径，与 [org-data-sync](org-data-sync) §4 的新定义
（全体数据账号的 PC 类设备副本合计 ≥3，且每个数据账号至少 1 台 PC 计入；
all-members 集合无 K）不符。阶段二已落地前置：orgsync 活动反哺记账
（hello/数据活动进入观测面）。

### 1.2 裁决：本次做（用户拍板全部收口），语义定义如下

- **集合分类**：all-members 集合**无 K**（全员全量，每个成员都是副本，
  不进 K 口径、不做达标判定）；只有 data-accounts 集合参与 K=3 记账；
- **副本计数单元** = （数据账号，PC 设备）对。「持有副本」的操作性
  定义 = 该设备在新鲜窗口（沿用 30 天）内**履职被观测到**：证据源 =
  orgsync-hello 的 `roles` 含 `"data"` 且 `deviceClass="pc"`（两字段
  线形已有，org-orgsync §20.3）——hello 即「我驻留 data-accounts
  集合数据并可服务」的履职声明，手机（deviceClass=mobile）不计入；
- **达标判定**：组织级 = 去重后的 PC 设备副本合计 ≥ 3；逐账号 = 每个
  数据账号 ≥1 台 PC 设备在窗口内履职。`(1,1,1)` 合格、`(3)` 合格
  （单数据账号小组织默认形态）、`(2,0)` 不达标（有空心数据账号）；
- **不达标只提醒，不自动处置**（§4 既定红线不变）；Overview 输出改
  **两级**：组织级 `m/3` + 逐数据账号达标标签；
- **观测持久化**：hello 入站的「数据账号履职标记」（现有
  `orgq:da:online:` 目录，`orgq_mark_data_account_online`）扩展携带
  deviceClass + 观测时刻——在线目录是瞬态语义，K 记账需要窗口期
  持久观测，落 `wm` 同族新键或扩展目录值（实施细节，键族本地属性
  不进同步流量）。

### 1.3 改动点与测试

| 文件 | 改动 |
| --- | --- |
| `code/core/src/org/replica.rs` | `compute_org_sync_overview` 新口径 + 两级输出类型；旧 TODO 注释删除 |
| `code/core/src/kernel/inbound_dm/orgsync.rs` / `sync/orgsync/orgq_online.rs` | hello 履职观测持久化（deviceClass + 时刻） |
| kernel overview 门面（`getOrgSyncOverview` 填充处） | 读新观测键填充两级口径 |
| UI 侧（`app/`，两级呈现既有设计） | 读新字段（随实施对接） |

测试：口径单测 `(1,1,1)`/`(3)`/`(2,0)` 三例 + all-members 不计 K +
窗口过期降级 + 观测键读写；既有 overview 用例按新口径修正。
兼容性：overview 是本地记账/UI 展示面，零协议变化；旧 sync-state 口径
直接切换（未发版）。

## 2. friend 系 raw 调用点普查（7 点）

### 2.1 逐点核实与分类

普查清单（入站均持 raw 存储，`upsert_friend_pdsync` 记账已下沉中间件、
raw 上沉默无记账，`contact/service/mod.rs:147–159`）：

| 调用点 | 写入对象 | 分类 | 裁决 |
| --- | --- | --- | --- |
| `kernel/inbound_dm.rs:443`（friend-accept 入站建朋友） | `ct:friend:{from}` 真实朋友记录（**在 fold 内**） | 本机新事实 | **补记账** |
| `kernel/inbound_dm/friend.rs:189`（已是朋友又收申请，刷新 avatar） | 同上 | 本机新事实 | **补记账** |
| `kernel/inbound_dm.rs:494`（`heal_self_friend_peer` 自愈） | `ct:friend:{self}` 自记录（**对称排除**于 fold/增量） | 排除键 | 维持现状 |
| `kernel/inbound_dm/friend.rs:93`（自设备配对握手） | 自记录 | 排除键 | 维持现状 |
| `kernel/dm_delivery/addressing.rs:151/:195/:203`（自指污染自愈/设备回填） | 自记录 | 排除键 | 维持现状 |
| `code/core/src/kernel/identity/login.rs:643`（QR 恢复配对） | 自记录 | 排除键 | 维持现状 |
| `code/core/src/contact/service/sync.rs:180`（contact-sync 快照合入） | 远端数据合入 | 已对端记账（`apply_snapshot_remote`，正确范式） | 不动 |

### 2.2 裁决：分类处理——真实朋友记录两点补记账，其余维持

- **补记账形态**：调用点把 `upsert_friend_pdsync` 改为显式
  `crate::sync::put_personal(storage, ctx.node_id, &key, &json, now)`
  （raw 句柄上直调，对齐 `inbound_dm/orgq.rs:102` 与 F7
  `org_invite.rs` 的既定先例）；不换成版本化句柄（§X 入站持裸存储
  不变量不动）；
- **区分规则（今后准则）**：「**内容是否本机新事实**」——入站事件触发
  的本地状态变迁（我接受 → 朋友关系成立）= 本机事实 → 本机记账；
  内容源自远端数据（快照/记录合入）= 远端事实 → 对端记账或不记账；
  对称排除键（自记录）不适用本规则；
- **回声风险分析（用户疑虑点）**：`put_personal` 直调 raw 句柄**不
  touch `last_local_write_ms`**（该信号只有 VersionedStorage 句柄写
  才产生）→ 不触发即时 hello；对端合入走 `apply_personal_remote`
  保留远端 vv、不推本机分量 → digest 不变、无稳态 hello 回声；且双方
  写的是不同键（A 写 `ct:friend:B`、B 写 `ct:friend:A`），无共享键
  并发互灌。storm-fix §5 的红线（合入不推本机分量）不受触犯；
- **收益**：两条本机事实记录自此进 pdsync 折叠/增量，自设备经反熵
  收敛——legacy contact-sync 快照通道退役后传播不断（现状只靠快照
  应答兜底）。

### 2.3 测试要求

- 两点补记账后：pmeta 存在、vv 为本机 per-node 序号、记录经 pdsync
  增量可见；
- 自记录五点：维持对称排除断言（折叠/增量不含自记录，写后无 pmeta
  传播——现状行为钉住）；
- 无回声：对端合入后 digest 不变（既有 digest 用例护航）+ 补一条
  「accept 建朋友 → 对端合入 → 双方折叠收敛后 Equal」用例；
- 回归：kernel_contact / contact 相关套件全绿。

## 3. 汇总

| 项 | 结论 | 分级 |
| --- | --- | --- |
| 1 overview K 口径 | 本次做：all-members 无 K；data-accounts 按（数据账号×PC 设备）计 K=3，证据源 = hello roles+deviceClass 履职观测 | 待实施 |
| 2 friend 系普查 | 分类处理：inbound_dm.rs:443 / friend.rs:189 补本机记账（显式 put_personal）；自记录 5 点维持；sync.rs:180 不动 | 待实施 |

两项均属本地机制，零协议变化，无新旧混跑问题。回归基线：core 全量绿。
