# org 后续项阶段二批（代码卫生）— 评审记录

> 评审日期：2026-09-02 ｜ 评审角色：代码评审
> 被评审改动：阶段二·代码卫生批（`code/` 工作区最新未提交部分）——
> 两个超限文件拆分、overview 记账切 orgsync 平面、wm/seen 键清理、
> 两项普查结论。
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [org-batch1-review](org-batch1-review.md) 等五轮。

## 1. 评审范围

- 拆分：`plugin/host_env.rs`（1607 行）→ `host_env/{mod,docs,data,sys,misc}.rs`；
  `kernel/inbound_dm/orgsync.rs`（1815 行）→ `orgsync/{mod,data,acl,tests}.rs`。
- overview 记账：`org/sync_state.rs::note_orgsync_activity` + orgsync 三入站点
  反哺；`org/replica.rs` TODO 改写。
- wm 键清理：`orgsync/dlog.rs::org_dlog_remove_member_marks` +
  `members.rs::remove_member_mutate` 挂接。
- 普查结论抽查：`_pdsync` raw 调用点、worker 裸写 org:meta。

## 2. 检查项与结果

### 2.1 拆分纯移动验证（逐行对照）

方法：`git show HEAD:` 取拆分前全文，与拆分后全部新文件做**排序多重集
行比对**（归一化：去空行/注释/use 行/前导空白），差异逐条人工裁决。

- **host_env**：旧侧独有 70 行 / 新侧独有 37 行，全部落在三类——
  31 个 `fn` 签名 ↔ `pub(super) fn` 配对（跨模块可见性的最小提升，
  仅在 host_env 模块内可见）、use 语句续行重排、mod 声明 + impl 包裹行。
  **零语义行差异，纯移动成立**。拆后各文件 197–508 行，达标。✅
- **inbound_dm/orgsync**：旧侧 9 行 / 新侧 16 行差异——可见性调整
  （`ACL_TS_WINDOW_MS`/`apply_acl_record_verified` 升 pub(super) 供
  子模块互见）、`super::` 路径加深、`mod` 声明，外加本批语义新增
  （`note_orgsync_activity` ×3 调用点——见 §2.2）。**纯移动 + 本批
  语义项，无夹带**。拆后 126–461 行达标；`tests.rs` 886 行超 800 测试
  软线（见 §3 建议 2）。✅
- 可见性面：hello/need 维持 pub(super)；`handle_orgsync_data` 在 data.rs
  为 pub(crate)——初判偏宽并尝试收窄为 pub(super)，**触发 E0364**
  （mod.rs 的 `pub(super) use` 再导出要求原项在目标层级可见）——开发的
  写法是必要的，评审回退并补注释说明理由（§3 必须修 2 的反面教材：
  已验证不属违规）。

### 2.2 overview 记账切 orgsync 平面

- `note_orgsync_activity` 落键 `p2p:org-sync-state:acct:{rootId}:{orgId}`——
  `p2p:` 前缀非 pdsync category 非 orgsync 受管，本地键不进同步流量，
  无回声面 ✅；幂等覆盖语义与注释一致。
- 三个调用点（hello/need/data handler 尾部）均在 from ∈ 成员表 + 验签
  成功路径之后；data 的 B3 白名单/acl 拒绝等早退路径不触达。✅
- `let _ =` 吞写错误：记账类best-effort口径与模块既有做法一致
  （doc 注释已述幂等语义）。可接受。
- replica.rs TODO 改写准确描述了新口径（活动反哺 + K 口径未动）。✅
- 测试 `orgsync_hello_feeds_sync_state_overview` 钉住反哺 + overview
  everSynced 口径联动。✅

### 2.3 wm/seen 键清理

- 键形核对：`dlog:org:{orgId}:{name}@v{version}:{wm|seen}:{rootId}:{peerId}`
  与 `org_dlog_wm_key`/`org_dlog_seen_key` 构造逐字一致；name 含 `:` 故
  从右解析正确（peerId/rootId/标记段均无冒号）。✅
- 作用域：按 org 前缀扫、只清目标 rootId——旁成员/旁 org 不受影响
  （测试钉住：X 两设备两集合清 3、Y 与 org_02 的 X 保留、幂等再清为 0）。✅
- 挂接点在 `remove_member_mutate`（原子段内）的 retain 成功之后；清理失败
  仅 WARN 不阻断移除——与「残留仅积累噪音」的定性一致。✅

### 2.4 普查结论抽查

- **friend 系 7 个 raw 点不修**：抽查 `upsert_friend_pdsync`
  （`contact/service/mod.rs:147`——函数体裸 `storage.put`，raw 句柄上确实
  沉默无记账）及其入站调用点（`merge_friend_record` 等）。结论**站得住**：
  `ct:friend` 虽为 pdsync category，但入站朋友记录的传播走 contact-sync
  快照（LWW by updatedAt）通道（代码注释多处明示），pdsync 折叠缺 pmeta
  只是「不参与」而非腐蚀（collect 只扫 pmeta，无错乱）；这与 F7 邀请记录
  的差异在于邀请记录缺 pmeta 会被 orgsync **无条件采纳远端**（折叠失明
  实证），friend 域无该通道。⚠️ 但 `upsert_friend_pdsync` 的注释未补
  F7 同款陷阱警示——已由评审补写（§3 必须修 3）。
- **worker 裸写 org:meta**：与 F8 轮评审的普查互证——pull 快照应用 /
  claim 回填 / recovery 补齐均已过 `update_record_atomic`（持 io_lock），
  无漏网。✅

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **orgsync/mod.rs 头注过期**：拆分完成后仍保留「Z5 拆分挂账：本文件超
   650 行……暂不强行拆分」段落（与事实矛盾）。→ 已改写为目录形态说明。
2. （评审自纠）`handle_orgsync_data` 可见性收窄尝试触发 E0364——开发的
   pub(crate) 属必要，已回退并补注释钉住理由，防止后来者重蹈。
3. **`upsert_friend_pdsync` 缺命名陷阱警示**（规范 §2.3/一致性）：F7 给
   邀请记录两函数补了 raw 句柄警示，friend 系同型函数未补。→ 已补注释
   （含普查结论与「新 raw 调用点须重估」的门槛）。`remove_friend_pdsync`
   已有等价警示，不动。

### 建议（不阻塞，后续处理）

1. `orgsync/tests.rs` 886 行超 800 测试软线——可从 mod.rs 继续按场景
   拆（acl/数据合入/hello 各一文件），随下次触碰该文件时顺手做。
2. `note_orgsync_activity` 的 `let _ =` 吞错可加一行「写失败仅丢一次
   记账刷新」的注释（现有 doc 已述幂等，够用但可更明）。
3. 存量 flaky 用例（batch1 评审记录建议 4 移交的
   `member_online_write_denied_maps_access_denied`）本批未触碰，观察中。
4. 全仓 rustfmt 漂移专项依旧挂账（前轮已记）。

## 4. 验证

- 拆分纯移动：排序多重集行比对 + 全部差异行人工裁决（§2.1）。
- `CARGO_BUILD_JOBS=2 cargo test`（code/core 全量）：**1195 passed /
  0 failed**（与开发自报一致；含本批新增 sync-state 反哺、wm 清理两
  集成/单测用例）。
- 评审修改（头注、注释、可见性回退注释）均为注释级，最后一次全量跑
  在其后执行确认绿。

## 5. 结论

**修复后通过**（必须修均为注释/文档级，已直接修复）。两个拆分经逐行
对照确认零语义夹带、行数达标、可见性最小（pub(crate) 一处经实证为再
导出所需）；两项语义新增（sync-state 反哺、wm 清理）实现正确且有测试
钉住；两项普查结论抽查成立。
