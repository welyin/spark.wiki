# spark-affairs 评审报告

> 评审日期：2026-10-07 ｜ 评审角色：插件设计 review（只评设计，不改代码）
> 对象：`code/plugins/spark-affairs`（公共议题/投票参考客户端，C11）
> 对照基线：[community-affairs 总体方案](../architecture/community-affairs.md)（§7.2/§7.3）、[公共议题架构](../../code/docs/architecture/affairs/public-topics.md)、[catalog](../../code/docs/product/plugins/catalog.md)、[plugin-development-guide](../../code/docs/dev/plugin-development-guide.md)、`code/packages/plugin-sdk/src`、前轮评审 [community-sdk-shell-plugins-review](community-sdk-shell-plugins-review.md)（2026-09-05，三插件打回记录）、自举设计稿 [project.md](../product/bootstrap-plugins/project.md)（2026-10-07 草案 v0.1）。

## 1. 插件概况

- **定位**：共同体事务（affair）通用参考客户端——事务墙（本机关注）、议题详情（日志时间线/规则/阶梯名册/决议/规则版本链/执行状态/组织效力）、发起议题、贡献/评论/投票、决议组织效力的插件侧应用与回执编排（`service.ts:203-259`）。manifest 自述"数据属于议题本身，本插件仅为参考实现"（`manifest.json:7`），与 community-affairs §7.3「议题客户端」条目对应。
- **结构**：`index.ts`（iframe 桥入口，主视图/卡片视图分发）→ `service.ts`（业务编排，406 行）→ `wire.ts`（协议线形构造，通用线形已上收 SDK `affair-wire.ts`）→ `model.ts`（视图模型与纯函数，661 行）→ `AffairsView.vue`（420 行）/ `AffairDetail.vue`（621 行）/ `AffairCard.vue` + `affair-card.ts`（message-card 独立 bundle）；`sdk-affairs.ts` 对 13 个 SDK 方法做 fail-fast 存在性校验（前轮阻塞 2 的整改）。测试 4 个 vitest 文件（model/service/wire/window-layout），service 测试覆盖创建流、操作签名不降级、效力编排 fail-closed 等关键纪律。
- **前轮整改状态**：2026-09-05 评审的阻塞 1（权限名单数非法）与阻塞 2（接口面错位）均已修复——manifest 权限为 `affairs:read/write`（`manifest.json:17`），对接层与落地 SDK 面逐字对齐；阻塞 3（签名主体只有插件域身份）按「诚实降级 + 平台拍板后迁移」处理，在 `service.ts:16-19`、`wire.ts:11-12` 头注如实披露。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性（community-affairs 总体方案）

**总体符合，两处实质偏差。**

符合面：
- 分界正确：容器/签名/阶梯/决议推导全部交给内核，插件只承载表单校验、规则文档映射、操作线形与视图（`service.ts:1-20` 头注、`wire.ts:1-15`），符合 §7「内核验证、插件解释」判据；内容语义（贡献/投票/评论）放在 `opType=content` 的 payload.kind 上（`wire.ts:72-105`），内核不解释——与 §3.2「载荷语义插件定义」一致。
- 诚实边界落实：时间线排序只按声明时刻展示、不做跨副本确定性声称（`model.ts:329-343`）；公示期 ≥24h 协议下限在表单与线形双层钳制（`model.ts:292-295`、`wire.ts:36/48`）；未锚定如实标 unanchored（`AffairDetail.vue:143`）；签名被拒不降级（`service.ts:14`，测试 `affairs.service.test.ts:190` 钉死）。
- 效力消费/回执编排符合 org-genesis §6 消费侧口径：先 orgEffects 取待应用事件 → 逐 scope 内容应用（policy 走 `sdk.policy.submitDraft`；roster/create/budget 无写面如实 unapplied）→ 全部成功才 `applyOrgEffects` 写回执，任一失败不写任何回执（fail-closed，`service.ts:223-259`）。

偏差面：
- **决议机制实际不可达**：插件创建的议题 `closeConditions` 恒为空数组（`wire.ts:52`），而内核要求决议的 condition 必须是规则文档中声明的关闭条件（`core/src/kernel/affair_ops.rs:313-318`，不符即 `condition-not-in-rules` 复算失败），且插件没有提交 resolution 操作的任何路径（`buildOpDraft` 恒 `opType:'content'`，`wire.ts:99`）。§3.2「决议产生组织效力」的完整链路（投票 → 关闭条件满足 → 决议钉入 → 公示 → 生效 → 效力钩子）在本插件自建议题上断在第一环。详见 §3 硬伤 H1 与 §4 重设计。
- **公开发布链路未接**：公共目录发布（`kernel.indexer_publish_meta`，`core/src/kernel/index_ops.rs:128`）未暴露任何 Tauri 命令或 SDK 接口（全仓 grep 壳层零命中），插件 UI 也无公开发布开关——§7.2 注记已声明「未落地项归后续波次」，属已知平台缺口而非插件违规，但插件定位中「公共议题平台参考实现」的公开目录一环目前走不通（与 project.md §9.3 是同一缺口）。

### 2.2 manifest 声明与权限最小化

**权限最小化成立；affairTypes 声明有误。**

- 声明权限 `affairs:read / affairs:write / identity:sign / message:app / policy:write`（`manifest.json:17`），五位全高级、各有实际调用点：affairs 全域（service 各处）、identity:sign（操作协议签名，`service.ts:93/108`）、message:app（本机应用会话通知，`service.ts:391-405`，被拒降级不阻断）、policy:write（效力编排提交策略草稿，`service.ts:282`）。与 `market/permissions.rs:31-35/70-74`、桥 dispatcher `CALL_PERMISSIONS`（`bridge-dispatcher.ts:142-164`）三方逐字对齐。无过度声明。
- **`affairTypes: ["discussion","vote","budget","topic"]` 与实现脱节**：插件实际创建的事务类型是 `spark-affairs:topic`（`wire.ts:33`），不在自己声明的承接清单里——宿主注册表（SDK `PluginManifest.affairTypes`，`plugin-sdk/src/index.ts:1463-1469`）无法把本插件创建的议题路由回本插件打开；同时声明了四个从未产生过的类型。应改为 `["spark-affairs:topic"]`（或按 §2.7 与 project 插件对齐类型分工）。
- `supportedSpaces: ["personal"]` 与事务「自由漂浮、无归属」定位自洽；`spark-plugin.json:2` 注释如实说明 policy:write 的用途与授权路径，是好实践。

### 2.3 数据模型

**干净，无越界。** 插件零集合、零自有存储键：全目录 grep 无 `declareCollection` / `sdk.data` / `sdk.docs` / `localStorage` 任何命中。全部持久状态在内核 affair 容器（创世 + 操作日志 + 关注簿记），插件侧唯一状态是内存缓存的 actor（`service.ts:68`）。这正是「数据属于议题、换客户端数据还在」的正确形态。应用消息卡片 data 只放 `affairId` 引用、不冗余正文（`service.ts:396-398`、`AffairCard.vue:4-6`），符合消息自描述纪律。与内核 affairs 数据的边界：插件只经 `sdk.affairs` 读出口消费，不触碰内核键域。

### 2.4 SDK 使用与解耦

**合格且纪律良好。**
- 仅经相对路径依赖 `packages/plugin-sdk/src`（含 `affair-wire` 纯函数模块），无壳层 import；QuickJS 后台运行时无 affairs 能力与 SDK「仅 iframe 桥模式可用」标注自洽（前轮评审 §2.1 已确认）。
- 对接层 fail-fast：`REQUIRED_AFFAIRS_METHODS` 13 方法存在性校验、缺失点名（`sdk-affairs.ts:21-59`）——前轮阻塞 2「错位被静默吞」的根治。
- 不自报 affairId：follow 只收创世记录原文，affairId 由内核自认证复算（`service.ts:331-336`）。
- 创世线形/哈希/身份推导复用 SDK `affair-wire`（`wire.ts:22-30` re-export），与内核 canonical 同向量，无第二实现。
- 未用到的 SDK 面：`snapshotPayload` 与 `publicProfile`（`plugin-sdk/src/index.ts:1005/1011`）——后者未用使 §3 问题 P3（公共履历承诺）更无着落。
- 小瑕疵：`ensureActor` 以一次签名调用（`'spark-affairs:actor-probe'`）探测公钥（`service.ts:93-99`），因 SDK 只有签名面没有公钥查询面——功能正确但会多触发一次 identity:sign 使用时询问语义；建议 SDK 补 `identity.publicKey` 只读面。

### 2.5 安全面

**完整性与存证链落实位；防抵赖为已披露的平台级降级；读授权门禁对本插件不适用。**

- **完整性**：每条操作经 `identity.sign` 协议签名（载荷 = canonical 剔除 sig，`service.ts:107-110`），内核入站全链校验（结构 → affairId 匹配 → 新鲜度 → 验签，decide.rs:334+），prevOpHash 因果自链（`wire.ts:87-105`），内核逐条存证锚定。签名被拒 = 提交失败，不产出无签名记录（测试钉死）。
- **防抵赖（已披露降级）**：协议 actor 恒为本插件域身份（`service.ts:16-19`）——操作可证明「由某设备上的 spark-affairs 实例签署」，不证明操作者个人身份。这是平台 SDK 无个人身份签名面的既定降级（前轮阻塞 3 遗留），插件如实披露、未伪装，口径合格；根治待平台拍板（§5 待核 3）。
- **读授权门禁**：read-gate（`code/docs/protocol/community/read-gate.md`）是共同体**托管集合** orgsync 查询面的凭证放行机制；本插件零托管集合、零凭证消费，事务读取 = 关注者本地副本读（公开/关注即副本语义），门禁机制对本插件不适用——不落实是正确的。任务书所述 9-07 补完含「读授权门禁」在插件代码中未见对应物，标待核（§5 待核 2）。
- **投票完整性弱点**：① 阶梯门槛只客户端收敛——内核入站不校验 participation 阶梯门槛（§5.5 声明了门槛但内核仅对 ladderParams 做静态检查，`core/src/affair/rules.rs:400-402`，op 入站链无阶梯卡点），且 UI 对无写历史用户直接放开投票（`AffairDetail.vue:289` `myLadder ? canVote(...) : true`）；绕过 UI 的客户端可任意投票入日志。② `identityMode:'public'` 开关名不副实（§3 P3）。③ 插件计票函数 `evaluateTally`（`model.ts:363-372`）是死代码（仅测试引用），且不按阶梯名册过滤非投票者票。
- **回执写入门禁**：内核 `affair_apply_org_effects`（`affair_ops.rs:914+`）只按桥权限 `affairs:write` 放行，不校验调用方与该 org 的成员/管理员关系；回执是本机 `org:effectrcpt:` 留痕。「先内容应用后回执」的纪律完全靠插件自觉——任何带 affairs:write 的插件都能不应用直接写回执。作为机器可读凭据，其证明力应如实标注为「本机受理留痕」而非「组织确认生效」。

### 2.6 明显不合理的设计

见 §3 问题清单 H1/H2/P3/P4/P5；其中 H1（投票闭环断裂）与 H2（议题卡片必失败）给出 §4 重设计方案。

### 2.7 与 project.md「项目（议题）插件」定位对照

**判断：分工关系，不合并、非无关；存在一处文档级定位冲突和一层应抽取的共享能力。**

| 对照点 | spark-affairs（本插件） | spark-project（project.md 草案） |
| --- | --- | --- |
| 场景 | 通用公共事务/治理：讨论、贡献、投票、阶梯、规则版本链、决议组织效力 | 议题驱动开发工作区：项目议题 + bug/建议/PR 子事务 + Git 镜像/看板/发布/文档组合件 |
| 事务类型 | `spark-affairs:topic`（实际）；manifest 声明 discussion/vote/budget/topic | `project` + `bug/proposal/pr` 子事务（`project.md §6`），父子引用 |
| 数据面 | 零插件集合，纯 affair 容器 | affair 容器 + 4 个插件集合 + 内容面 blob（仓库镜像/PR 附件/发布包） |
| 参考实现声称 | manifest 描述「C11 参考插件……公共议题」；community-affairs §7.3「议题客户端，官方插件仅为参考实现」 | catalog.md:21 与 project.md §1 自称「公共议题平台的参考实现」 |
| catalog 状态 | **catalog 未收录** | catalog 里程碑一首位（自举第一插件） |

- **能力重叠面**：讨论流时间线、阶梯名册呈现、决议状态呈现、关注/取关、按创世记录关注——两边都需要且会各自实现一遍（project.md §4「讨论流/成员页」与本插件 AffairDetail 高度同构）。
- **不重叠面**：投票/决议效力编排（治理域）只在 spark-affairs；Git/看板/发布/库依赖组合（开发域）只在 spark-project。affairTypes 修正后两不相交。
- **结论**：两者是同一事务容器底座上两个不同场景域的客户端，**分工保留**；但需两处收敛（§4 R3）：① 文档双头——「公共议题平台的参考实现」只能有一个口径，建议明确 spark-affairs = 通用公共事务（治理/投票）参考客户端（C11），spark-project = 议题驱动开发场景的参考实现，并把 spark-affairs 补入 catalog；② 重叠的讨论/阶梯/决议展示层应按 plugin-types 库依赖机制抽为共享库件，防两套平行实现漂移。

## 3. 问题清单

### 硬伤（功能走不通）

- **H1 投票 → 决议闭环断裂，本插件创建的议题永远无法产生决议。**
  依据：① `wire.ts:52` `closeConditions: []` 写死；② 内核决议复算要求 condition ∈ 规则文档 closeConditions（`core/src/kernel/affair_ops.rs:313-318`，`version_doc.close_conditions.contains(&condition)` 否则 `condition-not-in-rules`）；③ 插件无提交 resolution 操作的路径（`wire.ts:99` opType 恒 content；service 无 resolution 方法）。
  后果链：决议恒无 → 详情页决议/执行状态/组织效力面板对本插件自建议题恒空；阶梯「采纳」恒 0（采纳口径依赖被采纳贡献）→ 初始集合外无人能晋升 voter → 创建时未声明 initialVoters 的议题，投票权永远只有发起人一人——**冷启动死锁**，UI 上的赞成/反对/弃权按钮（`AffairDetail.vue:120-126`）是一条死路。与 community-affairs §3.2「决议产生组织效力」的定位直接冲突。重设计见 §4 R1。

- **H2 message-card 议题卡片运行时必然加载失败。**
  依据：`AffairCard.vue:44-46` 走 `AffairsService.getDetail` → `sdk.affairs.readLog/readResolution`；桥 dispatcher 的 message-card 视图白名单（`app/src/plugin/bridge-dispatcher.ts:204-212`）只放 `docs.get/docs.query/data.get/data.query/data.readBlob/identity.verify/evidence.*`，不含任何 `affairs.*`——dispatcher 在视图裁剪层直接 `Access denied: affairs.readLog is not available in message-card view`（`bridge-dispatcher.ts:564-568`），卡片永远落入「议题加载失败」分支。前轮评审 nit 已明确预警此白名单缺口（community-sdk-shell-plugins-review.md:155-157），插件仍按可调用假设实现且未推动扩表。重设计见 §4 R2。

### 不合理（能跑但设计错误/误导）

- **P3 `identityMode:'public'` 投票开关名不副实。** UI 提示「公共身份：参与计入公开履历，启用即明示永久公开」（`AffairDetail.vue:102/127`），但协议 actor 恒为插件域身份（平台无个人/公共身份签名面），payload 里的 identityMode 只是自报标签；`sdk.affairs.publicProfile` 按协议身份聚合，不会因该标志把票计入任何公共履历。密码学上不成立的承诺应从 UI 撤下（或改为「仅载荷标注，平台支持前不计入履历」的如实文案）。
- **P4 manifest affairTypes 与实现脱节**（§2.2）：自己创建的 `spark-affairs:topic` 不在承接清单，声明的四个类型从不产生。类型注册表机制下本插件的议题无法被路由回本插件打开。
- **P5 组织效力编排的呈现越过了其证明力。** 回执写入无组织成员/管理员门禁（§2.5），「已生效（回执已落库）」的 UI 标签（`AffairDetail.vue:212`）实际含义是「本机受理留痕」；且该功能要求用户在 personal 空间插件里手输 orgId，更像组织侧工具的演示入口。建议 UI 文案降级为如实口径，并在 product 层明确此编排是参考演示而非正式治理操作。

### 建议（不阻塞）

- **S6** `evaluateTally`（`model.ts:363-372`）死代码且未按阶梯名册过滤——若按 §4 R1 落地决议流程，计票复算应按 `ladderStatus` 名册过滤非投票者票（名册内核确定性推导，各副本过滤结果一致）。
- **S7** `AffairDetail.vue` 621 行，超 coding-standards 的 500 行建议（`docs/dev/coding-standards.md:120`），可按「阶梯名册 / 决议与效力 / 操作日志」拆子组件。
- **S8** SDK 补 `identity.publicKey` 只读查询面，消除 `ensureActor` 的签名探测（`service.ts:93`）。
- **S9** 公开发布链路补全：`indexer_publish_meta`（`core/src/kernel/index_ops.rs:128`）目前无 Tauri 命令/SDK 暴露，indexer 目录查询（`plugin_affairs_indexer_directory/query` 已注册于 `lib.rs:405-406`）也未进 sdk.affairs——插件既无法发布也无法搜索公共目录；这是平台缺口，建议排期并同步本插件 UI（发布开关 + 目录搜索入口）。
- **S10** 参与门槛的协议层强制：内核 op 入站不卡 participation 阶梯门槛（§2.5），门槛可被绕过 UI 的客户端无视。归属内核协议缺口，建议在内核入站链或关闭条件计数路径补上（见 §5 待核 1），本插件重设计（R1）中先在构造 countedOps 时按名册过滤。

## 4. 重设计方案

### R1 投票 → 决议闭环（针对 H1，设计文档级）

目标：让本插件创建的议题可以经投票产生内核可复算的有效决议，且不越过「内核不解释插件语义」的分界。

1. **规则文档把关闭条件声明为内核可判定形态。** 内核 §5.2 枚举已支持 `threshold`（基数 `ladder:voters` + 分数比例，content 操作按 `payload.kind` filter 匹配、按操作者身份去重一人一次，`core/src/affair/rules.rs:53-75`、`close.rs:73-118`）。`buildRulesDoc` 改为：
   - `closeConditions: [{ "type": "threshold", "base": "ladder:voters", "ratio": { "num": <passThreshold 分子>, "den": <分母> }, "filter": "vote" }]`（passThreshold 0-1 转分数）；
   - 法定人数以第二条 `op-count` 条件表达（`filter: "vote"`, `count: minQuorum`）或随法定人数快照机制（`sdk.affairs.snapshotPayload` 已落地，本插件尚未使用）；
   - `rules.sparkAffairs` 私域参数保留为 UI 展示默认，但**由同一份输入生成** threshold 条件值——「展示参数 = 内核判定参数」单源，消除两处参数漂移。
2. **决议产出流程（插件侧新增）**：任何副本本地观察条件满足后，开放「发起决议/结案」入口；构造 `opType='resolution'` 操作——payload 含 `result`（passed/rejected）、`condition` 原文、`countedOps`（§8 opHash 升序）、`tally`（插件结构：for/against/abstain 分明细，内核只承诺字节）、`rulesHash`、`pubPeriod`（与规则版本一致）——签名提交。内核逐副本复算（condition ∈ 规则 + countedOps 匹配 + 公示期一致）把关有效性，复算不符进 `invalidResolutions` 如实呈现。
3. **投票者名册过滤**：构造 countedOps 与客户端复算 tally 时，只计入 `ladderStatus` 名册中投票者级身份的票（名册内核确定性推导，各副本过滤一致）；非投票者票留在日志中但不计入——与 §5.5「门槛必须可验证」对齐，绕开内核入站不卡门槛的现状缺口。
4. **公示期与生效呈现**：沿用 rules.pubPeriod（≥24h 已合规）；公示期内 UI 一律「待确认决议」（现有决议面板已按此口径实现，闭环接上后自然填充）。
5. **规则修改**：维持 delayed-veto 现状不变；vote 形态规则修改（需快照名册）留后续波次。

### R2 议题卡片修复（针对 H2，二选一）

- **方案 A（推荐）**：扩 message-card 视图白名单，加入 `affairs.readLog / affairs.readResolution`（只读、读本机副本不触网，符合卡片「无网络、无签名」纪律），同步 `CALL_PERMISSIONS` 已有 `affairs:read` 位无需改动——前轮评审 nit 指出的正是这条路。卡片保持「正文永远经 sdk.affairs 查询」的现有纪律。
- **方案 B**：卡片降级为纯静态——发卡时把标题/摘要快照进 card.data，卡片不查 affairs（数据随消息冗余，违背现有「只放引用」纪律，且摘要会过期）。仅在白名单扩表被否决时采用。

### R3 与 spark-project 的边界收敛（文档级）

1. catalog.md 补收录 spark-affairs，并与 project.md §1 统一口径：spark-affairs = 通用公共事务（治理/投票/决议效力）参考客户端（C11）；spark-project = 议题驱动开发场景参考实现。「公共议题平台的参考实现」如要唯一，归 spark-project（catalog 既定），spark-affairs 改述为「共同体公共事务参考客户端」。
2. 抽共享库件：讨论流时间线、阶梯名册、决议状态呈现、按创世关注等组件按 plugin-types 库依赖机制抽为 `affair-ui` 库包（纯代码无数据域），spark-affairs 与 spark-project 共同构建期复用；本插件的 model.ts 视图映射（toResolutionView/toLadderEntryView 等）天然是库的第一批内容。
3. affairTypes 分工：spark-affairs 修正为 `["spark-affairs:topic"]`（P4）；`discussion/vote/budget` 等通用类型的承接归属在 catalog 层拍板（建议留给 spark-project 或各业务插件，本参考客户端不抢注）。
4. P3 处置：平台个人/公共身份签名面落地前，从本插件移除 identityMode 开关（或按 §3 P3 改如实文案）；spark-project 不引入同类开关，避免错误范式扩散。

## 5. 待核事项

1. **participation 阶梯门槛的内核强制点**：本次检索（op.rs 入站链、affair_ops.rs、decide.rs、affairsync）未见 op 入站或关闭条件计数时按阶梯门槛过滤的实现；若确认无强制，属内核协议缺口（§5.5「门槛必须可验证」落空一半），影响所有事务插件，需单独立项。
2. **「2026-09-07 补完含读授权门禁」所指**：本插件代码未见任何凭证/门禁消费（grep 全目录仅规则文档映射处的 credential 门槛拒绝分支）；读授权门禁（read-gate）落地在内核 orgsync 查询面，与本插件无接口。需与主账号核对任务书口径。
3. **个人/公共身份签名面排期**：前轮评审阻塞 3 的根治（插件如何以用户身份签名）未见平台决策记录；决定 P3 identityMode 开关与「一人一票 = 一人」语义的去留。
4. **indexer 发布/查询面的插件暴露计划**：`indexer_publish_meta` 无任何暴露；`plugin_affairs_indexer_directory/query` 已注册 Tauri 命令但未进桥/S——与 project.md §9.3 同一缺口，需平台统一排期。
5. **applyOrgEffects 门禁口径**：回执写入是否应要求调用方为目标 org 的成员/管理员（当前仅 affairs:write 桥权限 + 本机留痕语义），需协议层拍板；若维持现状，回执的对外证明力文案需统一降级。
6. **message-card 白名单扩表决策**：R2 方案 A 触及桥 dispatcher 安全裁剪面，需壳层所有者确认「卡片视图读 affairs 本机副本」不违反卡片视图的设计约束（前轮 nit 倾向放行，未拍板）。
