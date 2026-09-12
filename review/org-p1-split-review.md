# 阶段四A·P1（per-member 分拆双写+读切）— 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：P1-a 双写 + P1-b 读切装配视图（`code/` 工作区最新未提交
> 部分；前轮批次已入库）。
> 设计依据：[org-member-split-and-legacy-retirement](../architecture/sync/org-member-split-and-legacy-retirement.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-batch3-review](org-batch3-review.md) 等八轮。

## 1. 评审范围

- `org/types/normalize.rs`：`ORG_MEMBER_PREFIX` / `org_member_key`；
  `sync/orgsync/builtin.rs`（org:structure 键域扩行）、`sync/versioned.rs`
  （org:member: 纳管 + 作用域解析 → org:structure@v1）。
- `org/meta_merge.rs::merge_member_record`（成员级合并，含开发自述的秩
  比较绑定修复）；`org/service/atomic.rs` 双写；`org/service/mod.rs`
  READ_ASSEMBLED 开关 + `assemble_members` +
  `project_member_entries_from_whole` + `migrate_org_members_split`；
  `org/service/create.rs`（create/delete 双写对称）。
- 入站分流与投影：`inbound_dm/orgsync/data.rs`（org:member 分支 +
  whole 合入就地投影）、`host/mod.rs`（legacy org-share）、
  `org_sync/pull.rs`（legacy pull）；`login.rs` unlock 挂迁移。
- 测试：`unit_org/service/split.rs`、`kernel_orgsync_inbound/member_split.rs`
  等。
- 规格：`org-orgsync.md` §20.2.3 键域行已落笔（标注待协议守护会签）。

## 2. 检查项与结果

### 2.1 双写一致性与旁路普查

- 原子段双写：whole + 变更/新增条目 put + 移除条目 delete，同一 batch
  （版本化句柄逐键记账、删除自动墓碑 + org 域 dlog）——单测逐字段
  等价断言 + 无泄漏键断言钉住。✅
- 生产写入口全覆盖：全部 org:meta 变更经 F8 的 `update_record_atomic`
  （双写在其中）；create/delete 已补对称双写；**raw 直写旁路**核实——
  仅剩「新组织快路径」（inbound 快照合入本地无记录时 save_record raw）
  与测试；而三个 inbound 挂点在合入后都做就地投影（orgsync / legacy
  share / legacy pull），新组织快路径紧随其后被投影补齐——无分叉窗口
  残留。✅
- 三路合并路径的条目 diff 以 base（变更前本地）为基准：外部新增成员
  随合并结果写条目并记本机分量——与迁移「等价不同 vv 判 Concurrent
  收敛」同型，设计 §2.4/§8 已裁决接受。✅

### 2.2 墓碑排除（assemble_members）

- 值删除后 scan 扫不到的漏洞已修：另扫 `pmeta:org:member:{orgId}:` 前缀
  收墓碑 rootId 集合，whole 同名成员一并排除；活条目带墓碑 pmeta 的
  异常态采信活条目（注释写明口径）；墓碑 rootId 集合解析与键形核对
  一致。✅（单测逐项钉住：覆盖/保留/排除/回滚。）
- 性能观察：每次装配 = 条目前缀扫描 + 墓碑 pmeta 前缀扫描 + 逐条目
  pmeta 点查。sled 前缀扫描在组织规模键量下廉价，`get_record` 热路径
  可接受；若未来 profile 出热点，可按「无条目快速路径」前置 tomb 扫描
  结果缓存优化——记观察项。

### 2.3 投影口径

- 「内容相同跳过 / 条目 vv 严格领先（Local）跳过 / 其余覆盖」——P1 阶段
  条目仅由双写/迁移/投影产生（内容均与 whole 同源），并发取 whole 侧
  安全；**挂账写明**：成员自写条目（P2）引入后需重审本口径（代码注释
  已标注，设计 §2.2/§6 挂账对齐）。✅
- 投影用**装配后**的 members 输入（org:meta 合入点重读 get_record
  最新视图）——远端直投条目内容相同即幂等跳过，不会被 whole 回盖；
  pmeta 复制 whole 远端 vv（无本机分量，防回声），集成测试逐条钉住。✅

### 2.4 迁移

- 幂等（已存在跳过）+ 半态扫尾（下轮补齐）+ 不动 org:meta members 段，
  单测三项钉住；版本化句柄本机 bump 的「等价不同 vv 一次性写放大」
  属设计已裁决接受项；unlock 挂接失败仅记录日志、下轮 unlock 重试
  （幂等）。✅

### 2.5 混跑

- 旧端 whole 到达的就地投影：远端语义（无本机分量）有断言
  （`meta.vv.get("node-b") == None`）；B3 白名单经 org:structure 键域放行
  org:member 键；墓碑走通用 LWW + org 域 dlog 接力（个人域 dlog 不污染，
  测试断言）。✅

### 2.6 merge_member_record 秩比较修复

- 核实当前实现方向正确：`existing_rank >= incoming_rank` →
  (existing=high)，且秩与内容同侧绑定（调用点 local_rank = 本地 pmeta.ts
  + 本地内容字节、remote_rank = 远端 meta.ts + 线形字节）；线形字节与
  结构体序列化在双端逐字节一致（serde 字段序固定 + preserve_order），
  方向无关性有逐字节断言。✅

### 2.7 规范

- login.rs（726 行）/ host/mod.rs（815 行）均超 650 硬线——**均为存量
  超限**（本批 +9/+13 行非成因）。裁决文档未要求本批顺手拆；登记为
  建议（随下次触碰或卫生专项拆分，参考 host_env/orgsync 两例的拆分
  手法已由 batch2 验证）。

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **split.rs 全局开关测试的并行竞态**：`READ_ASSEMBLY` 为进程级
   AtomicBool，`read_switch_rolls_back_to_whole` 的翻转窗口可击穿并行
   运行的 `assembled_view_overrides_whole_and_excludes_tombstones` 的装配
   断言（同一测试二进制内，间歇失败温床——本项目 F6/F8 皆由此类起）。
   → 修复：加 `ASSEMBLY_LOCK` 静态 Mutex，两个装配发散用例互斥；
   注释同步改写。
2. **member_split.rs 死代码**：`remote_entry.nickname = None`（注释自述
   「防未用告警」的占位变异）——变量本就被借用使用，占位无谓且误导。
   → 已删除并把 `mut` 一并去掉。

### 建议（不阻塞）

1. login.rs / host/mod.rs 超 650 硬线（存量）——登记拆分挂账。
2. assemble_members 双扫描的潜在热点——观察项（见 §2.2）。
3. 规格 §20.2.3 键域行待协议守护会签（前轮 batch3 的 invitations 会签
   已落 `org-invitations-cosign.md`，本项同流程追踪）。
4. 存量 flaky 用例观察中。

## 4. 验证

- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1222 passed /
  0 failed**（前轮 1211 + 本批新增 11 用例：split.rs 4 + member_split.rs 3
  + meta_merge 2 + atomic 1 + orgsync/tests 1；分桶自报 lib 521 /
  kernel_orgsync_inbound 49 / unit_org 172 与本跑一致）。
- 评审修复后单跑：unit_org 172 绿、member_split 3 绿、全量 1 次全绿。

## 5. 结论

**修复后通过**（两处必须修为测试卫生级，已直接修复）。双写一致性经
生产旁路普查无漏网；墓碑排除的「值删后另扫 pmeta」修正核实正确；
投影口径在 P1 语义下安全且 P2 重审挂账写明；迁移幂等/扫尾/失败面闭合；
混跑投影远端语义有断言；秩比较修复方向正确且方向无关性有逐字节断言。
P2（通道迁移）与 P3/P4 门禁按设计 §4 推进，本评审不覆盖。
