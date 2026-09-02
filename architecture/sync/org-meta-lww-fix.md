# org:meta 成员表 whole-record LWW 丢更新修复设计（F1）

> 状态：**已实施**（2026-09 立项并落地，1173 测试全绿；实施中暴露的 §4
> 字段组并发期望矛盾经裁决按方案 A 收口，见 §4 裁决注记与 §6）。
>
> 来源：O2 联调验收 [testing/org-o2-acceptance](../../testing/org-o2-acceptance) §3 F1——
> 实测 B/C 背靠背 `publish_access_key` 互相覆盖，后写方把对方已可见的 accessKey
> 整份抹掉（场景内只能以「发布后等其余端可见再放下一个」严格串行规避）。

## 1. 问题精确描述

### 1.1 机制链（文件:行号）

1. `org:meta:{orgId}` 是 org:structure@v1 内建集合的 **whole 单记录**
   （`sync/orgsync/builtin.rs:64–70`，`BuiltinOrgCollection::Structure →
   MergeRule::Whole`）——组织结构全量（含 members 数组）一条记录；
2. 全部写路径都是**整份读-改-写**：`publish_access_key_impl`
   （`org/service/members_access.rs:52–101`）、角色任免/资料更新
   （`org/service/members.rs`、`settings.rs`）等，各自 bump 本机 vv 分量
   后整值落库；
3. orgsync 入站合入对 org:meta **无特殊合并**：`handle_orgsync_data`
   （`kernel/inbound_dm/orgsync.rs:455–460`）对非 acl 记录一律走
   `apply_personal_remote_no_dlog` 整值 LWW 覆盖；并发写 →
   `resolve_personal`（`sync/personal.rs:393–410`）判 Concurrent → ts 大者
   整值胜——**另一边的成员字段更新被静默丢弃**。

对照：legacy 快照平面早有成员级合并（`org/snapshot.rs:348–412`
`merge_organization_sync_snapshot` 按 rootId 合 members），且对 accessKey
有保守守卫（`snapshot.rs:399–402`：已有 Some 不采用 incoming）。**orgsync
平面没有对应物**——这是双线并存期的合入语义不对称。

### 1.2 影响面

- O4 accessKey 分发：两名成员先后发布，先发布者的密钥被覆盖回 None →
  其 orgkey-deliver 验签锚（成员表 accessKey）丢失，密钥投递静默失败；
- 多端并发改成员资料（nickname/avatar/signature 等仅本人可改字段）；
- 管理员并发任免角色（role 字段）；
- nodeInfo 端点集聚合（O1 端点化的回填同样读-改-写整份记录）。

注意 **apply 侧合并必须连带合并 vv**：若合并出的值与原远端值不同却落远端
meta，本地 vv 声称「已见远端版」而内容不同，对端折叠判 Equal 后永不调和
（值/vv 脱节）。正确做法 = 合并值 + `merge_version_vectors` 后的合并 vv，
使合并结果在 vv 上**支配**两个输入——两侧各自重算同一确定性合并，收敛到
同一 (值, vv) 不动点（幂等：合并结果 vv ⊇ 任一输入，再遇输入判 Local/Equal
跳过）。

## 2. 修复设计：orgsync 面 org:meta 结构化合并（LWW-map 语义）

### 2.1 核心：确定性、可交换、幂等的成员级合并函数

新增纯函数（建议 `org/snapshot.rs` 或新 `org/meta_merge.rs`）：

```rust
/// orgsync 面 org:meta 并发合入的结构化合并：members 按 rootId 取并集，
/// 逐成员分字段组按「记录秩」选取；accessKey 写一次保留。确定性
/// （与 local/remote 方向无关）、幂等。
pub fn merge_org_meta_record(
    existing: &OrganizationRecord,
    incoming: &OrganizationRecord,
) -> OrganizationRecord
```

**记录秩**（两侧版本的全序，与方向无关）：`(updated_at, 记录 canonical 字节)`
字典序——大者秩高。同 updated_at 时以字节序兜底，保证两端各自计算结果一致。

合并规则：

- **members 并集**：按 rootId 合并，输出经 `sort_members` 归一排序
  （`org/types/member.rs:344`），消除方向性顺序差异；仅一侧存在的成员
  原样保留；
- **逐成员分字段组**（成员同时存在于两侧时）：
  - `accessKey`：**写一次语义**——任一侧 Some 即采用（两侧 Some 且相同
    任取；不同属异常——派生确定性下不应发生，按记录秩选取 + WARN 日志）。
    与 legacy 守卫（snapshot.rs:399–402）同口径，依据 = accessKey 由
    `org-access:{orgId}` 域从 seed 确定性派生，同账号恒同值，合法变更
    不存在「两个不同真值」；
  - **nodeInfo 端点集**：按 deviceUid 取并集（端点聚合语义，O1 既定；
    墓碑端点按既有端点化规则处理）；
  - **管理员字段组**（`role`/`joinedAt`/`addedBy`）：取秩高一侧的；
  - **本人字段组**（`nickname`/`avatar`/`signature`/`gender`/`region`/
    `usePersonalIdentity`）：取秩高一侧的——并发改同一成员的本人字段
    只有「同账号多设备」一种正当场景，秩高者≈后写者，语义近似 LWW；
  - `extra` 动态键：并集（冲突键取秩高一侧的值）；
- **summary 字段**（name/description/avatar/createdBy 等）：取秩高一侧
  （管理员低频写，竞争罕见）；
- `updated_at = max(两侧)`；`sync`/事务段按既有 rebuild 口径处理
  （实施细节：合并仅作用于数据段，sync 段不落对端值——对齐现有
  合入对 sync 字段的处理，以代码现状为准）。

### 2.2 合入点接线

`handle_orgsync_data` 对 `org:meta:{orgId}` 键（org:structure whole 记录）
分流：

- `compare_version_vectors` = **Remote** → 维持现状整值覆盖（快路径，
  远端严格领先无信息可丢）；
- **Local / Equal** → 维持现状不写；
- **Concurrent** → 调 `merge_org_meta_record` 得合并值，落库 =
  batch[ put 合并值, put pmeta{ vv: merge_version_vectors(local, remote),
  ts: max(ts), node_id: None } ]（经 raw 句柄，不触发本地记账——合并是
  合入语义，不是本地写）。

legacy 快照平面不动（已有成员级合并）；两平面合并规则在 accessKey/成员
并集上同口径，残余差异（本人字段组的选取粒度）随 legacy 退役自然消失。

### 2.3 协议与兼容性

- **线形零变化**：线上仍传整份记录；变化只在接收方合入规则；
- 规格注记：`wiki/protocol/org/org-orgsync.md` §20.2.3 表中
  org:structure 的 `whole` 语义补一句「并发合入做成员级结构化合并
  （本文/设计文档链接）」——注释级，需协议守护确认；
- **新旧混跑**：新端合并、旧端整值 LWW——并发窗口内旧端仍可能丢
  更新（缺陷留在旧端，升级即愈）；新端收的合并结果对旧端是普通
  整值记录，旧端按 LWW 采纳/跳过均安全；合并值 vv 支配双输入，
  不会在混跑中引入回环；
- 当前 O1–O4 均未发版（工作区改动），无公网存量节点，切换窗口宽松。

## 3. 改动文件清单（预估）

| 文件 | 改动 | 分级 |
| --- | --- | --- |
| `code/core/src/org/snapshot.rs`（或新 `org/meta_merge.rs`） | 新增 `merge_org_meta_record` 纯函数 | **必须** |
| `code/core/src/kernel/inbound_dm/orgsync.rs` | `handle_orgsync_data` 对 org:meta 键分流：Concurrent 走结构化合并 + 合并 vv 落库 | **必须** |
| `code/core/tests/kernel_orgsync_inbound/`（tombstone.rs 旁新增用例或新文件） | 并发合并收敛测试 | **必须** |
| `wiki/protocol/org/org-orgsync.md` | §20.2.3 whole 语义注记一句 | **本次一并** |
| `code/core/src/org/replica.rs:229` 等 overview 记账 | 不在范围（独立挂账） | 后续 |

## 4. 测试方案

- **靶心回归**（联调实测序列的单测化）：A、B 各自本地
  `publish_access_key`（互不知情）→ orgsync 交换 → 断言两端 members 均含
  双方 accessKey、折叠 vv 收敛一致、再交换判 Equal（不动点）；
- **不动点/幂等**：合并结果与任一输入再做合并 = 自身（值与 vv 均不变）；
- **方向无关性**：merge(local=A, remote=B) == merge(local=B, remote=A)
  （含 updated_at 相等时字节序兜底）；
- **字段组**：同成员并发字段组变更按记录秩存活一侧——管理员改 X.role
  与 X 本人改 nickname 并发时，**秩高一侧的对应字段组生效，另一侧该组
  丢失**（如 admin 侧秩高：role 保留、nickname 丢失）。两侧 accessKey
  不同（构造异常态）→ 确定性选取 + WARN；
  > **裁决注记（2026-09，实施后回写）**：本条目原为「两变更都保留」，
  > 与 §2.1 记录秩语义矛盾——记录秩是整份 whole 记录的属性，同成员
  > 并发非并集字段变更在记录秩下只能存活一侧。裁决采**方案 A**：
  > 维持 §2.1 语义与已落地实现（测试钉住实际行为），此处修正文字、
  > 承认字段组级并发丢一侧为**已知残余**。理由：org:meta 的典型并发
  > 形态是 accessKey 发布/成员加入这类**跨成员并集字段**（已由 members
  > 并集 + accessKey 写一次守卫收敛），同成员字段组并发概率低且字段
  > 可重编辑；真解（per-member 记录分拆，§6 第 4 条）改动面大，而
  > legacy 平面本就挂账退役，分拆留待退役时一并评估，不提前立项。
- **快路径不回归**：Remote 整值覆盖、Local/Equal 不写（既有
  kernel_orgsync_inbound 用例护航）；
- 更新：若既有用例断言「并发时 ts 大者整值胜」针对 org:meta，按新语义
  修正（实施时以回归为准）；
- 联调：O2 验收场景 `scenario_org_orgq.py` 去掉「串行发布 accessKey」
  规避编排，背靠背发布直连验证（复跑方法见验收记录 §4）。

## 5. 风险

- 合并函数必须**严格确定性**——任何依赖遍历顺序/哈希序的选取都会
  造成两端合并结果不同、永久互推（风暴）；实施时对 members/extra 的
  输出顺序显式归一（sort + BTreeMap 语义）；
- 本人字段组按记录秩整组选取：同账号并发改 nickname 与 avatar 分属
  两侧时丢一个字段（近似 LWW 的已知残余，见 §6 后续项）；
- accessKey 写一次语义依赖「派生确定性」前提——若未来引入主动轮换，
  须同步放开该守卫（届时以带 bind_sig 时间窗的验签替换）；

## 6. 分级

**本次必须做**：

1. `merge_org_meta_record` + `handle_orgsync_data` 分流接线（§2）；
2. 靶心回归 + 不动点/方向无关性测试（§4）；
3. org:structure whole 语义的规格注记（§2.3）。

**可后续做**：

4. members 段分拆为 per-member 记录（`org:member:{orgId}:{rootId}`，
   lww-record）——彻底消除 whole-record LWW 类冲突（含 §4 裁决注记承认的
   字段组级并发丢一侧残余）；动键域/读路径装配，与 legacy org:meta
   双写/materialize 并存期设计成本较高。**2026-09 裁决（方案 A）**：
   不提前立项，维持「后续」，留待 legacy 平面退役时一并评估；
5. 本人字段组的字段级（非字段组级）选取粒度；
6. legacy 快照平面与 orgsync 平面合并规则的完全对齐（随旧通道退役
   自然收口）。
