# O2 组织数据同步·双端/三端真实联调验收（2026-09-02，PASS）

> O2 阶段验收（[org-data-sync §8](../architecture/sync/org-data-sync.md)「双端/三端真实
> 联调」挂账的收口）。前置 blocker——org 域 vv per-key 计数「折叠失明」缺陷——已按
> [org-vv-fix](../architecture/sync/org-vv-fix.md) 修复，本次为解除后的联调验收。
>
> 结论：**通过**。靶心场景（受理删除后再写）双端/三端均收敛，修复前该序列会产生
> 序号碰撞导致新记录对复制组折叠失明（修复前负对照由单测级复现用例
> `core/tests/repro_org_fold.rs` 承担，本次联调未回退内核重跑旧代码）。
>
> **终验追记（2026-09-02 晚）**：F1/F2/F3 修复批次（评审
> [org-f123-review](../review/org-f123-review.md)）e2e 终验**通过**——三处规避
> 编排全部移除后场景直验（§2.3）。但终验暴露新内核缺陷 **F7**（入站邀请记录键
> 碰撞 + 无 pmeta 覆盖，§3 F7），多被邀请人 join 间歇失败（~5/8）。
>
> **F7 收口追记（2026-09-03）**：F7 修复（org:invites 退出 orgsync + 入站显式
> 记账 + unlock 存量迁移，[org-f7-review](../review/org-f7-review.md)）后复跑
> org_orgq 10 轮 F7 签名零复现、全量 7/7——**F7 收口**。残余观察项 F6
> （org-sync worker 出站停滞，1/11）继续挂账观察（§5）。
>
> **F6 收口追记（2026-09-03 晚）**：F6 修复（tick 注入合并 + 四阶段超时 + 心跳
> 日志 + 故障注入，[org-f6-review](../review/org-f6-review.md)）**修复本身有效**
> ——全部复跑中心跳锚点（`[ORG_SYNC] request done`）持续、`hello sent` 节奏正常、
> 零 `budget exceeded`，worker 停滞签名（hello 归零）未再出现。但设计的收口条件
> 「org_orgq 连跑 ≥15 次稳定」**未达成**：15 连跑 3 绿 12 败，失败全部是新签名
> **F8**（成员表在 add-member 后丢新成员，§3 F8）——F8 在松散单发下也约
> 40–50% 命中，阻塞 join 可靠性。F6 记「修复有效、收口被 F8 阻断」，F8 立项
> 待开发修复后复跑收口。
>
> **F8 收口追记（2026-09-03 深夜）**：F8 修复（`update_record_atomic` 原子段
> 原语 + org:meta 写入口全收敛 + 收侧 WARN 观测，
> [org-f8-review](../review/org-f8-review.md)，1184 测试全绿）后：
> **org_orgq 连跑 15 轮全绿**（10.8–11.5s/轮，收口标准达成）；收侧
> 「org:meta remote overwrite shrinks members」WARN 观测在 15 轮全部节点
> 日志中**归零**（脱节残留观测指标，修复前连跑 12/15 命中）；8 场景全量一轮
> 8/8。**F8 收口，F6 随之一并收口**——O2 联调暴露的 F1–F8 缺陷链至此全部
> 闭合。连跑驱动日志存 `temp/o2-acceptance/f8-closure-runs/`。

## 1. 环境与基建

- 机器：Windows 11 + Git Bash；Python 3.14.6；Rust 工具链（cargo）。
- 被测代码：`code/core` 工作区（含 O1–O4 未提交改动 + org-vv-fix 修复），
  `cargo build --example e2e_node`（debug）。
- 联调形态：**内核级双/三节点**——`core/examples/e2e_node`（stdio JSON 行驱动的
  真实 Kernel + 真实 P2P 协议栈，TCP loopback，keepalive 1s 驱动 orgsync tick），
  Python 场景运行器 `code/scripts/e2e/`。未起 Tauri 桌面实例（内核级已覆盖
  验收口径；桌面壳层无额外同步逻辑）。
- 本次对联调基建的扩展（均为测试侧改动，内核零改动）：
  - `e2e_node` 新增命令组 `data-declare`/`data-save`/`data-delete`/`data-get`/
    `data-query`/`data-grant-access`/`data-revoke-access`/`data-list-access`/
    `org-publish-access-key`/`org-set-member-role`/`org-fold-vv`
    （`core/examples/e2e_node/data.rs`，直通 Kernel 公开门面；`org-fold-vv` 经
    `__test_storage` 调 `collect_org_collection_vv`，与 orgsync-hello 摘要同口径）；
  - Windows 适配修复：`scripts/e2e/node.py` 二进制 `.exe` 后缀 + stdio UTF-8
    （原 GBK 解码崩溃）；`run_all.py` 子进程输出 UTF-8（同因）。

## 2. 场景与结果

### 2.1 双端：`scenario_org_data.py`（all-members 集合，PASS，~7s）

A（管理员/数据账号）+ B（成员），集合 `e2e:ledger`（accounts=all-members，
filtered，复制组=全员）：

1. A 建组织 → 预录 B → DM 邀请 → B 接受（成员加入全链路）✅；
2. A 声明 org 集合 → B 经 orgsync 收讫声明（声明先行）✅；
3. **靶心**：A 写 k1 → B 收讫 ✅ → A 删 k1（墓碑）→ B 收讫墓碑（本地读 k1=None）✅
   → A 同集合再写 k2 → **B 收讫 k2** ✅；
4. 双端折叠 vv 收敛一致（`org-fold-vv` 逐分量相等）✅。

### 2.2 三端：`scenario_org_orgq.py`（D1 精确触发拓扑，PASS，~14–35s ×3 连跑）

拓扑：A=创建者/管理员，C=晋升的管理员（数据账号缺省=全体管理员），B=普通成员；
集合 `e2e:vault`（accounts=data-accounts，**encrypted**，复制组={A,C}；B 不驻留，
写/删经 orgq 由数据账号受理——filtered 在无插件运行时时 fail-closed 不可受理，
encrypted 写恒受理、删除要求 from ∈ acl readers）。

1. 建组织 + B/C 加入 + C 晋升 ✅；声明同步到 C ✅；
2. B 取得声明与集合密钥的编排（均为公开 API，详见 §3 发现 F3/F4）✅；
3. **D1 靶心**：
   - B 写 k1（orgq→数据账号受理）→ A/C 均收讫 ✅；
   - B 删 k1（orgq→受理方落墓碑，走修复点 `org_tombstone_local`；节点日志
     实证 `[ORGQ] write tombstone | key=orgd:...:k1`）→ A/C 均收讫墓碑 ✅；
   - 从日志定位墓碑受理方 Y（orgq 在线数据账号选择为多值非确定，实测三跑均
     为 C），由 **Y 就地写 k2**——即 Y 受理墓碑后的首次受管写，精确对齐
     org-vv-fix §1.2 的序号碰撞触发条件（修复前 k2 的 vv 与墓碑同为
     `{Y:S+1}`，对已折叠墓碑的对端判 Equal 失明）→ **对端数据账号收讫 k2** ✅；
   - B 再写 k3（orgq 受理）→ A/C 收讫 ✅；B 经 orgq 查询读回 k2 并本地解密
     明文一致 ✅；
4. A/C 折叠 vv 收敛一致 ✅。

### 2.3 F1/F2/F3 修复终验（2026-09-02 晚，规避编排全移除后）

F1/F2/F3 修复批次落地（[评审记录](../review/org-f123-review.md)）后，场景内
三处规避编排全部移除并直验通过（单次通过 31.3s；另 3 次运行均在本阶段之前
的 join 段被 F7 阻断，见 §3 F7）：

1. **F2-P1 实证**：B 全程普通成员（无晋升编排），`e2e:vault` 声明经
   org:structure 全员同步自然收讫（probe：`data-get` 从「声明不存在」报错转为
   正常应答）✅；
2. **F1 实证**：三方 accessKey **背靠背**发布（不再串行等待），org:meta 结构化
   合并后六向互相可见、无丢更新 ✅；
3. **F3 实证**：A **单次** grantAccess({B,C})（不再 revoke/re-grant）——节点
   日志实证 deliver 抢跑 acl 时收端暂存（`[ORGKEY] deliver stashed: sender ...
   not owner`），acl 晚到后重评估解包（`[ORGKEY] unboxed epoch=1`），B/C 密钥
   就绪 ✅；
4. D1 靶心（§2.2 同序列）在无编排形态下复验通过，A/C 折叠 vv 收敛一致 ✅。

证据：`temp/o2-acceptance/org_orgq-{A,B,C}.stderr.log`（该轮节点日志，
含上述 stash/unbox 行）。

## 3. 联调中发现的缺陷/摩擦（均不阻塞本次验收结论，建议挂账/立项）

- **F1（已收口，2026-09-02 晚 e2e 实证）**：`org:meta` 成员表曾为 whole-record
  LWW，并发写互相覆盖丢更新（实测 B/C 背靠背发布 accessKey 互抹）。已由
  [org-meta-lww-fix](../architecture/sync/org-meta-lww-fix.md) 修复（orgsync 面
  结构化成员级合并），评审记录见 [org-f123-review](../review/org-f123-review.md)。
  **e2e 终验**：规避编排（严格串行化发布）已移除，三方背靠背发布后六向可见 ✅。
- **F2（已收口，2026-09-02 晚 e2e 实证）**：data-accounts 集合声明原只在复制组
  内流动，成员本地声明的 `declaredBy`（内核钉为本机 rootId）与 acl 创世锚冲突，
  成员侧恒拒创世 acl 拿不到密钥。已由 F2-P1 修复（声明并入 org:structure 键域
  全员同步 + decl_converge 确定性收敛）；评审另修同批「acl 抢跑声明」死锁。
  **e2e 终验**：「临时晋升 B 拉声明再降级」编排已移除，B 全程普通成员自然收讫
  声明并接受创世 acl ✅。
- **F3（已收口，2026-09-02 晚 e2e 实证）**：orgkey-deliver 抢跑 acl 同步被收端
  静默丢弃。已修复：收端三态裁决 + 暂存（`OrgkeyJudge::Wait`）+ acl/org:meta
  晚到重评估（`reevaluate_orgkey_stash`）。**e2e 终验**：revoke/re-grant 编排已
  移除，单次 grant 后 B/C 密钥就绪；节点日志实证 `deliver stashed` →
  `unboxed epoch=1` 的暂存-重评估链路 ✅。
- **F4（已知边界，与文档一致）**：`org-invite-reply` 尽力投递无确认——约半数试运行
  中 A 未收到 C 的接受回执（出站邀请记录停留 pending）；成员关系由预录+接受编排
  生效，不影响数据验收。建议内核加回执重试/对账收口（同 friends 申请边界口径）。
- **F8（已收口，2026-09-03 深夜复跑验证）**：成员表在 add-member 后丢失新成员
  （「C 预录快照未达」的真根因——开发初判的「hello 目标集在 C 建连后不再含 C」
  是表象，实证是 C 从 A 的成员表消失）：
  1. 仪器化复现（`temp/o2-acceptance/f8-member-drop/diag_f6b_join.py`）：A 的
     org-view 在 `org-add-member(C)` **后立即读有 C**（含 nodeInfo），约 2s 内
     C 条目**整个消失**（members 从 3 变 2）；期间 A↔C 连接正常、tick 心跳正常、
     A 的 orgsync-hello 因目标集丢 C 而对该 org 近乎停发；
  2. 消失点证据：A 侧日志在 C 消失前后有 `[ORGSYNC] data applied | key=org:meta:`
     from=B——B 的 org:meta 记录整值覆盖了 A 的含 C 记录；
  3. 机制（vv/内容脱节）：B 的 claim/回填写（读-改-写，中间跨网络 await）与 B 侧
     入站合入 A 的 add-C 记录竞争——写出时 pmeta  bump 读到了**含 add-C 分量的新
     pmeta**，内容却是**合入前的旧成员表** → B 的记录 vv 覆盖 A 的 add-C 分量但
     内容无 C → A 端判 Remote 领先**整值覆盖**（不经 F1 并发合并——合并非并发
     分流，且即便合并也救不了「内容整体旧」的输入）→ C 从 A 成员表消失；
  4. 反证：无 B 参与时（`diag_f8_no_b.py`，4/4）C 条目稳定存活——覆盖源确为 B；
     A 的 sled 中见合并后 pmeta `{A:14, B:9}`（merge_version_vectors 支配），
     说明 F1 合并面本身工作正常，脱节产生在 B 的写入侧；
  5. 频次：F6 批次后连跑 12/15 命中、松散单发约 40–50%；F6 批次前同签名仅
     1/11（时序变化放大了竞争窗口）；
  6. 建议修复方向：claim/回填等对 org:meta 的读-改-写须在 io_lock 内一气呵成
     （或写前重读合并）；入站合入可增加防卫——远端 vv 引入的分量隐含其已见对应
     写入，内容若缺该写入引入的成员即脱节记录，应拒绝或降级走并发合并。
  证据归档：`temp/o2-acceptance/f8-member-drop/`（diag 双脚本 + 失败三端日志 +
  org_orgq run-11 三端日志）。
  **修复**（[org-meta-rmw-fix](../architecture/sync/org-meta-rmw-fix.md)，评审
  [org-f8-review](../review/org-f8-review.md)）：`update_record_atomic` 原子段
  原语 + org:meta 写入口全收敛 + 收侧「members 减少」WARN 观测。
  **收口复跑**：org_orgq 连跑 15 轮全绿；WARN 观测 15 轮全节点归零
  （脱节残留指标）；8 场景全量 8/8。
- **F7（已收口，2026-09-03 复跑验证）**：同一邀请人对多个被邀请人的**入站邀请
  记录键碰撞** + 入站记录无 pmeta 的组合缺陷：
  1. 键形 `org:inv:in:{orgId}:{inviterRootId}`（`org/invite_record.rs:84`）——
     B、C 先后受同一管理员 A 邀请时，两人各自的入站记录**同键**；
  2. 入站 org-invite 处理器经 host raw 存储写记录、**不落 pmeta** →
     `resolve_personal` 对无本地 meta 的键**无条件采纳远端版本**；
  3. org:invites 是 all-members 内建集合，B 的入站记录（B 接受后经内核门面
     落库、带 pmeta）经 B→C orgsync 直达 C，覆盖 C 本地 pending 记录
     （记录 id 被换成 B 的）→ C `org-respond-invite` 报「组织邀请不存在」。
  实证：C 的 sled 中两版本并存，C 的 pending（updatedAt 825816）被 B 的
  accepted（updatedAt 822649，**更旧**）反复覆盖——正因无 pmeta，更旧的远端
  也能赢。触发面时序：本修复批次前 6+ 次运行 C 从未收到该键（归档日志零
  org:inv:in 应用记录）；批次后 F2-P1 让集合声明/记录更早进入 hello 交换，
  覆盖在「邀请到达→应答」窗口内稳定发生（2026-09-02 晚 8 次 org_orgq 运行
  中 5 次命中）。单被邀请人场景（scenario_org）无碰撞不受影响。
  **修复**（评审+协议会签 [org-f7-review](../review/org-f7-review.md)）：
  org:invites 退出 orgsync、入站显式记账、unlock 存量迁移。
  **收口复跑（2026-09-03）**：org_orgq 单场景 10 轮 F7 签名（「组织邀请不存在」）
  零复现（9 全绿 + 1 次 F6 抖动）；7 场景全量一轮 7/7。失败期日志归档：
  `temp/o2-acceptance/f7-invite-clobber/`。
- **F5（已修复，2026-09-02 当日收口）**：旧场景 `scenario_friends`/`scenario_devices`
  失败于 `KeyError: 'peer'`——O1 成员/朋友记录端点化后 view 形状漂移（`peer` →
  `peers` 端点列表），e2e 断言未跟进；`scenario_chat` 超时实为另一处口径漂移——
  离线消息语义已改为「投递失败保持 `sending` 入 `dm:pending` 离线队列、不再置
  failed」（social-feed §6.4），场景仍在等 `failed`。已按新口径修复三场景
  （friends/devices 断言改读 `peers`；chat 离线段改写为 sending 入队断言 +
  resend 手动兜底 + on_peer_app_ready 事件驱动自动补投双路径），修复后
  run_all 全量两轮 7/7 绿。

## 4. 回归与证据

- 全量运行器：`python3 scripts/e2e/run_all.py` → 验收时 7 场景 4 通过（org /
  org_data / org_orgq / profile），3 失败均为 F5 的既有漂移；**F5 修复后
  （2026-09-02 当日）run_all 两轮 7/7 全绿**。
- **F1/F2/F3 修复批次终验**（2026-09-02 晚，规避编排移除后）：run_all 两轮
  ——第 1 轮 6/7（org_orgq 在 join 段命中 F7），第 2 轮 7/7；org_orgq 单场景
  当日共 8 次运行：3 次全绿（含 F1/F2/F3 实证轮），5 次在 join 段被 F7 阻断
  （F7 非本批次引入的逻辑错误，而是批次后时序变化暴露的结构性缺陷，见 §3 F7）。
- **F7 收口复跑（2026-09-03）**：org_orgq 单场景 10 轮——9 全绿、1 次 F6
  抖动（worker 停滞），F7 签名（「组织邀请不存在」）**零复现**；随后 7 场景
  全量一轮 7/7（chat 81.3s / devices 18.1s / friends 47.6s / org 20.0s /
  org_data 22.0s / org_orgq 33.9s / profile 19.3s）。
- **F6 收口复跑（2026-09-03 晚，F6 修复落地后、F8 修复前）**：org_orgq 连跑
  15 轮 = 3 绿 12 败——失败全部为新签名 F8（成员表丢新成员，见 §3 F8），F6 的
  worker 停滞签名零复现（心跳锚点全程正常）。补充诊断复跑（仪器化 join 段
  脚本，逐 2s 采样成员表/连接/hello 计数）：12 次中 5 次复现 F8，无 B 的
  对照组 4/4 稳定。**8 场景全量一轮 8/8 全绿**（含开发新增故障注入场景
  scenario_org_sync_stall 63.8s；org_orgq 该轮未命中 F8）——F8 间歇性
  使 org_orgq 单场景预期间歇失败，其余场景无回归。
- **F8 收口复跑（2026-09-03 深夜，F8 修复落地后）**：org_orgq 连跑 **15 轮
  全绿**（10.8–11.5s/轮，收口标准达成）；收侧「org:meta remote overwrite
  shrinks members」WARN（脱节残留观测指标）在 15 轮全部节点日志中**归零**；
  8 场景全量一轮 8/8（chat 81.6s / devices 18.3s / friends 48.3s /
  org 20.0s / org_data 22.1s / org_orgq 34.5s / org_sync_stall 64.0s /
  profile 19.5s）。连跑驱动日志存 `temp/o2-acceptance/f8-closure-runs/`。
- 场景输出与节点日志归档：`temp/o2-acceptance/`（`scenario_*.out.log` +
  各节点 `stderr.log`，含 `[ORGQ] write tombstone` 受理实证、
  `[ORGSYNC] data applied | key=orgd:...:k2` 收讫实证、F3 的
  `deliver stashed` → `unboxed epoch=1` 链路实证）。
- 复跑方法：
  ```bash
  cd code/core && cargo build --example e2e_node
  cd code && python3 scripts/e2e/run_all.py org      # 只跑组织系三个场景
  ```

## 5. 欠账清单

- ~~F1 成员表 whole-record LWW 丢更新~~ / ~~F2 声明 declaredBy 与 acl 创世锚冲突~~ /
  ~~F3 orgkey 抢跑 acl 丢失~~ —— **均已修复并 e2e 终验收口**（2026-09-02 晚，
  见 §2.3/§3；F3 暂存 DoS 面在评审记录建议 1 挂复议，随下次联调评估）；
- F4 org-invite-reply 回执可靠性；
- ~~F7 入站邀请记录键碰撞 + 无 pmeta 覆盖~~ **已收口（2026-09-03）**：org:invites
  退出 orgsync + 入站显式记账 + unlock 存量迁移（[org-f7-review](../review/org-f7-review.md)）；
  复跑 org_orgq 10 轮 F7 签名零复现 + 全量 7/7（见 §3 F7）；
- ~~F5 friends/devices/chat 三旧场景按端点化 view 修复~~ **已修复（2026-09-02）**：
  friends/devices 断言改读 `peers`；chat 适配离线消息新语义（sending 入队 +
  自动补投）。修复后 run_all 两轮 7/7 绿；第三轮（含并行开发的 orgkey 重投
  接线）org_orgq 偶遇一次「预录成员快照 40s 未达」（约 1/7，复跑 2/2 通过，
  日志存 temp/o2-acceptance/flaky-join-c-snapshot/），记为偶发抖动待观察；
- F6（worker 出站停滞）：**已收口（2026-09-03 深夜）**。修复（tick 注入合并 +
  四阶段超时 + 心跳日志 + 故障注入，[org-f6-review](../review/org-f6-review.md)）
  复跑确认停滞签名消除；中间曾被 F8 阻断收口连跑（15 连跑 12 败全为 F8），
  F8 修复落地后 org_orgq 15 连绿 + 全量 8/8，F6 随之一并收口；
- ~~F8 成员表丢新成员~~ **已收口（2026-09-03 深夜）**：`update_record_atomic`
  原子段原语 + 写入口全收敛 + 收侧 WARN（[org-meta-rmw-fix](../architecture/sync/org-meta-rmw-fix.md)，
  评审 [org-f8-review](../review/org-f8-review.md)）；收口数据见 §3 F8——
  org_orgq 15 连绿、「members 减少」WARN 归零、全量 8/8；
- 桌面双实例（Tauri 壳层）联调未跑——内核级已覆盖协议面，壳层无独立同步逻辑，
  如需 UI 走查可用 `app/scripts/dev-multi.mjs`（`npm run tauri dev 2`）另行安排。
