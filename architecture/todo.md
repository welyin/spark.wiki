# 架构工程任务排期（开发指导）

> 本表是开发任务的唯一排期来源。两个合法来源：
> ① [../product/todo.md](../product/todo.md)（需求权威，回链编号，如"P#20"）；
> ② 架构师差距分析（product 文档写了、现状未做、product/todo 未覆盖，回链 product 文档章节）。
> 每项注明架构文档与依赖；完成后移出本表并更新对应架构文档状态。

10 月 10 日清单共 39 项。各项开发记录和集中实测入口见本页末尾。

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

---

## 2026-10-10 A 系列评审清理（报告退役登记）

A28/A33/A34/A42/A54/A55/A56/A57 八份评审与两份回归报告逐项核对完毕（主体修复均已合入，报告随清理删除）。当日顺手修复：A34 建议 3（announce 事件 kind 显式白名单）/建议 5（灰度 e2e 补 WindowFrame 窗口路径覆盖）/建议 6（bridge-dispatcher 市场后端改为委托 sdk-browser `backend.market` 单一事实源，重复消除）；A42 建议 3（org-settings-gray e2e 补 SettingsPage mobile/desktop 两分支覆盖）；A54 建议 1（AffairChanged 读写位分离反例测试）+ SDK create JSDoc 补 identity:sign 依赖；A57 建议 3（AppMessageCard 握手 ctx 注入测试）/建议 4（appVersion「同源」表述收窄为手工同步同值约定，SDK+开发指南同步）；A33 下批项 U4（vendor 哈希排序改码位升序 + 符号链接 fail-closed）/S1（锁文件 generatedAt 幂等写）/S3（parseArgs 布尔旗显式集合）/S4（README 写明测试前置 app/node_modules）+ 补测试。

**遗留登记（不值得本轮修 / 不属本轮范围）：**

- **A34 建议 4**：blob 归属簿记（`spark:blob-registry`）无清理路径——blob 删除/GC 后登记残留，宜随 GC 联动或 TTL；与「core QuickJS host_env blob 面全局池」同属内核 blob 面排期。
- **A42 建议 4**：spark-org-admin OrgInfoPanel 保存 logo 不写壳层 org-avatars localStorage 展示缓存（灰度期可接受；壳层展示位等下次 refreshOrganizations 水合回填），随 spark-org-admin 插件迭代处理。
- **A42 建议 5（正式确认遗留）**：插件版移动端系统回退键不接壳层 overlay-stack（iframe 沙箱无该通路；OrgAdminApp 以自足 media query + 返回栏替代 MobileBackBar），Android 回退不逐层关闭插件内 section。
- **A42 建议 6**：policy.read/publish 桥面无 orgId 空间门控（既有面非 A42 改动；policy:write 高级位 + 内核名册服务端校验兜底），后续与 ORG_ID_SCOPED_CALLS 同口径补齐。
- **A54 建议 3**：事件门控不区分 view type（message-card 视图授 affairs:read 也收 onChange；与既有全部事件门控同模式，可接受）——如需严格化，宜对所有事件统一加 view 裁剪而非单独改 affairs。
- **A55 建议 4**：内核单测可补 publish 非布尔边界形态（`1`/`{}`/`null`；`as_bool` 已 fail-closed，锦上添花，core 侧）。

---

## 2026-10-10 交叉评审退役核查（bootstrap-plugins-cross-review）

> `wiki/review/bootstrap-plugins-cross-review.md`（2026-10-07，44 条待拍板 + X1–X11）处置核查：44 条全部在 `wiki/product/bootstrap-plugins/decisions.md` 有对应条目（档一 6 + 档二 11 + 档三 27 全齐）；X1–X11 修订已全部落入七份设计稿 v0.2（抽查 X1/X2/X3 及各 X 项对应段落均在）；档二内核配合项 A54–A60 登记无缺口。补登档二-6 / 档二-7 的残余工作为 **A62 / A63**（档二-8 的拍板残余已随 spark-release-manager 设计注释落地、network:fetch 权限位既有，无独立待办）。评审文件随之退役删除。

---

## 2026-10-10 历史评审清理登记（2026-09 各批次 24 份评审退役）

> 来源：wiki/review/ 下 24 份 2026-09 批次评审（android-keepalive / community-affair / community-credential-policy / community-orgmember-sync-index / community-sdk-shell-plugins / dcutr / evidence-anchor / mobile-leaf-mode / org-batch1 / org-batch2 / org-batch2b / org-batch3 / org-f123 / org-f6 / org-f7 / org-f8 / org-mail / org-p1-split / org-p2-channel / org-p2-rulings / org-p3-retire / org-vv-fix / relay-reservation-live-test / sqlite-backend）。逐份通读并到 code 仓逐项核实（只读）：各份的「必须修/阻塞」项均已在当时修复或随后续批次（batch1–3、P2 裁决、A 系列）闭环；协议回写类建议（threshold 计入口径、freshness 复制豁免、wall-clock 容忍带、UTF-16 口径、initialVoters 空集语义、rosterCommit 登记改注等）核实已全部落进 `code/docs/protocol/affairs/affair.md` 等权威副本；协议会签类挂账均有 cosign 档在案（org-vv-fix-cosign / org-invitations-cosign / org-member-split-cosign / p2-org-join-claim-cosign / p3-legacy-outbound-retirement-cosign）。24 份评审文件随本清理删除，原文留 git 历史。

**未闭环项登记（新增 A64–A75，见表）**，不再逐份复述。补充说明：

- **真机联调类遗留不重复登记**：dcutr 真实 NAT 成功率矩阵、android §7 联调清单、org-mail 多网关/TTL 实跑等，均已在各设计文档的联调/分级节跟踪。
- **已接受不修的观察项不登记**：mobile-leaf 的 dial.rs sort key / presence helper 近亲重复（评审明示不修）、batch2b 履职观测键无老化（明示接受）、affair ladderDerive 向量自产自销（评审已人工对照 §13 逐条，备查）、relay 实测 §五遗留观察（纯口径备忘）。
- **文档层吸收两处**：`architecture/p2p/org-gateway-mailbox.md` §5 补纵深观察项（org-mail 建议 1）；`architecture/plugins/plugin-background.md` 在线 API 行补「denied 不 reject」口径（org-batch3 建议 2）。
- **与既有条目有交叠的不再重复登记**：community-sdk-shell-plugins-review 阻塞 3（签名主体）已由 product/todo #36 覆盖；org-card 收录面由 A27 覆盖；threshold/op-count 内核缺口由 A60 覆盖。

### 追加（2026-10-10 范围拍板）

- 用户拍板：架构 todo **全部 39 项**执行到底——含经济内核 A35-A37（撤销 10-07 暂缓）、批次五 A38-A40（提前启动）、A25 门限签名选型。roadmap/product todo 的暂缓口径随实现进度同步修订。

---

## 2026-10-10 完成记录（A50 / A52）

- **A50 移出**：加入协议成员类型验证换源为创世策略——`genesis.rs` 新增 `enforce_member_kind_accepted` / `accepted_member_types_of` / `infer_accepted_member_types`（`enforce_member_kind` 硬矩阵保留为默认模板等价形态，拒绝文案逐字稳定、memberKindEnforce 向量不动）；各验证点（`service/members.rs` addMember、`service/join.rs` 免预录入册、`service/community.rs` validate_org_join / enforce_incoming_roster / create_community_org_invite / leave_community 四处）统一改走 `OrganizationService::enforce_member_kind_for_domain`（创世 `acceptedMemberTypes` 显式声明优先，键缺失/无创世记录按 domainType 推断，存量逐案例等价）。kernel 层（org_join_ops / community_ops）无验证点本体，未改。
- **A52 移出**：创世策略 `acceptedMemberTypes` 线形落地——`GenesisPolicyRecord.accepted_member_types: Option<Vec<MemberKind>>`（serde 缺省丢键、显式声明入 canonical 载荷即入 orgId 哈希承诺）+ 创建守卫 `validate_accepted_member_types`（空/重复 fail-closed，`OrgError::InvalidAcceptedMemberTypes` 新变体）；创建链路 `CreateOrganizationInput` → 壳层 DTO（`acceptedMemberTypes` camelCase 可选键）→ `CreateOrgDialog` 域类型二选一改为成员类型组合（仅个人=leaf 默认 / 仅组织=community 默认 / 混合=community+['person','org'] 显式声明 + 版本门控提示）。
- **测试**：core 新增 6 项（genesis 线形/推断等价/真值表/守卫 4 项 + create 守卫 1 项 + 共同体换源正反 1 项）+ app 渲染测试 3 项；core 全量与 app vitest 1507 全绿、typecheck 干净、src-tauri cargo check 过。未提交 git（由主账号统一收尾）。
- **遗留**：① acceptedMemberTypes 的 golden 向量组（缺省/仅个人/仅组织/两者 × domainType 推断矩阵、入 orgId 承诺哈希用例）未扩展进 `core/spec/vectors/community.json`——随 A53 规格改写一并登记；② 设置 UI 侧仅创建期可选（字段创建后不可变更），OrgSettingsPanel 展示位未加；③ `OrgError` 新增变体为 org/mod.rs 追加式改动，`sigset.rs` 测试夹具因结构体新字段编译必需补了一行 `accepted_member_types: None`（与并行任务的 sigset 改动需对账）。

## 2026-11-19 开发与验收记录

本轮范围为 10 月 10 日的 39 项及自举验收产品项。开发使用单测、协议向量、编译和类型检查。双端安装、网络传播、移动系统生命周期和真实发布统一留到集中验收。

本地回归通过 1,589 项前端测试、841 项 Rust 内核库测试、252 项桌面宿主库测试及 10 项宿主公开接口测试。内核库回归沿用 5 项忽略标记，Windows 进程树超时用例单独执行通过。PR 合并和反馈采纳都已从宿主入口验证到独立审计，重试不增发，篡改凭据会被拒绝。

| 移出项 | 可复查的交付 |
| --- | --- |
| A23 | 新创世按 windowV=1 约束公示窗，回放已有签名规则；投票、单签、多签、撤销与截止边界见 core 的 affair 与 kernel 单测。 |
| A25 | governance.md §4.3 核对 FROST 和参与者逐分量验证，给出 sigSetV=2 格式与兼容门槛。本排期交付选型和设计。 |
| A48 | OrganizationView 返回 isEmptyLeafArchive；退出最后一个成员后显示档案状态；待加入的本地占位记录排除。 |
| A53 | org-join、org-invite、org-record、org-orgsync、community 创世与凭证规格改按 acceptedMemberTypes；community_orgmember_vectors 固定 8 个输入组合及创世 ID。 |
| A65 | stall_tests 注入 S0 网关挂起和 S1 自设备挂起，断言两个请求被取消且 S3 仍向已连接成员发送组织摘要。三项测试通过。 |
| A68 | 未知引用按事务限制在 256 项，每项至多 256 KiB。内存与持久暂存均有去重和淘汰。affairsync 29 项通过。 |
| A71 | android/README.md 列出重建需恢复的 Kotlin 文件；通知辅助对象持 applicationContext。真机通知与 Activity 重建留到集中验收。 |
| A73 | 身份备份移至 kernel/identity/backup.rs，宿主单测移至 kernel/host/tests.rs；原门面路径保持兼容。 |
| A60 | 新投票关闭条件按不同操作者计数；threshold 支持 payload.kind 过滤。旧无标志的计数条件回放不变。 |
| A66 | 旧 pull/share/ack 入站与回退开关已退役。主动同步仅计目标设备真实的摘要尝试和送达数，数据收敛异步进行。 |
| A70 | 延迟外键 COMMIT 失败回滚与连接复用通过单测；SQLite 封装依赖评估见 sqlite-backend.md。 |
| A50、A52 | 内核的组织视图按创世策略给出可加入的成员类型。桌面设置和组织管理插件显示该只读组合，两个创建入口均提示混合组合的客户端版本要求。创世向量覆盖 8 个组合、缺省声明和创世 ID。 |
| A24、A26 | 组织签署策略修订由既有规则授权。管理员在设置页检查保管集中度、传递联署包并应用公示期满的修订；内核核验修订来源和原策略签名。 |
| A27、A29 | 公开组织名片支持扩展字段。索引节点启用状态、覆盖范围与本机过滤条件可配置并持久化。 |
| A30 | 共享开放声明、凭证读门禁，以及按生效声明签名导出名册已经接线。门面回归覆盖重复扩大申请、公示期间沿用旧授权、域身份和隐藏字段；声明与名册可由两位管理员跨副本联署。 |
| A31、A32 | 插件可声明提供和消费的接口并协商兼容版本。快照核查签名、哈希和依据操作；监督插件可在授权后读取。 |
| A43 | 管理员可按当前策略签署本域处置。公示期、精确内容哈希、不同组织、公共集合、重复收件和带签名的历史锚均有回归；成员可从处置历史发起关联申诉。 |
| A49 | 设置页接收设备状态变更；配对和迁移时显示可用全副本设备数量。 |
| A58、A59 | 组织预置应用随策略下发；市场对仓库锚定与内置短名安装包均支持探测和升级；内置通路要求签名清单与包内身份匹配，权限扩大由用户为对应哈希重新授权。 |
| A62、A63 | 安装、更新和插件运行时使用归一化后的平台权限；插件开发文档同步权限与入口。 |
| A64 | 凭证与策略门面覆盖持有人公钥绑定、损坏声明及前一草稿。权限模块覆盖解析、筛选和提示，前端单测扫描退役键与命令。 |
| A67、A69 | 同步合入后仅在本地存证链头推进时重签本机锚。组织查询写入返回真实失败，直达加人后重对账已送达邀请。 |
| A72 | 已签名且未过期的市场公告进入组织集合。每台设备独立核查安装信息；过期及容量淘汰产生可同步墓碑。 |
| A74、A75 | CI 固定 Rust 1.97.1 的 rustfmt，检查修改的 Rust 行。QuickJS 用同步信号替换定时等待；补原始存储原子区段回归和协议评审注记。多端点邮箱保留逐端点检查。 |
| A35、A37 | 预算授权、可核验的贡献被采纳后按版计奖；导出包绑定截止时刻与全套收据，独立 evidence-verify 命令逐项核对原签、授权、单位、兑付销毁、到期与红冲。 |
| A36 | 自举预算采用 3 台独立保管的见证设备。申请至少获得其中 2 台签收后参与排序，按当前有效签收时刻的中位数排列，同值按申请哈希消歧。补到的签收可调整待受理顺序，不足 2 份时保留待见证。授权设备以生效预算为准，其他预算也可选择单设备顺序签收。新供给另绑定受理设备，供应者同意后，由这台设备为有队位的申请签发库存凭证才可交付。 |
| A38、A39 | 双方凭各自预算决议和签名开约，独立账本可交换锁定、交付、净额结算凭证；按单位披露健康度，冻结、盘点、出清均须生效的预算决议。 |
| A40 | spark-operating-ledger 提供组织空间独立的经营账、凭证附件、预算授权分配和可验的只读快照。 |
| A51 | 五项密钥与同步专项覆盖新集合选择加密、成员加入与退出、2/2 联署、子组织代表和独立存储收发。全新设备恢复历史代需要相应的历史授权证据；已有集合继续沿用声明。 |

### 集中实测入口

准备两个独立桌面资料目录、一个 Android 设备、两个测试组织和各自的维护者身份。为稀缺供给准备三台独立保管的见证设备，可复用上述三端。登记客户端版本与插件包哈希，在测试组织内完成下表。保留事务 ID、发布单、包哈希和独立复算报告供复核。

| 路线图验收项 | 操作与通过条件 |
| --- | --- |
| ① 源码与 PR | 从维护者导入的初始镜像读取代码，由另一身份提交带 bundle 或 patch 的 PR。维护者从父项目通告验证并关注 PR；分别验证 bundle 的提交祖先与 patch 系列的基线、结果文件树，第二台设备复算合并回执。 |
| ② 开发事务 | 两个身份在同一议题讨论并表决。断开其中一端，在公示窗口内和窗口结束后分别核对决议状态；重连后逐端复算。 |
| ③ 签名发布 | 以测试发行身份签署包，登记发布并导出存证。另一独立节点核对签名信任链和包哈希，确认缺签或被替换的包无法登记为已验证。 |
| ④ 网络更新 | 发行人明确公开一个不超过 10 MiB 的已签包并做种。第二台设备从发布单接受签名清单，在屏蔽官方 HTTPS 的条件下从 Spark 节点取包、复验摘要并升级；重启后核对版本。另测本地缓存、无可用节点与超过内容层单包上限时的 HTTPS 回退，确认界面注明实际来源，新增权限须由用户确认。 |
| ⑤ 反馈回流 | 正式 Spark 项目由维护者创世，发布构建注入该 ID。新用户检索、关注后提交反馈，另一端仅关注父项目，从签名通告核对子事务 ID 与父引用，再点击验签和关注。发送通告失败时在反馈台账补发。 |
| ⑥ 积分 | 组织先为一个项目批准 PR 合并和需求采纳的相应奖额。用来源插件身份关联组织域身份，分别认领一项已合并 PR 和已采纳需求；验证批准价格后的真实贡献能直接入账，重复申领不增发，批准前的旧贡献无法套用新价格。完成兑付与销毁，分别做一笔到期与红冲。两个副本独立导出流水，按总发行＝在外＋兑付销毁＋到期注销＋从在外撤销的红冲核对，已兑付损失另列。用预算点名三台见证设备，断开一台，核对一份签收时待见证、两份时可排序；重连后对照三端的申请、签收、队位和实际受理结果。另取容量一份、两个申请，隔离两台供应者终端，在两端同时同意受理。确认只有指定设备能签出该份库存，其他端待凭证；补签改排和签发端重启后，凭证仍只对应原订单。 |

组织副本另外用独立设备验证首次邀请、公示、成员加入与退出后的换钥、子组织代表签收、换网后的追赶以及 Android 后台恢复。已入册并获授权的旧设备参与历史恢复，另测仅有现行名册的空设备向用户显示的恢复边界。
