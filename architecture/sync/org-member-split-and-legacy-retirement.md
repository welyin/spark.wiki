# per-member 记录分拆 + legacy pluginDocs 平面退役设计（阶段四A）

> 状态：**P1（分拆双写+读切）、P2（通道迁移）、P3（legacy 出站停发）已
> 实施**（2026-09）；P4（入站清除，唯一不可逆点）未做，门禁由架构师
> 裁决中。P3 落点：org-share 推送与 org-pull 对账出站删除（能力探测回退
> 一并删），`PushOrg` 改即时 orgsync-hello、sync-now 改 orgsync 触发、
> tick S2 删除、预录成员组织到达统一走邀请流 join；移除擦除升级账号级
> 传播（wipe 经 delete_personal 墓碑，pdsync 覆盖自设备）；修复 join 流量
> 挤占 dm 1s 限流窗口的确定性误伤（org-invite-reply/org-member-removed/
> orgq-resp 豁免）。协议 org-pull/org-sync 出站停发注记已落笔（待协议
> 守护会签）。入站面（org-pull 响应 / org-share 合入 / legacy join 回退
> 开关）原样保留待 P4。
>
> 收口对象：[org-meta-lww-fix](org-meta-lww-fix) §6.4（字段组级并发丢一侧）、
> [org-meta-rmw-fix](org-meta-rmw-fix) §5（踢出-合并可复活被踢成员）两个
> 已知残余的真解；[org-data-sync](org-data-sync) §8 挂账与
> [org-vv-fix](org-vv-fix) §5「遗留不改」的 legacy 平面退役。

## 1. legacy 平面现役职责盘点（退役前必须搬空的清单）

legacy 平面 = org-share（推送）+ org-pull（反熵对账）+ 其 sync-state 记账。
逐条盘点现役职责与退役去向：

| # | 职责 | 位置（文件:行号） | 退役去向 |
| --- | --- | --- | --- |
| L1 | **join 主通道**：`accept_invite` 经 connect + org-pull-list（捎 claim）+ org-pull-org 拉受邀组织 | `kernel/org_ops.rs:388–426` | orgsync 收敛等待（§3 R1） |
| L2 | **claim 捎带回填**：pull-list 携带 nodeInfoClaim，管理员侧 `apply_node_info_claim` 落库 | `org/pull.rs:139–192`、`org/service/snapshot_apply.rs:29–122` | **分拆后成员自写 `org:member:{org}:{self}` 条目**（本人字段组含 nodeInfo），claim 通道整体退役（§3 R1 依赖分拆） |
| L3 | **成员移除传播**：被移除者经 org-pull `removed` 状态得知并删本地组织 + 擦 orgq 现场 | `kernel/org_sync/pull.rs:245–261/:282` | 新增 dm 通知 + 被动信号（§3 R2） |
| L4 | **F8 自愈通道**：脱节丢成员后经 org-pull 从完好成员拉回 | org_sync/pull.rs `pull_org_apply` | 分拆后 orgsync 原生自愈（§3 R3，反而变强） |
| L5 | F4 对账兜底挂点（legacy 快照合入处的 outbound 邀请对账） | `p2p/host.rs:54` `apply_incoming_org_share` 链路 | 挂点挪到 orgsync 合入（batch3 §1 已有该挂点设计，legacy 挂点随退役删） |
| L6 | 旧端回退：能力探测未满时 org-share/org-pull 出站兜底 | `kernel/org_sync/push.rs:47–58`、`org/plugin_docs.rs:123–194` | 随全量升级删除（§3 R5） |
| L7 | pluginDocs 旧平面捎带（`doc:plugin:` 收集/应用） | `org/plugin_docs.rs`（迁移器 `migrate_plugin_docs` 已在） | 迁移器保留一个周期后随平面删（§3 R6） |
| L8 | keepalive reconcile 周期对账 + 手动 sync-now | `kernel/org_sync/pull.rs`、`kernel/org_ops.rs:820` | orgsync 反熵已是主通道；sync-now 改触发 orgsync hello |
| L9 | sync-state 记账（overview 旧口径数据源） | `org/sync_state.rs` | batch2 §1 的 K 口径落地后删除（**前置门禁**） |
| L10 | 自设备组织记录同步（pull 候选含自设备） | `kernel/org_sync/mod.rs:360–457` | 不受影响——自设备同步本来就是 pdsync 口径（org:meta 是 pdsync category），legacy pull 只是冗余第二通道 |

## 2. per-member 分拆设计

### 2.1 键形状与集合归属

- `org:meta:{orgId}` **保留为 summary whole 记录**：org 级字段
  （name/description/avatar/created*/gateways/dataAccounts/orgAddress/
  isPublic/extra + updatedAt）——写方 = 管理员、低频，维持 whole；
- 成员条目拆出为 **`org:member:{orgId}:{rootId}`**，merge = lww-record，
  逐成员一条；成员条目含现有全部成员字段（role/joinedAt/addedBy +
  nodeInfo + nickname/avatar/签名等本人资料 + accessKey + extra）；
- 集合归属：org:structure@v1 键域扩一行 `org:member:{orgId}:`
  （与 org:acl:/org:coll: 同集合全员流动）；
- **成员移除 = 成员记录墓碑**（org 域 dlog 传播，复制组确认后 GC）——
  「踢出」从此是显式墓碑事件，不再是「members 数组减一」，F8 §5 的
  「合并并集复活被踢成员」残余结构性消除；
- GC 注意：org dlog 等待集合按**当前**成员表计算
  （`org_dlog_gc_threshold` 本就动态读成员表，`dlog.rs:219–264`）——
  被踢者出表后不阻塞其墓碑的 GC，口径自洽（实施时补用例钉住）。

### 2.2 合并语义

- 成员记录：lww-record（vv + ts，既有 `apply_personal_remote_no_dlog`
  规则）；**accessKey 写一次守卫下沉到成员记录合入**（本地 Some 且与
  incoming 不同 → 保留本地 + WARN，与 F1 合并守卫同口径）；
- 成员条目内部两类写方（管理员改 role / 本人改资料+nodeInfo）并发改
  同一条目 → LWW 可能丢一侧：**保留字段组级合并但粒度降到成员级**
  （`merge_member_record(a, b)` = F1 `merge_org_meta_record` 的成员条目
  部分独立成函数，按记录秩取字段组）——F1 的合并逻辑不删除、降级
  复用；
- summary 记录：保留现有结构化合并（字段组按记录秩），成员级部分
  随 members 移出而退化消失；
- **author 伪造面**：成员记录的中继传播（A→B→C）使收端无法从信封
  from 判定作者——「本人字段组仅本人可写」维持现状口径（写路径纪律 +
  tx 本地审计），与今天 whole org:meta「复制组成员皆可覆写」的风险面
  相同，分拆不恶化；**可选加固**（成员记录内嵌作者签名）列后续项。

### 2.3 与 acl 创世锚 / orgkey 的交互

- acl 创世锚读 `org:coll:` 声明的 declaredBy——不受影响；
- acl/orgkey-deliver 验签读 signer 的成员表 accessKey——改读**装配
  视图**（summary + `org:member:` 前缀扫描）；`find_member`/
  `read_all_organizations` 等读路径全部走装配（§4.2 读切换）；
- 同批有序：orgsync-data 合入的两趟排序（acl 最后，f123 修复 2）——
  键域字典序 `org:acl: < org:coll: < org:member: < org:meta:`，成员记录
  先于 acl 处理，验签读到的是同批已合入的成员记录（batch1 §2 的
  「读最新成员表」口径自然延伸），无新死锁面；
- `ensure_builtin_collections` 声明注册不变（org:structure@v1 声明
  不变，仅键域扩行——声明记录内容不含键域清单，无需新代际）。

### 2.4 存量迁移

升级一次性迁移：读本地 org:meta → 逐成员写 `org:member:` 记录 +
重写 org:meta 为 summary-only（**双写期 members 段保留**，见 §4 混跑
策略——迁移只增 member 记录，不动 org:meta 的 members 段）。成员记录
初始 pmeta 经版本化句柄本机 bump：各端各自迁移产出内容相同、vv 不同
的等价记录 → 首轮 orgsync 交换判 Concurrent → LWW 收敛到同内容，
幂等无害（一次性写放大）。inbound 侧对「等价不同 vv」记录的合入
幂等。迁移失败的半态（部分成员已拆）由下轮启动迁移补齐（幂等扫尾）。

## 3. 两项的耦合（先分拆、后退役）

- **分拆后**：F1 合并降级为成员级（`merge_member_record`）+ summary
  字段组合并；F8 原子 RMW（`update_record_atomic`）**保留**——脱节
  形态对 per-member/summary 记录仍在（单条记录 vv/内容脱节），但
  爆炸半径从「整表」降为「单条」；F8 的收侧 WARN（members 减少
  监测）**退役**（members 不再被整值覆盖），改为 member 记录墓碑的
  异常监测（可选）；
- **F8 自愈改道**：分拆后脱节丢的是 `org:member:{org}:{C}` 单条记录，
  B（仍在成员表）持有该记录 → B→A 的 orgsync 反熵**不被「from ∈
  成员表」前置拦截**（B 在表中）→ A 自然收回该成员记录——自愈不再
  依赖 legacy pull，通道反而变强；被丢成员 C 本人仍被信封前置挡死
  （rmw-fix §2.3 推论不变），但 C 的条目恢复不再需要 C 参与；
- **legacy 退役依赖分拆**：L2（claim）由成员自写条目取代、L4（自愈）
  由 orgsync 原生通道取代——分拆是退役的前置；L1/L3 是退役自身的
  迁移工作（见 §4 P2）。

## 4. 分阶段实施计划（每阶段独立验收、可回滚）

| 阶段 | 内容 | 验收 | 回滚 |
| --- | --- | --- | --- |
| **P0 前置门禁** | batch2 §1（K 口径切履职观测）落地——sync-state 不再是 overview 数据源 | overview 两级口径联调 | —（已是独立批） |
| **P1-a 分拆·双写** | member 记录写路径上线：全部 org:meta 变更同时写 whole 记录（members 段照旧）+ per-member 记录；读仍读 whole | 双写一致性单测 + 联调无回归 | 关写开关，删 member 键 |
| **P1-b 分拆·读切换** | 读路径切装配视图（summary + member 扫描）；写保持双写 | 全测试套件以装配视图跑绿；双端联调 | 读切回 whole（成员记录残留无害） |
| **P2 通道迁移** | L1 join：accept_invite 改「connect + 轮询本地 org 到达（有界超时）」；L2 claim 退役（成员自写条目）；L3 新增 `org-member-removed` dm 通知（复用 F4 的 Org pending 队列补投）+ 被移除方擦除（wipe_orgq 既有）；F4 对账挂点挪净 | join/移除/回填三组联调用例 | 各通道保留 legacy 代码路径，开关回退 |
| **P3 legacy 出站停发** | org-share/org-pull 出站删除（能力探测回退一并删）；reconcile/sync-now 改 orgsync 触发 | 全 e2e 在「无 legacy 出站」下绿 | 版本回退 |
| **P4 legacy 入站清除** | 入站 handler、sync-state、pluginDocs 应用面、`doc:plugin:` 迁移器删除 | 全绿 + 代码面清理 | 不可逆点（见 §6） |

**不可逆点与门禁**：P1-b → P4 之间是双写/双通道共存期，全部可回滚；
P4 是不可逆点。P3 进入门禁 = P2 联调全绿 + 分拆双写在联调环境稳定
观察一轮发版周期。若门禁长期达不到（如 join 迁移暴露新问题），
**P3/P4 无限期挂账是可接受的终态**——双通道并存的维护成本远低于
带伤退役。

## 5. 协议规格影响清单（协议守护落笔）

- `wiki/protocol/org/org-orgsync.md` §20.2.3：org:structure@v1 键域增
  `org:member:{orgId}:` 行 + per-member lww-record 语义注记（含墓碑 =
  成员移除）；
- `wiki/protocol/org/org.md` 邀请/加入章节：join 编排改 orgsync 收敛
  等待 + `org-member-removed` dm 通知 kind（新信封 kind，字节级定义
  需协议守护新写一节）；
- org-pull/org-share 章节（§13 等）：标注「已退役」及版本窗口；
- golden vectors：org 组随 P1 补 member 记录线形向量（batch1 §4 口径）。

## 6. 新旧混跑策略

- 混跑期 = P1-a 起双写：新端 org:meta 保留 members 段（旧端读它无感），
  member 记录对旧端是未知键域——旧端 B3 白名单拒收含 member 键的批次
  （已知噪音，flag-day 立场同 F2/F7）；
- 新端收旧端流量：旧端只写 whole org:meta → 新端合入 whole 后**就地
  投影**出 member 记录（whole 合入点补投影写）——混跑期新端视图完整；
- P3（出站停发）即事实 flag-day：旧端自此收不到更新。全线未发版，
  无公网存量；若届时发版计划有变，P3 前需补 hello 能力位协商
  （F2 §6 可后续项的启用条件）。

## 7. 测试方案

- **分拆**：装配视图与 whole 读等价性（全量现有用例双跑）；双写一致
  性（变更后 whole 与 member 记录逐字段等价）；迁移幂等/半态扫尾；
  成员级合并（本人 vs 管理员并发改同一条目字段组存活）；accessKey
  写一次守卫在 member 记录合入点的用例；踢出 = 墓碑传播 + GC 不被
  被踢者阻塞；
- **F1/F8 残余收口**：字段组级并发丢一侧（成员级合并后两变更都保留——
  回补 lww-fix §4 被裁决放弃的原期望）；踢出-合并不复活（墓碑语义）；
  F8 脱节爆炸半径降为单条 + orgsync 原生自愈链（B→A 反熵收回成员
  记录）；
- **通道迁移**：join 无 legacy 全链（邀请→接受→收敛）；removed 通知
  到达/离线补投/本地擦除；claim 退役后新设备端点自写条目全员可见；
- **退役**：P3 后全 e2e 绿（含 run_all 8 场景 + org_orgq 连跑）；
- 每阶段验收以其「回滚后全绿」为镜像条件。

## 8. 风险与「不硬上」评估

- **分拆**：收益确定（两个已知残余真解 + claim 通道简化 + 脱节半径
  缩小），成本集中在读路径装配面（`find_member` 调用面广）——双写期
  设计把风险压到读切换一个开关上，**做**；
- **legacy 退役**：成本集中在 L1（join）与 L3（removed）两通道迁移，
  收益是删掉并行平面（F7/F8 类双线不一致缺陷的结构性来源）。裁决：
  **排进本批但不硬上**——P3/P4 以 §4 门禁为准，门禁不达则双通道
  共存为可接受终态，退役项挂账不删码；
- 混跑期旧端 B3 拒收噪音（member 键域）与 F2/F7 同立场，未发版接受；
- 成员记录 author 伪造面与现状同构（§2.2），可选加固（内容签名）
  列后续——若未来组织规模/威胁模型升级再立项；
- 迁移首轮「等价不同 vv」写放大：一次性、内容收敛，可接受。

## 9. 分级

**本批做**：P1-a / P1-b / P2 / P3（门禁通过前提）/ §5 协议修订。

**门禁后做**：P4（入站清除，不可逆点）——时机已裁决为「准备就绪 +
首个发版后一个观察周期执行」（2026-09，§11），非「门禁一过即做」。

**可后续做**：member 记录 author 内容签名加固；member 墓碑异常监测
（F8 WARN 的替代形态，视需要）；hello 能力位协商（仅当发版计划要求
新旧混跑）。

## 10. P2 评审疑点裁决（2026-09，org-p2-channel-review 建议 1/2）

> 来源：[review/org-p2-channel-review](../../review/org-p2-channel-review)
> §2.1 / §2.5。两项均为实施后回写，代码侧回归用例评审已补。

### 10.1 stub 自举的 pdsync ts 覆盖窗口 → 裁决：压低 stub pmeta.ts = 0

**问题**：join 自举 stub（`kernel/org_join_ops.rs:185–220`，`updated_at=0`、
members=[邀请人,本人]）经版本化句柄落库时 pmeta.ts = 当下时刻——
`updated_at=0` 的低秩只对 F1 记录秩有效；pdsync 的 Concurrent 裁决按
pmeta.ts——多设备账号中**后加入设备**的 stub 可凭 ts 优势整值覆盖
先加入设备的真实 whole（该设备 summary 段退化；装配视图靠 per-member
条目保住成员段，下轮 orgsync 自愈）。

**裁决：采「压低 pmeta.ts = 0」，否决「接受自愈窗口 + 补注释」**。
理由：stub 的语义是**零信息占位**——它在任何裁决面（F1 记录秩、
pdsync ts 裁决）都应当输；压 ts 是一行级成本，消除窗口而非依赖自愈
（窗口内 UI/读路径的 summary 抖动没有存在价值）。安全性已核：
`apply_personal_remote` 无 ts 时间窗拦截（pwv 专用窗不涉及），折叠只看
vv 不受 ts=0 影响；stub 的 vv bump 保留（传播/后续合并正常），仅 ts
归 0。实现形态：stub 经版本化句柄落库后 raw 补写一次 pmeta（ts=0，
vv 不动），或加专用 helper——实施细节，注释写明「占位记录 ts=0、
任何裁决皆输」。

### 10.2 对账前提与预录模型冲突 → 裁决：收紧触发信号为「invitee 自写分量到达」

**问题**：F4 第二层对账（batch3 §1.2）原前提「invitee 在成员表 ⟹ 已
接受」与预录模型冲突——管理员 `org-add-member` 预录后未应答者已在
成员表，任何合入都把未应答的 outbound pending 误标 accepted（
`reconcile_outbound_invites_with_members`，`org/service/invite_records.rs:356`），
且「终态不重置」幂等会挡掉后续 declined 回执。评审已将触发挂点补到
org:member 条目分支（`kernel/inbound_dm/orgsync/data.rs:229–244`）修复
「P2 主链路永不触发」，但前提缺陷在两处挂点（data.rs:182–194 与
:229–244）同在。

**裁决：采纳评审方向，两处挂点统一改用精确触发条件**——对某 outbound
pending 邀请的 invitee X，仅当**本次合入的记录**满足以下全部条件才
对账置 accepted：

1. 合入 applied=true（实际生效，既有条件）；
2. 合入后 X 在成员表（既有条件）；
3. **该记录的 `meta.vv` 至少一个分量键 ∈ X 的已知端点 peerId 集**
   （端点集取自本地成员表/条目的 node_info——预录即携 peerId，映射
   可得）——vv 分量 = 写入设备，分量命中 ⟹ 该记录由 X 的本人设备
   写过 ⟹ X 真走了接受编排（自写条目只在 accept 路径产生，
   `upsert_own_member_entry` 要求本机已自视成员）。

为何精确有效：预录/转发类记录（管理员双写产物、他人中继）的 vv 只含
他人分量，条件 3 不命中 → 不误标；legacy 回退路径同样成立（legacy
join 下 C 经快照合入 bump 本机分量，whole 记录携带 C 分量）。已知保守
边界：invitee 换设备（peerId 漂移）且新端点尚未被本地知晓时不触发——
pending 停留，由第一层补投通道与端点刷新后收敛兜底（不误标优先）。

**联动修正**：终态不重置语义不变——前提收紧后 declined 回执不再被
误标记录挡在门外（误标场景消除，无需动幂等规则）。

### 10.3 协议三处落笔（org-join §6/§7、org-claim、org-pull）

两项裁决均不动线形：对账收紧是纯入站触发逻辑；stub ts=0 是本地 pmeta
语义。建议级一处：org-join §6 可注记「join 自举占位记录 pmeta.ts=0
（任何裁决皆输）」一句，随协议守护会签一并落笔；org-claim（退役标注）
与 org-pull（注记）按评审建议 3 走既有会签流程，内容不受本裁决影响。

### 10.4 实现注记（org-p2-rulings-review 会签回写）

- §10.1 落地时评审发现并修复一处非原子窗口：stub 版本化落库与 raw 补写
  ts=0 之间原不持锁，入站合入可穿插造成 pmeta 回盖/vv 回退（F8 类病灶）
  ——修复为 stub 段落整段持 io_lock（锁序 Mutex<Kernel> → io_lock 不变）。
  裁决语义不变，实现形态以评审修复为准；
- §10.2 的保守边界经评审核实**比裁决字面更窄**（从严方向）：条目内容
  自带写入设备的 nodeInfo（`upsert_own_member_entry` 恒写本机端点）且
  合入先于判定（fresh 重读），故「X 在设备 A 写、本地只知端点 B」的
  漏标场景实际不发生——判定时的端点集已含写入设备；残余漏标仅剩
  「端点内容缺失的异常条目」，由第一层补投 + 端点刷新收敛兜底，非永失。
  另注：两挂点统一传**本次合入记录**的 vv（非合并落库结果——合并结果
  会混入本地分量，裁决要点已按此实现）。

## 11. P4 时机裁决（2026-09，三选一）

**裁决：B——P4 只做准备、默认保留入站接收，待发版后一个观察周期再执行
清除。** 不选 A、不选 C 的理由：

1. **flag-day 立场管互操作，管不了回滚安全网**。F2/F7 的 flag-day 针对
   「新旧节点互操作」（无公网存量节点，成立）；P4 删的是另一类东西——
   legacy 入站 handler 是 P3（出站停发）翻车时的**唯一数据恢复通道**，
   也是观察期内回退版本的完整兜底。P3 联调全绿证明的是「新链路工作」，
   不证明「旧链路可以不存在」——两者之间的窗口正是 P4 要留的；
2. **门禁的字面目的不能绕过**。§4 门禁「双写稳定一个发版周期」防的是
   分拆语义的慢变量缺陷（迁移半态、GC、墓碑传播）——未发版意味着该
   观察从未真实发生。「全部做完」对本项的正确形态 = **准备完毕、触发
   条件明确、执行是机械动作**，而不是把不可逆点压在零观察期上；
3. **成本不对称**：出站已停 → 入站休眠无流量，保留成本≈零（死代码
   路径 + 少量测试维护）；删除收益是代码卫生。不可逆动作应在安全需求
   消失后做，不该为账面收口提前。

**B 的具体形态（本次做掉的「准备」）**：

- 休眠面集中开关/常量（单一出处，便于回滚与最终删除）；
- **删除清单冻结**（文件级，见下表——执行时不重新盘点）；
- 休眠路径测试保持绿（防腐坏直至删除）；
- 触发条件写明：**首个发版 + 一个观察周期无 P1/P2/P3 归因缺陷** →
  一次性 PR 按清单删除。

**P2 遗留挂账归属**：

| 挂账 | 归属 | 理由 |
| --- | --- | --- |
| 多设备擦除账号级传播（`wipe_org_local` 自设备擦除完备性） | **P4 门禁检查项** | 删 legacy 前必须确认 wipe 传播不依赖 legacy 通道（条目/whole 的 pdsync 墓碑驱动已覆盖，执行时补验证用例钉住） |
| claim 残留函数删除（`sign_node_info_claim`/`NodeInfoClaim`） | **P4 删除清单** | legacy 回退路径在用（开关回退需要），开关存在期间不可删 |
| `handle_pull_list_request` 空壳 plumbing 清理 | **P4 删除清单** | pull 服务面随入站清除一并删 |

**P4 删除清单（冻结）**：legacy 入站 handler（org-share/org-pull 系）、
`handle_pull_list_request`/`handle_pull_org_request` 服务面、sync-state
记账面（`org/sync_state.rs`，K 口径切换后的残余）、pluginDocs 应用面
（`apply_plugin_doc_sync_items` 调用链）与 `doc:plugin:` 迁移器、claim
函数族（上表第二行）、能力探测回退分支。执行前置：上表第一行的验证
用例绿。
