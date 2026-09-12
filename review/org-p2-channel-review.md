# 阶段四A·P2 通道迁移 — 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：P2（`code/` 工作区未提交部分 = P1 + P2 叠加；P1 部分以
> [org-p1-split-review](org-p1-split-review.md) 为准，本轮只评增量）——
> join 主通道迁移（orgsync 收敛等待）、claim 退役、org-member-removed
> 通知、F4 legacy 挂点挪净、投影口径重审、org_ops 三文件拆分。
> 设计依据：[org-member-split-and-legacy-retirement](../architecture/sync/org-member-split-and-legacy-retirement.md) §P2 ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/）

## 1. 评审范围

- 新文件：`kernel/org_join_ops.rs`（accept_invite_via_orgsync + legacy 回退
  + notify_org_member_removed）、`kernel/org_invite_ops.rs`（拆分）、
  `org/service/member_entries.rs`（upsert_own_member_entry + wipe_org_local）。
- 改动：`org_sync/orgsync_hello.rs`（hello 触发点兼任自写刷新 +
  only_org 过滤）、`org_sync/push.rs`（写入后即时踢 hello）、
  `org_sync/pull.rs`（claim 摘除 + Removed 分支改 wipe_org_local）、
  `org/pull.rs`（claim 处理摘除）、`dm_envelope.rs`（新 kind）、
  `dm_delivery/flush.rs`（targetPeerIds 反查）、`inbound_dm/org_invite.rs`
  （handle_org_member_removed）、`org/service/mod.rs`（投影 Concurrent 改
  条目级合并）、`org_ops.rs` 拆分。
- 测试：kernel_org（removed 通知两例）、kernel_invite、deliver.rs、
  member_split.rs（+评审新增 1 例）、unit_org/pull 等。

## 2. 检查项与结果

### 2.1 stub 自举安全性

- **合并路径**：stub（updated_at=0、members=[inviter,本人]）经版本化句柄
  落库（本机分量 bump）→ 与真实记录判 Concurrent → F1 结构化合并：
  summary 字段按记录秩（stub 秩 0 全输，真实记录全胜）；本人端点经成员
  并集 + nodeInfo 并集存活——设计意图成立。✅
- **外溢面**：invitees 的 hello 只发邀请人；混跑期他端 need 拉取可拉到
  stub whole——对端 F1 合并（stub 秩 0，summary 不污染；成员并集至多
  提前暴露「本人已加入」这一既成事实）——有界且自愈。✅
- **发现（建议 1）**：stub 经 pdsync 扩散到**同账号其他自设备**时，
  pdsync 的 Concurrent 裁决按 pmeta.ts（stub 的 ts = 当下）而非
  updated_at——若先加入的自设备的真实记录 ts 较旧，stub 可整值覆盖其
  whole（「updated_at=0 低秩」只对 F1 记录秩有效，对 pdsync ts 裁决
  无效）。窗口内该自设备的 summary 段退化（装配视图靠条目保住成员段），
  下轮 orgsync 自愈。建议：补注释说明该窗口，或 stub 写走 raw + 手工
  pmeta ts 回填为 0（消除 ts 优势）。

### 2.2 org-member-removed

- **入站校验**：装配视图 admin 判定——移除已合入/未合入两时序下 sender
  （admin）均在表内（被移除的是对方不是 sender），判定稳定；本地无记录
  → 幂等通过（重复通知/已擦除）；伪造面 = 需伪造 admin 身份 + 信封
  from 绑定验签，与既有信任模型同构。✅（kernel_org 两例：非 admin
  拒绝 / 擦除 + 幂等重复。）
- **出站**：移除前取端点快照寻址（注释写明原因）、逐端点退避、任一送达
  即止、全失败入 Org 域 pending；flush 反查走 body 内嵌 targetPeerIds
  快照（被移除者出表后成员表反查已失效——自承偏差，实现核实成立；
  收端不消费该字段，无线形语义变化）。✅
- **wipe_org_local**：范围 = whole + 条目（值+pmeta）+ orgq 现场，幂等 ✅。
  句柄差异：入站 raw（裸删）；legacy pull 版本化（条目先产墓碑再被紧随
  的 pmeta 裸删覆盖，org dlog 留噪条目但对端拒收无害、个人 dlog 经
  pdsync 驱动自设备条目擦除=所需）——原注释「不产墓碑/dlog 噪音」对
  版本化路径不准确，已由评审改写（§3-2）。

### 2.3 即时 hello 踢

- M8「hello 不拨号」守住：仅向 connected ∩ capable 端点发；按 org 过滤
  （only_org）；频率 = 组织写入频率（PushOrg 触发），与 tick hello 同源
  同量，无风暴放大。✅

### 2.4 claim 退役完整性

- 残留普查：`sign_node_info_claim`/NodeInfoClaim 在 pull.rs/org/pull.rs
  摘除干净（legacy join 回退路径保留使用——开关回退需要，注释标明）；
  worker 侧自写刷新挂 hello 触发点（端点无变化不写不 bump，无稳态
  噪音）✅；自设备验明路径（heal_self_friend_peer 等）不受影响。✅

### 2.5 F4 对账挂点

- legacy 快照挂点按 L5 挪净（orgsync 侧已有同款挂点）✅。
- **发现（必须修 1）**：P2 join 主链路只产 org:member 条目流量（成员
  自写条目），邀请人侧 org:meta 无合入事件——对账只挂 org:meta 分支在
  P2 下**永不触发**（回执丢失时 outbound 永久 pending，F4 第二层架空）。
  → 评审修复：orgsync data 的 org:member 分支（applied=true）补同款
  对账触发 + 新增集成用例
  `outbound_invite_reconciled_on_member_entry_arrival`（修复前红/修复后
  绿）。条目入站到达 = invitee 已接受（预录条目是本机双写产物，不经
  入站到达），语义成立。
- **上报架构师（建议 1）**：对账前提「invitee 在成员表 ⟹ 已接受」与
  预录模型（邀请前 org_add_member 预录，e2e join_org 即此形态）冲突——
  预录后任何 org:meta/条目合入都会把未应答的 pending 误标 accepted
  （终态不重置使后续 declined 回执被拒）。更紧的触发信号：invitee 自写
  条目携本人端点到达（预录条目无端点/非本人分量）——建议 P3 前裁决。

### 2.6 投影口径重审（P2）

- Concurrent 改 `merge_member_record` 条目级合并：秩绑定正确（entry_rank
  = 条目 pmeta.ts + 条目字节；whole_rank = whole ts + 成员值字节）、合并
  vv 支配双输入、node_id=None 远端语义；防御分支（无 pmeta/条目损坏）
  回退覆盖写。✅

### 2.7 org_ops 拆分纯移动性

- 排序多重集行比对（HEAD vs 三文件）：旧侧仅 6 行差异——claim 参数
  摘除（1 行，退役语义内）+ use 续行重排（3 行）+ `root_id.clone()` →
  `root_id`（2 行，借用收窄）；新侧差异 = 两个新函数（notify +
  accept_invite_via_orgsync/legacy 拆分体）。**纯移动 + 本批语义项，
  无夹带**；拆分后 447/349/432 行均达标。✅

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **F4 第二层在 P2 主链路永不触发**（见 §2.5）——orgsync data 的
   org:member 分支补对账挂点 + 新增集成用例钉住。
2. **wipe_org_local 注释失准**（版本化路径实际产墓碑/dlog 条目）——
   改写为句柄差异说明（含自设备擦除完备性挂账 P3/P4 指引）。
3. **测试卫生**：split.rs 全局开关用例加 `ASSEMBLY_LOCK` 互斥（防并行
   翻转窗口击穿——P1 轮同类修复的延续）；member_split.rs 删占位变异
   死代码。（注：此两项随 P1 评审修复，本批一并入库。）

### 建议（不阻塞）

1. stub 自举的 pdsync ts 覆盖窗口（§2.1）——补注释或 stub 写回填 ts=0；
   上报架构师裁决。
2. 对账前提与预录模型冲突（§2.5）——上报架构师，建议收紧触发信号为
   「invitee 自写条目到达」。
3. 协议三处落笔（org-join §6/§7、org-claim 退役标注、org-pull 注记）
   待协议守护会签——按既有会签流程追踪（batch3 的 invitations 已会签
   先例）。
4. 存量 flaky 用例与 rustfmt 专项：依旧挂账。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1229 passed /
  0 failed**（开发自报 1228 + 评审新增 1 用例；kernel_org 含 removed
  通知两例、member_split 4 例、unit_org/pull 适配全绿）。
- 评审新增用例修复前红（对账不触发）/修复后绿。

## 5. 结论

**修复后通过**。F4 对账挂点架空为本次唯一功能性硬伤，已修复并钉住；
stub 自举与对账前提两项语义观察上报架构师；其余（removed 通知链、
claim 退役、即时 hello、投影重审、拆分纯度）核实无误。P3（出站停发）
门禁条件不变。
