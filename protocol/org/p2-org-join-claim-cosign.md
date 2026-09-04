# 阶段四A·P2（join 通道迁移 + claim 退役 + org-member-removed）— 协议守护会签记录

> 会签日期：2026-09-02 ｜ 角色：协议守护
> 会签对象：[org-join](org-join) §6（orgsync 收敛等待编排）与 §7
> （`org-member-removed` dm kind 新增）、[org-claim](org-claim) 末注
> （claim 应用面退役）、[org-pull](org-pull) §9.2（防伪注记退役口径）
> 依据文档：[org-member-split-and-legacy-retirement](../../architecture/sync/org-member-split-and-legacy-retirement)
> §4 P2（L1 join / L2 claim / L3 移除通知）
> 结论：**修订后通过**（三处落笔主体准确；p2p-dm 新 kind 登记与多处
> 残留表述由本会签补齐，见 §3）

## 1. 逐点核对（规格 vs 实现）

### 1.1 org-join §6：orgsync 收敛等待编排

| 规格声明 | 实现核对（`kernel/org_join_ops.rs`） | 结论 |
| --- | --- | --- |
| 本地无记录时自举 stub：members = [inviter(Admin), 本人(Member, 含本机端点)]；`updatedAt = 0` 全字段秩低 | :185-227（stub 构造逐字段一致；updated_at=0；版本化句柄落库 + 双写初始条目 + 内建集合声明） | ✅ |
| 立即向邀请人发 orgsync-hello（本机 vv 空 ⟹ 回推全量） | :164-165 + dm_direct 投递；发送失败不中断 | ✅ |
| 有界轮询「真实到达」（`updatedAt > 0` 排除 stub 自命中） | :275-279（40 × 250ms = 10s 上限；`updated_at > 0 && find_member` 双条件） | ✅ |
| 到达后成员自写条目 `org:member:{orgId}:{self}`（claim 通道由此退役） | :168-169 + 到达后条目写（与 P1 会签口径自洽） | ✅ |
| 轮询超时/非成员统一报既有文案（`check_join` 落库确认不变） | :171-172、:152 | ✅ |
| legacy pull 编排保留为开关回退（`set_join_via_orgsync(false)`），P3 删除 | :22-30、:140-148、:301-304（legacy 路径原样保留，含 claim 捎带） | ✅ |

### 1.2 org-join §7：`org-member-removed` dm kind

| 规格声明 | 实现核对 | 结论 |
| --- | --- | --- |
| kind 字符串 `org-member-removed` | `dm_envelope.rs:69` `KIND_ORG_MEMBER_REMOVED`；入站分发 `inbound_dm.rs:782-784` | ✅ |
| body 线形 `{orgId, targetPeerIds}`；targetPeerIds 为发送侧补投寻址快照、收端不消费 | 发送侧 `org_join_ops.rs:42-99`（逐端点退避重试、全失败入 org 域 pending 队列 `org:dm:pending:`）；flush 反查 `dm_delivery/flush.rs:58-88`（按快照匹配连接事件）；收端 handler 只读 `orgId`（org_invite.rs:266-272） | ✅ |
| 收端校验：admin 闸（伪造回 `rejected` 不擦）；本地无记录幂等通过 | org_invite.rs:274-285（`get_record` 装配视图查 admin；无记录跳过校验直走擦除——幂等） | ✅ |
| 收端动作：本地擦除（whole + 全部 org:member: 条目值与 pmeta + orgq 现场）+ OrgRemoved（`{"orgId"}`） | org_invite.rs:286-290 → `wipe_org_local`（org/service/member_entries.rs:62-70+，注释确认含 pmeta 裸删与 orgq_wipe 语义） | ✅ |
| 兜底：通知丢失时墓碑 + whole 双写经 orgsync 收敛；legacy pull `removed` 分支（P3 前存活）同口径擦除 | member_entries.rs:56-60 注释确认 legacy 分支持版本化句柄同口径 | ✅ |

**规格补齐一处**：§7 收端校验原漏「拉黑回 `blocked`」与「`orgId` 缺失/非字符串
回 `invalid-body`」两条入站分支（org_invite.rs:263-272 实现先行）——已补入。

### 1.3 org-claim 末注 / org-pull §9.2（claim 退役口径）

- 「pull-list/pull-org 不再捎带 claim、收端不再验签落库（§5.4 停用）」：
  响应侧 `org/pull.rs:127-131`（不再应用 claim，第二返回元恒空）+
  `host/mod.rs:337-339`；请求侧 `kernel/org_sync/pull.rs:79-80/:209-210`
  （反熵 pull 两帧均 `None` 不捎带）——一致 ✅；
- 「legacy join 回退开关路径会继续携带」：`org_join_ops.rs:314-346`（legacy
  路径自签并捎带）✅；「自设备验明读验签不落库」：`pull.rs:79-109`
  `is_authenticated_self_request` ✅；
- org-pull §9.2 防伪注记（自报 peerId 无密码学绑定、claim 退役后
  端点收敛走成员自写条目 + orgsync）与实现口径一致 ✅。

## 2. 信封线形与 golden vectors

- dm 信封外层线形（§19.1：kind/from/to/ts/body/pubKey/sig + 签名载荷固定
  键序）零变化——新增的是一个 kind 取值；`spec/vectors/dm_envelope.json`
  不受影响（向量钉签名/线形规则，不枚举 kind）；
- orgsync 三信封线形不变（join 编排复用既有 hello/data，无新字段）；
- claim 线形与验签规则保留在案（org-claim §5 未删节）——回退路径与自设备
  验明仍引用，字节级定义持续有效。

## 3. 连带修订（本会签直接落笔）

1. **p2p-dm.md 新 kind 登记**（此前缺漏——dm 信封规格是 kind 的字节级权威）：
   §19 首部用途枚举与内容类清单、§19.1 kind 枚举串、§19.2 各 kind 表
   均补 `org-member-removed`；限流归类 = **计入限流**（内容类同档——实现
   `p2p/direct/dm.rs:65-89` 豁免清单不含该 kind），附老版本盲区
   （`unknown-kind` + orgsync 收敛兜底）；
2. **p2p-org-sync.md §9.2**：「nodeInfoClaim 处理顺序」一段为退役前行为
   （claim 落库 bump），补退役口径注记（收端不落库、请求侧默认不捎带、
   字段仅供自设备验明）；
3. **org-record.md §3.2**：「可后续经 nodeInfoClaim 回填」→ 改为成员自写
   `org:member:` 条目口径（P2 起）；
4. **p2p-netstack.md** 两处（反熵拉取、登录引导）：「org-pull 捎带自签
   nodeInfoClaim」→ P2 起不再捎带（仅 legacy join 回退路径携带）；
5. **overview.md / protocol/README.md** 的 org 区描述：「nodeInfoClaim
   签发/校验/应用」→「签发/校验（应用面 P2 已退役，规格在案）」；
6. 三处「待协议守护会签」标注清除，替换为会签指向。

## 4. 漂移登记（备查，不阻塞）

1. **`kernel/mod.rs:205` 注释**：`signing_key_shared` 的用途说明仍写
   「org-sync worker 自签 nodeInfoClaim 用」——P2 后 worker 不再自签
   （仅 legacy join 路径用）；纯注释残留，提请执行开发顺手清理。
2. **org-pull §6（org-pull.md:6-8）**：`reconcileFromPeer` 描述仍含
   「可选 nodeInfoClaim」——字段可选本身仍真（legacy 路径携带），
   措辞可留；若 P3 出站停发落地，该节随 legacy 章节一并标退役。

## 5. 会签结论

**修订后通过**：三处落笔与实现逐点一致（§1）；§7 收端校验补两条入站
分支、p2p-dm 完成新 kind 登记、四处残留表述按退役口径回写（§3）；
信封线形与既有 golden vectors 零影响（§2）。
