# 架构工程任务排期（开发指导）

> 本表是开发任务的唯一排期来源。两个合法来源：
> ① [../product/todo.md](../product/todo.md)（需求权威，回链编号，如"P#20"）；
> ② 架构师差距分析（product 文档写了、现状未做、product/todo 未覆盖，回链 product 文档章节）。
> 每项注明架构文档与依赖；完成后移出本表并更新对应架构文档状态。

| # | 任务 | 来源 | 架构文档 | 依赖 | 批次 |
| --- | --- | --- | --- | --- | --- |
| A50 | 成员记录类型字段＋加入协议按创世策略验证成员类型：`kind` 线形已在（member.rs，键缺失=person 兼容），本项 = `enforce_member_kind` 由 domainType 硬矩阵换源为创世策略 acceptedMemberTypes（缺失按 domainType 推断），涉及 org/types/member.rs、kernel/org_join_ops、create 守卫及 community.rs 各验证点 | P#26 | `community/model.md`（code 仓库 docs/architecture/community/model.md） §7.3–7.4 | 无 | 三 |
| A51 | 副本健康度按全副本设备计数：全副本设备集合 = 成员资格 ∩ 设备全副本声明 ∩ 在线证据；health.rs/presence.rs 计数输入换集合，K 不足提示按设备口径；域密钥随资格下发机制重建（orgkey 族，C7 退役后） | P#27 | `community/membership.md`（code 仓库 docs/architecture/community/membership.md） §七 | A50 弱相关（成员资格判定复用名册口径） | 三 |
| A52 | 创世策略 `acceptedMemberTypes` 字段线形与默认模板（叶=仅个人、共同体=仅组织，缺失按 domainType 推断）＋创建/设置 UI（CreateOrgDialog 二选一改为成员类型组合，非默认组合版本门控提示） | P#28 | `community/model.md`（code 仓库 docs/architecture/community/model.md） §7.4 | A50 | 三 |
| A53 | wiki 协议规格全量改写：org-join / org-invite / org-record / org-orgsync / community 各篇按合并模型修订（二分假设清单见 model §7.3） | 架构师差距分析（community/model §7.2–7.3） | `community/model.md`（code 仓库 docs/architecture/community/model.md） §七 | A50–A52 设计冻结 | 三 |
| A49 | 副本健康度体验增强：presence 变化实时推送（现打开设置页才拉取）+ 配对/迁移流程 onboarding 副本数告知（A3 遗留）。2026-10-07 核实：底座已在（sync/blob/presence.rs 账本、health.rs 域级聚合），推送与 onboarding 告知未做 | 架构师差距分析（personal-data §4.5） | `foundation/personal-data.md`（code 仓库 docs/architecture/foundation/personal-data.md） §4.5 | 无（A3 已完成） | 三 |
| A48 | leaf 空域显式判定与提示（A13 遗留：现靠「无成员即无 admin」自然封死，如需显式空域提示位）。2026-10-07 核实：OrgSettingsPanel 已有「末员退出即成空域」提示文案（部分缓解），显式空域状态位仍无 | 架构师差距分析（model §三） | `community/model.md`（code 仓库 docs/architecture/community/model.md） §4.3 | 无（A13 已完成） | 三 |
| A23 | rules.rs 校验改写：删 m<2 拒绝 + delayMs>0 全机制强制；vote/multisig 补公示窗字段；存量规则 grandfathered（UI 提示补窗）；exec 核查三形态与规则声明对齐核验。2026-10-07 核实：未启动，现状仍旧语义——multisig m<2 拒绝（affair/rules.rs:325）、公示期下限 24h 已在（:448）、delayed-veto 仅 ruleChange | P#20 | `affairs/governance.md`（code 仓库 docs/architecture/affairs/governance.md） §4.1、`affairs/affair-model.md`（code 仓库 docs/architecture/affairs/affair-model.md） §4.3 | 无 | 三 |
| A24 | `org:policy:` 策略修订链生产方接线（ruleChange 联动 policyHash）。2026-10-07 核实：规则修订链已在（affair/rulechain.rs 逐版求值），生产方接线未做（kernel/policy_ops.rs:298 policyHash 定位缺口自述「如实报错」） | P#20 配套 | 同上 §4.2 / §五 | A23 | 三 |
| A25 | 门限签名选型评估（可识别门限 vs 多签聚合位图；先答"如何逐分量识别签名者"）→ sigSetV=2 设计。2026-10-07 核实：sigset.rs 仅 sigSetV=1（:155 拒绝其他版本），未启动 | P#21 | 同上 §4.3 | 无（signingPolicy 面，与 A23 弱相关） | 四（独立排期） |
| A26 | 策略配置 UI 中心化密钥保管提示（m=1 / 分片集中 ≤2 人检测）。2026-10-07 核实：插件侧无此提示，未启动 | P#19 | 同上 §4.4 | A23 | 三 |
| A27 | org-card 扩展字段线形（名片插件）+ 发布通路（spark-affair-meta 发布侧）+ indexer 前端设置界面 + 启用态持久化（intake 与 Tauri 命令已于 186f7a2 落地：kernel/index_ops.rs、core/src/index/*）。2026-10-07 核实：剩余四面均未做——全仓无 org-card 踪迹、plugins/ 无 spark-affair-meta、app 与插件均无 indexer 设置界面（spark-affairs/AffairsView.vue:9 自述 sdk.affairs 无 indexer 目录面） | C11 剩余、零调用清单（09-08 部分已消） | `affairs/public-topics.md`（code 仓库 docs/architecture/affairs/public-topics.md） §4.1–4.2 | 无 | 三·自举优先 |
| A29 | indexer 索引侧过滤规则（运营者本地配置，不入协议）。2026-10-07 核实：index/directory.rs 已有覆盖维度收录过滤（协议内覆盖声明，另一物），运营者本地过滤规则未做 | P#22③ | 同上 §4.4 | A27 | 三 |
| A30 | policy 求值器重排：`eval_disclosure` / `eval_gate` + 三接线点（保存静态分析 / 服务装配 / 城门验证）。2026-10-07 核实：eval_disclosure 已在（policy/disclosure.rs:159），eval_gate 无，三接线点未齐 | P#14 配套 | `plugins/interpretation.md`（code 仓库 docs/architecture/plugins/interpretation.md） §4.2–4.3 | A15 | 三 |
| A31 | 插件间契约层：manifest provides/consumes 解析 + RPC 中介路由 + 版本协商降级。2026-10-07 核实：未启动——packages/plugin-sdk（src/bridge: client/host/protocol）、壳层 app/src/plugin（bridge-dispatcher 等）、各插件 manifest 均无 provides/consumes 踪迹。**2026-10-09 拍板：不阻塞阶段⑥验收，自举插件 MVP 降级口径先行** | P#9 | `plugins/plugin-types.md`（code 仓库 docs/architecture/plugins/plugin-types.md） §4.1 | 无 | 三·自举优先 |
| A32 | 契约发布物 schema（snapshotV 线形）+ 求值器三验证（签名/哈希/时点）+ 监督驾驶舱首场景。2026-10-07 核实：snapshotV 线形无（evidence/export.rs 是导出包另一物），未启动。**2026-10-09 拍板：不阻塞阶段⑥验收，自举插件 MVP 降级口径先行** | P#23、#9 | 同上 §4.2–4.3 | A31（与 A23 弱相关：同触 rules 求值器） | 三 |
| A35 | 经济内核 `core/src/economy/`：fixed + types → issuance（策略触发 + 分流 + 形式合规校验）。2026-10-07 核实：core/src/ 无 economy/，未启动 | P#8 | `economy/credits.md`（code 仓库 docs/architecture/economy/credits.md） §4.1–4.2、§4.5 | A21（evi:resolution 授权锚，已落地）、A23（公示延迟校验） | 四（暂缓——2026-10-07 决策：经济内核推迟，自举插件先行） |
| A36 | redemption 兑付单状态机 + supply 供给声明 + reserve 不可分割储备 + 生命周期（红冲/时效/退社/排队） | P#8 | 同上 §4.3–4.4 | A35 | 四（暂缓——2026-10-07 决策：经济内核推迟，自举插件先行） |
| A37 | 恒等式独立复算工具 + 导出包积分流水核验扩展（evidence 篇导出包扩展随本项补设计） | P#8 | 同上 §六、`foundation/evidence.md`（code 仓库 docs/architecture/foundation/evidence.md） §六 | A36 | 四（暂缓——2026-10-07 决策：经济内核推迟，自举插件先行） |
| A38 | inter-org：agreements/ledger 线形 + 两阶段实报实销 + 平仓/解除 + 定点汇率 | P#8、Q13 后段 | `economy/inter-org.md`（code 仓库 docs/architecture/economy/inter-org.md） §4 | A36（里程碑二后启动） | 五 |
| A39 | 健康度指标 `health.rs` + 出清原语 `winddown.rs` + 枢纽/重叠度（在外/可兑比可随 A36 先行） | P#8、Q13 后段 | `economy/capital-defense.md`（code 仓库 docs/architecture/economy/capital-defense.md） §4 | A38 | 五 |
| A40 | 经营账插件（模板层候选：法币收支留痕、分账、分配决议走事务） | product/economy/fiat-compliance §四 | `economy/fiat-compliance.md`（code 仓库 docs/architecture/economy/fiat-compliance.md） §4.2 | A31（契约层） | 五 |
| A43 | 组织域内容处置操作（#22②：本域折叠/移除 + 公示延迟 + 存证留痕 + 申诉复核） | P#22② | `affairs/public-topics.md`（code 仓库 docs/architecture/affairs/public-topics.md） §4.5 | A23（公示延迟适用范围） | 三 |
| A58 | 组织策略「预置插件清单」机制（组织管理/壳层；机制落地前 MVP 安装引导文案缓解，公告验收按「已装插件成员」口径） | decisions 档二-10 | 组织策略线形（`core/src/org/`）、组织管理应用/壳层 | 无 | 三（不标自举优先，MVP 有降级路径） |
| A59 | 仓库锚定通路更新探测补全（plugin-release checkForUpdates/upgrade 只认内置目录的已知限制） | decisions 档二-11 | `plugin-dist/plugin-release.md`（code 仓库 docs/architecture/plugin-dist/plugin-release.md） | 无 | backlog（验收④已拍板走内置目录链路） |
| A60 | 内核 threshold 关闭条件支持 payload.kind filter + op-count 按操作者去重（2026-10-07 投票闭环修复时发现的两个内核缺口：rules.rs 约 L242 只读 base/ratio 无法表达赞成票比例、op-count 不去重可刷票） | decisions.md 内核 backlog | `core/src/affair/rules.rs`、`affairs/affair-model.md`（code 仓库 docs/architecture/affairs/affair-model.md） | 无 | 四 |

## 2026-10-07 校对记录

校对口径：code/docs/ 为权威定义，代码状态到 code 仓逐项核实（只读）。本次仅校对本表，架构文档状态联动更新未做（清单见文末）。

### 移出项（已完成，整行移出，未重新编号）

- **A21 `evi:resolution` 存证条目**：已落地。`core/src/affair/effect.rs`（`RESOLUTION_ENTRY_KIND` 线形、载荷确定性构造）、`core/src/kernel/affair_ops.rs:1001`（生效判定路径「先条目后锚」接线）、`core/src/kernel/affair_evi_ops.rs`（`seal_resolution_entries` 幂等自写 + 效力相关组织反查）。commit 186f7a2。
- **A46 dlogAck 收敛**：已落地，且即本项评估的首选方案——hello/need 已携带 `dlogAck` 水位（`core/src/sync/dlog.rs:218` `parse_dlog_ack`、`core/src/sync/pdsync.rs:555/563` need body 构造），墓碑推送按 `seq > ack` 选取收敛（pdsync.rs:310/405）。commit 6dd78c9。

### 批次调整（2026-10-07 项目决策）

- A35/A36/A37（经济内核）：批次四改注「暂缓——2026-10-07 决策：经济内核推迟，自举插件先行」。
- 批次三中与自举直接相关项改注「三·自举优先」：A22、A27、A28、A31、A33、A34、A42（A21 已完成移出）。

### 状态核实明细（保留项）

- A22 retention：core 仓零匹配，未启动。
- A23：未启动，现状仍旧语义（m<2 拒绝、公示期 24h 下限已在、delayed-veto 仅 ruleChange）。
- A27：intake/Tauri 已落地（186f7a2），org-card 线形 / spark-affair-meta 发布侧 / indexer 前端设置界面 / 启用态持久化四面均未做。
- A28：产品设计完成（wiki/product/bootstrap-plugins/git-repo.md），实现未启动（core 无 git 分发、plugins 无 git 插件）。
- A31：未启动（SDK/壳层 bridge/各 manifest 均无 provides/consumes）。
- A33：未启动（仅 .spkg 市场包构建脚本，无 CLI 双产物/SBOM/依赖锁定）。
- A34：945a525 落地市场外壳能力，界面仍内置 app/src/components/apps/，未迁插件。
- A42：组织管理仍内置 app/src/components/org/；文件无独立界面；均未插件化。
- A48：部分缓解（末员退出空域提示文案已在 OrgSettingsPanel.vue:485），显式空域状态位未做。
- A49：底座已在（presence 账本 + health.rs 聚合），实时推送与 onboarding 告知未做。
- A50：表述准确——kind 线形在（org/types/member.rs:384），enforce_member_kind 仍 domainType 硬矩阵（org/genesis.rs:327），acceptedMemberTypes 零匹配。
- A51：health.rs 现为个人域设备口径；组织域「成员资格∩全副本声明∩在线证据」集合口径未做。
- A52：依赖 A50，未启动。
- A24：规则修订链已在（rulechain.rs），org:policy: 生产方接线未做。
- A25/A26/A29/A30/A32：均未启动或仅部分底座在位（明细见表内各行注记）。
- A35–A40：经济内核全线未启动（core/src/ 无 economy/），与暂缓决策一致。
- A43：未启动（core 内无内容处置/申诉复核机制）。

### 待联动更新的架构文档清单（本次未做）

- code `docs/architecture/affairs/affair-model.md` §4.1/§6.3——A21 已落地，文档状态需标已实现。
- code `docs/architecture/foundation/personal-data.md` §二——A46 dlogAck 水位已落地。
- code `docs/architecture/foundation/personal-data.md` §4.5——A49 底座（presence/health）已落地、体验面未做。
- code `docs/architecture/affairs/public-topics.md` §4.1–4.2——A27 intake 部分已落地。
- code `docs/architecture/community/model.md` §7.3–7.4——A50 的 kind 线形部分已落地。
- wiki 旧传输层文档标作废——A28 设计稿（wiki/product/bootstrap-plugins/git-repo.md）已要求，随实现推进处理。

---

## 2026-10-09 拍板同步记录

> 来源：项目所有者对「自举插件设计稿待拍板清单」（wiki/review/bootstrap-plugins-cross-review.md §3，44 条）全部拍板完毕（评审推荐口径全部确认），留痕于 wiki/product/bootstrap-plugins/decisions.md。编号未重排、批次体系未动。

### 新增任务（编号顺延 A54–A60）

- **A54** sdk.affairs 门面补齐（先核实 create 覆盖情况，缺则补 create + onChange；publicProfile 缺则不补）——档二-1，批次三·自举优先，无依赖。
- **A55** 公开发布声明位（sdk.affairs.create 增公开发布参数 / 独立 publish 接口，复用 C10 indexer_publish_meta）——档二-2，批次三·自举优先，依赖 A54。
- **A56** background 视图类型线形合法化——档二-4，批次三·自举优先，无依赖。
- **A57** 桥握手 ctx 注入 appVersion/platform/壳版本——档二-9，批次三·自举优先，无依赖。
- **A58** 组织策略「预置插件清单」机制——档二-10，批次三（不标自举优先，MVP 有降级路径），无依赖。
- **A59** 仓库锚定通路更新探测补全——档二-11，批次 backlog（验收④已拍板走内置目录链路）。
- **A60** 内核 threshold 关闭条件 payload.kind filter + op-count 按操作者去重——decisions.md 内核 backlog，批次四。

### 行内补注

- **A31 / A32**：补注「2026-10-09 拍板：不阻塞阶段⑥验收，自举插件 MVP 降级口径先行」。
- **A28**：补注「产品设计已拍板（git-repo.md v0.2），可立项实施」。
- **A33**：补注「libraries 字段口径已拍板（档二-3）」。

---

## 2026-10-09 完成记录（A33 / A54）

- **A54 移出**：核实结论——`sdk.affairs.create` 已全链路落地（`packages/plugin-sdk/src/bridge/client.ts:639-655` → 内核 `affair_ops.rs:397` 创世校验），onChange 等价物存在（AffairChanged 事件），无需内核补门面；实际补齐的是 AffairChanged 转发的 `affairs:read` 门控缺口（fail-closed，bridge-dispatcher + PluginIframeHost，测试 8/8）。文档回写：`code/docs/dev/plugin-development-guide.md` affairs 段、本 wiki `architecture/community-affairs.md` §7.2。评审 `wiki/review/A54-review.md`（通过），回归 `wiki/review/20261009-a54-a33-regression.md`（全绿）。commit `01b0636`。
- **A33 移出**：`packages/spark-plugin-cli/` 交付——lock（vendor 树哈希锁定 + 回填 manifest）/ build 双产物（app 全量打进 + SBOM + 签名材料，悬空引用 fail-closed 校验；library 库包）/ manifest `kind`+`libraries` 线形校验；文档 `docs/protocol/plugins/plugin-dist.md`、`docs/architecture/plugins/runtime-and-trust.md` §4.1 同步。评审 `wiki/review/A33-review.md`（1 硬伤：样例未真打进依赖 + 零校验——已修复并补负例测试），回归同上全绿（CLI 22 测试 + fixtures 实测可复现）。commit `84a292e`。
- **联动**：壳层对新 manifest 字段（kind/libraries）的安装期识别与依赖树渲染为后续集成项（随 A34 或插件群立项）；chat/contacts/minichat 插件 `npm test` 脚本路径 bug（`../app`→`../../app`）为既有问题，待顺修。

### 追加（同日第二轮）

- **A55 移出**：create 增 `publish?: boolean` 公开发布声明位（参数化扩展、显式 true 才入创世记录、严格布尔 fail-closed、复用 C10 indexer_publish_meta）；四层测试（内核单测 + kernel_indexer e2e + 壳层命令 + SDK）全绿；协议线形登记 `docs/protocol/affairs/affair.md` / `affair-metadata.md`。评审 `wiki/review/A55-review.md`（通过）；权限语义补录见 decisions.md 档二-2。commit `0c0f333`。
- **A56 移出**：manifest 视图类型合法化 `background`（配对顶层入口 fail-closed、历史线形反向兼容、9 存量插件逐一过规则无误伤）；新增 `app/src/plugin/manifest.ts` 校验模块 + 测试；runtime-and-trust §4.4 与开发指南同步。评审 `wiki/review/A56-review.md`（本体通过）。commit `74ddf88`。
- **顺手修复**：`packages/plugin-sdk/tests/bridge.test.ts` 补 vitest 导入（186f7a2 引入的存量红）。

### 追加（同日第三轮）

- **A28 移出**：`plugins/spark-git-repo/` MVP 交付——只读镜像浏览（提交/分支/文件树/diff）+ PR 子事务流（pr.open/update/review/merged/closed）+ 单维护者合并回执 + 禁非快进 + 镜像清单签名事务操作；80 测试全绿。评审 `wiki/review/A28-review.md`（通过，1 硬伤 pr.merged/closed 写权校验缺失——已修复 fail-closed + 正反用例；cat-file 全量枚举做种面与 option-injection 已修）。commit `3e308d5`。
- **A57 移出**：桥握手 ctx 注入 appVersion/platform/shellVersion（壳层生成、插件只读、旧壳层兼容降级）；评审 `wiki/review/A57-review.md`（通过，shellVersion 双源漂移与 UA 边界文档已修）。commit `a1c616a`。

### 追加（同日第四轮）

- **A22 移出**：事务 retention 保留策略落地——规则文档 `retention: {policy: followers|org-pinned, orgs}` 线形（静态检查 fail-closed）+ `org:pin:` 组织接受声明（公示延迟 24h、OrgSigSet 背书、version 单调 LWW、并入 orgsync 内建集合）+ 双条件并集生效 + `affair_body_hold` 清理挂钩（不杀最后副本）；21 新测试 + core 全量绿。遗留：SDK/插件侧命令暴露与 app 接线为后续任务。commit `d6db781`。
- **A34 进行中**：sdk.market 桥模块 + 权限位 + blob 命名空间隔离 + plugins/spark-market 组件迁移 + BuiltinAppHost 灰度开关已大体完成（账号额度中断于测试编写前），待额度恢复后续跑测试与收尾。

### 追加（同日第四轮收尾）

- **A34 移出**：市场界面迁为默认内置插件 spark-market 完成——sdk.market 桥模块 + market:read/write 权限位 + blob 归属命名空间隔离（`spark:blob-registry` 结构性防冒名）+ BuiltinAppHost 灰度开关 + initial-view 直达；评审 wiki/review/A34-review.md（需修复 2 项均已修）；回归 vitest 1092 + cargo 7/7 + typecheck 全绿。遗留（设计内）：空间市场恒 legacy、QuickJS host_env blob 面仍全局池（待内核侧排期）、旧内置 UI 并存一版本。commit `0afc513`。

### 追加（同日第五/六轮，主账号执行）

- **A34 已于白天由主账号闭环**（见上条完成记录）。**插件开发推进**：spark-feedback（commit 5f0f1aa）、spark-forum（a3b4d26）、spark-announcement（059bd33）、spark-kanban（9e8c876）MVP 已实现并评审合入；评审报告 wiki/review/spark-{feedback,forum,announcement,kanban}-review.md。回归 vitest 1282 全绿 + typecheck 干净。

### 追加（同日第七轮）

- **A42 移出**：组织管理（spark-org-admin）+ 文件（spark-files）两界面插件化完成——sdk.org 桥模块 + org:write 权限位 + 空间门控 + 壳层灰度三处接线；P#17 五界面插件化全部收尾（聊天/通讯录/市场/组织管理/文件）。评审 wiki/review/A42-review.md（2 项已修：listMine 口径统一、files 下载改壳层代存）；回归 vitest 1386 全绿。commit `b5cd1e9`。
- **插件开发**：spark-release-manager MVP 完成并评审合入（wiki/review/spark-release-manager-review.md，红线「只验不签、发布单入存证链」核验成立）。commit `f2b3bed`。

### 追加（同日最终轮）

- **A61 移出**：forum/example 台账迁 sdk.data local 集合完成（moments 核查无台账无需迁移；kanban 指派台账同日随 spark-project 评审顺手迁移）。commit `45c3bda` + `35c0d18`。
- **七插件开发完成**：spark-project MVP 交付（commit `7af6557`，评审 wiki/review/spark-project-review.md 无硬伤，R1 拍板=处置走内核决议公示期）；git-repo 补库包形态（`ec0a6b2`）。至此自举插件群七件全部 MVP 落地并评审合入，整仓回归 1464 测试全绿。
- **遗留**（验收阶段/后续迭代）：两节点真机联调、公共目录可搜实测、moments 互动通知去重台账缺口（A61 连带发现）、project 的 PR 合并回执字段待 git-repo 库件接入。
