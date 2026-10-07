# 自举插件设计稿交叉评审

> 2026-10-07 ｜ 评审对象：`wiki/product/bootstrap-plugins/` 七份草案 v0.1（project / git-repo / forum / announcement / feedback / kanban / release-management）
>
> 对照权威文档：`code/docs/product/plugins/catalog.md`、`code/docs/product/plugins/plugin-types.md`、`code/docs/product/roadmap.md` 第三节、`code/docs/architecture/affairs/public-topics.md`、`wiki/architecture/community-affairs.md`（§7.2 SDK 已落地能力面为重要基准）。
>
> 本文只做交叉一致性与开放问题收敛，不修改任何被评文档；修法建议以「哪份文档改什么」的形式给出。

## 1. 总体结论

- **总体质量较高，主干口径一致**：七份文档对「无独立 Git 协议层、只读镜像 + PR 子事务 + bundle 附件」「库依赖构建期组合、数据归组合者命名空间」「契约未实现一律 required:false 优雅降级」「append-only + 签名 + 存证」「公告/消息走本地生成的服务号模型」等主干设计与权威文档无冲突，未发现违背 catalog / plugin-types / roadmap / public-topics 硬口径的设计。
- **交叉不一致 11 处**（§2），其中真正会咬人的有三类：① 发版卡片在 MVP 期存在**三个潜在推送源**（project 自推 / release-management 自推 / announcement 手动），撞车且未约定去重；② project.md 与 release-management.md 对**发布包本体的分发路径**说法不一（内容面 blob vs 内核市场/仓库锚定通路）；③ 多份文档的 MVP 主路径依赖 **`sdk.affairs.create` / `onChange` 等 SDK 已落地清单（community-affairs §7.2）中未见的接口**，属于跨文档共同的能力面假设超前。
- **待拍板清单 44 条**（§3，已去重合并）：阻塞自举落地 6 条、需内核侧配合 11 条、可延后 27 条。阻塞类里最紧要的是：阶段⑥验收第⑤条的降级口径拍板、发版卡片责任拍板、`sdk.affairs.create` 与「公开发布」开关的内核门面补齐。
- 组合关系大方向无矛盾（project 以库依赖组合 git-repo / kanban / release-management，四份相关文档口径一致），但 forum.md 声称「项目将以库包复用论坛 UI 组件」在 project.md 中无对应，feedback.md 假设的 `spark.project` 契约接口在 project.md 中无承诺——两处单向声称需对齐。

## 2. 交叉不一致清单

### X1. 发版卡片职责撞车（公告 vs 发布管理 vs 项目）

- **涉及**：project.md §2 流程 5 / §5.2、announcement.md §5、release-management.md §4 降级段 / §5 / §7-4。
- **问题**：MVP 期版本公告卡片有三个潜在来源——project.md 降级口径是「本插件直接经 sdk.messages 推送」；release-management.md 降级口径是「本插件直接 sendAppMessage 自行推版本卡片」；announcement.md 说「两条通道并存不冲突」但未约定去重。当项目工作区（内嵌发布管理库件）与独立安装的发布管理插件同时存在时，同一版本可能推出两张卡片；announcement 契约落地前的「手动起草」又与前两者的自动推送并存。
- **建议修法**：三份文档统一为——MVP 期版本卡片**只由发布管理**（含其被项目组合后的库件形态）推送，以 `releaseRef`/版本号为幂等键；announcement MVP 只做手动公告；project.md §2 流程 5 与 §5.2 的降级措辞改为「经发布管理件推送」。

### X2. 发布包本体的分发路径不一致

- **涉及**：project.md §3.3（「发布包：构建产物 blob 入内容面，包哈希入存证链」）、§8④（「可经内容面拉回发布包」）vs release-management.md §2/§3（发布单只登记资产 URL + sha256，分发执行归内核市场/仓库锚定，资产不入内容面）。
- **问题**：同一「发布包」一边设计为内容面 blob（cid 分发），一边设计为 URL 资产引用 + 内核 plugin-dist 通路。plugin-dist / plugin-release 权威口径是后者。
- **建议修法**：统一为「包本体分发走内核既有通路（plugin-dist 一族），内容面至多作 changelog 与冗余备份」；project.md §3.3「发布包」行与 §8④ 验收措辞按此改写。

### X3. 反馈回流的 MVP 口径强弱不一致

- **涉及**：project.md §5.2 / §8⑤（MVP 降级 = 提示用户手动提交 / 预填草稿确认，「手动路径可走通即算达成」）vs feedback.md §5.1（MVP **主路径** = 零契约直建子事务，手动导出只是兜底②）。
- **问题**：feedback 的设计实际上更强——直建子事务不依赖契约即可满足验收⑤；project.md 仍把「手动确认」当作 MVP 主口径，低估了可行路径，两份文档对同一验收条的达成标准表述不一致。
- **建议修法**：project.md §5.2 / §8⑤ 修订为以「反馈插件直建子事务（sdk.affairs.create + parent 引用）」为 MVP 主口径、手动导出为兜底；这也直接构成 §3 档一第 1 条的拍板依据。

### X4. 论坛被「项目」库依赖组合是单向声称

- **涉及**：forum.md §6（「项目以库包构建期复用本插件的主题/回复 UI 组件与 schema」列为终态方向）vs project.md §5.1（库依赖清单只有代码仓库 / 看板 / 发布管理三件）。
- **问题**：catalog 的措辞是「代码仓库、看板、发布管理**等**」，留有扩展空间，但 project.md 未认领论坛组件这一组合。
- **建议修法**：二选一——project.md §5.1 表加一行「论坛讨论组件（远期候选）」，或 forum.md §6 该行降级为「候选方向，待项目侧认领」。

### X5. `background` 视图类型：一份在用、两份在质疑

- **涉及**：project.md §6（manifest 直接声明 `{ "id": "watcher", "type": "background" }`）vs announcement.md §6 / §9-2、feedback.md §9-5（均指出现行 manifest 视图类型只有 app / message-card，background 线形与生命周期待确认）。
- **建议修法**：project.md §6 补「此类型待确认」的未定项标注；三文档统一挂到 §3 档二第 4 条待拍板。

### X6. `system:exec` 的声明位置不一致

- **涉及**：project.md §6（放在 `requires.capabilities`，permissions 里**没有** system:exec）vs git-repo.md §6（放在 `permissions`，dev-guide 口径：system:exec 是桌面高危权限）。
- **问题**：同一能力两种声明位置；project.md 的 `mobileReadonly` 字段同样非现行 schema。
- **建议修法**：统一进 `permissions`；平台裁剪与 `mobileReadonly` 线形并入 §3 档二第 6 条。

### X7. category 划分不一致

- **涉及**：forum.md §7 manifest `category: "social"`（且同节末尾说仓库声明文件 spark-plugin.json 里又写 `category: "foundation"`——**文内自相矛盾**）vs 其余六份全部 `"foundation"`。
- **建议修法**：自举插件群统一 `foundation`（catalog 定位即基础件），或明确论坛例外并修正 forum.md 文内两处 category 的互相打架。

### X8. affairTypes 注册只出现在 project，生产方不注册

- **涉及**：project.md §6（注册 `project/bug/proposal/pr` 四类，自任「默认打开程序」）vs git-repo.md（独立形态可创建 PR 子事务但 manifest 无 affairTypes）、feedback.md（创建 bug/proposal 子事务，无 affairTypes）。
- **问题**：本身可自洽（生产 ≠ 注册），但「项目未安装时 PR/bug 子事务由谁打开」这一情形三份文档都没写。
- **建议修法**：在 project.md §6 说明后补一句「类型注册由本插件独占，其余插件只生产不注册；未装项目插件时子事务以通用事务视图打开」；git-repo / feedback 各补一句对齐。

### X9. SDK 能力面假设超出已落地清单（跨文档共同问题）

- **涉及**：project.md（`sdk.affairs.create` 创建流程、§6 watcher 用 `sdk.affairs.onChange`、§4 成员页用 `sdk.affairs.publicProfile`）、feedback.md（MVP 主路径 `sdk.affairs.create`）。
- **问题**：community-affairs §7.2 的 sdk.affairs 已落地清单为「关注/取关/列出/提交操作/读日志/读决议/阶梯账龄 + 5 个门面（readRules/snapshotPayload/readExec/orgEffects/applyOrgEffects）」，且明示「创建事务内嵌 UI 流、订阅变更事件」为**未落地项**。`create` 是否可由「提交操作（创世操作）」覆盖、`onChange`/`publicProfile` 是否存在，均需内核侧确认——feedback 的 MVP 主路径押在上面。
- **建议修法**：不改文档，转 §3 档二第 1 条，立项前先向内核侧核实。

### X10. `org:sync` 权限声明不一致

- **涉及**：forum / announcement / release-management 声明了 `org:sync`；project / kanban / feedback 未声明。announcement §9-5 与 release-management §6 已各自挂账「新数据 API 下是否仍需 org:sync 待 dev-guide 统一」。
- **建议修法**：不改文档，统一收敛到 §3 档二第 7 条。

### X11. 看板中间态权威源：kanban 给了建议、project 只是提问

- **涉及**：project.md §9-9（开放提问）vs kanban.md §3.4 / §9-1（明确建议「子事务内签名状态操作」为权威源，并给了理由）。
- **问题**：同一问题两份文档进度不一，读者从 project.md 侧看不到已有建议方案。
- **建议修法**：project.md §9-9 注明「kanban.md §3.4 已给出建议方案，随其拍板」；拍板本身进 §3 档三第 1 条。

另记一处次要差异（不列正式条目）：supportedSpaces 中 git-repo 仅 `["org"]` 而 project 为 `["org","personal"]`——个人空间项目工作区嵌入代码视图时的降级未说明，建议 project.md 补一句「个人空间不含仓库镜像时代码视图显示未启用」。

## 3. 待拍板清单（去重合并，按三档分类）

合并说明：project §9（10 条）、git-repo §9（O1–O9）、forum §10（9 条）、announcement §9（6 条）、feedback §9（7 条）、kanban §9（8 条）、release-management §9（8 条），合计 57 条原始开放问题，去重合并（同题多文档的并一条并注明涉及文档）+ 评审新增 3 条（档一-2、档二-1、档二-6 的 system:exec 半项），共 **44 条**。

### 档一 · 阻塞自举落地（需主账号 / 评审拍板，解锁立项或验收口径）

**1. 阶段⑥验收⑤「反馈回流为开发事务」的达成口径**
- 涉及：project §9-2、forum §10-3、feedback §5.1、announcement §5 / release-management §5 / kanban §5.2（契约降级同源）。
- 候选：(a) project 宽松口径——手动确认提交即算达成；(b) feedback 口径——反馈插件直建子事务（零契约）即达成，手动导出为兜底。
- **推荐拍板：(b)**。直建路径不依赖插件间契约、语义完整（签名 + parent 引用 + 存证齐备），且是验收⑤的本来含义；同步修订 project.md §8⑤（见 X3）。插件间契约（schema 发现 / 预检 / 公告通道 / 积分快照）整体排后续迭代，不作为阶段⑥任何验收项的前置。

**2. 发版卡片推送责任与去重（评审新增，X1）**
- 涉及：project §5.2、announcement §5、release-management §5/§7-4。
- **推荐拍板**：MVP 期版本卡片由发布管理件（含库件形态）唯一推送，releaseRef/版本号为幂等键；announcement MVP 只手动；契约落地后收敛到 announcement 统一通道。

**3. PR 合并治理三件套（采纳决议形态 / 串行合并操作化 / force-push）**
- 涉及：project §9-4、git-repo O6/O7。
- 候选：采纳形态 = 单维护者回执即生效 / delayed-veto 公示 / m/n；串行 = 社区纪律 / 合并锁提示 + 待合并队列；写回 = 禁止非快进 / 允许并保留旧镜像。
- **推荐拍板**：MVP = 单维护者合并回执即生效（规则文档默认模板写明）+ 串行靠纪律与 UI 锁提示 + 禁止非快进写回；delayed-veto 与 m/n 随「合并权治理化」排后续迭代（project §7 已占位）。

**4. 权威仓库初始来源与一次性桥接**
- 涉及：project §9-6。
- **推荐拍板**：由核心维护者执行一次性导入（既有托管 → 首个只读镜像），导入时刻 commit 哈希写入创世 `extra`；工程排期随插件群立项一并定。

**5. 七插件英文仓库 id 与开发排期统一**
- 涉及：git-repo O9、forum §10-9、announcement §9-6、feedback §9-7、release-management §9-8（project/kanban 随附）。
- **推荐拍板**：立项会一次性把占位 id（spark-project / spark-git-repo / spark-forum / spark-announcement / spark-feedback / spark-kanban / spark-release-manager）转正并定排期，避免各文档分别漂移。

**6. 发布核验的 MVP 口径（本机导入复算是否覆盖验收③）**
- 涉及：release-management §9-2 前半。
- **推荐拍板**：覆盖。验收③的要件是「签名发布 + 包哈希入存证链」，验签信任链与内核市场一致 + 发布单 governance 集合入链即达成；在线抓取复算（network:fetch）非验收要件，排档二-8。

### 档二 · 需内核侧配合（协议 / SDK / 壳层补规格或接口；★ = 同时阻塞自举）

**1. ★ 事务创建与变更订阅的 SDK 门面确认与补齐（评审新增，X9）**
- 涉及：project（create / onChange / publicProfile）、feedback（create 主路径）。
- **推荐拍板**：立项前先核实 `sdk.affairs.create` 是否已被「提交操作」覆盖，缺则内核优先补 create（affair-wire 线形已在）与 onChange 订阅；publicProfile 无则成员页降级为阶梯名册原样呈现。

**2. ★「公开发布」开关与元数据发布通路对插件暴露**
- 涉及：project §9-3。
- **推荐拍板**：`sdk.affairs.create` 增公开发布声明位（或独立 publish 接口），复用已落地的 C10 `indexer_publish_meta` 通路；community-affairs §8 已定「declareCollection 增公开发布开关为参数化扩展」，内核门面照此补。

**3. ★ manifest 库依赖声明字段 + SBOM 线形 + 库包双产物工具链**
- 涉及：project §9-1、kanban §9-2、release-management §9-6。
- **推荐拍板**：manifest 增 `libraries: [{ repo, commit, hash }]`（仓库锚定，与 plugin-types 既定口径一致），安装时渲染 SBOM；monorepo 双产物（安装包 + npm/git 库包）构建约定随工具链一期落地。

**4. `background` 视图类型的线形与生命周期（X5）**
- 涉及：project §6、announcement §9-2、feedback §9-5。
- **推荐拍板**：确认 background 视图类型合法化（QuickJS 后台运行时已有先例），三插件的通知监听统一走它；确认前 MVP 一律用「插件加载时补发 + 节流」降级（announcement §3 已有完整节流设计，可复用）。

**5. ★ 镜像清单（仓库描述符）的载体与发布通路**
- 涉及：git-repo O1。
- 候选：(a) 项目议题内的签名事务操作；(b) 内容面签名清单 blob。
- **推荐拍板：(a)**。清单即账本信息，进事务操作日志天然获得签名链 + 存证 + 复制面分发，无需新通路。

**6. 平台权限裁剪与 system:exec / mobileReadonly 声明线形（X6）**
- 涉及：git-repo O5、project §6（评审并入）。
- **推荐拍板**：权限统一进 `permissions`；按平台裁剪（或拆包）与 mobileReadonly 字段线形由分发规格一并补。

**7. `org:sync` 权限必要性统一口径（X10）**
- 涉及：announcement §9-5、release-management §6、forum §4（现状使用者）。
- **推荐拍板**：dev-guide §5 与新插件数据 API 文档对齐后，七插件统一加或统一去。

**8. 在线核验编排的 `network:fetch` 申请口径**
- 涉及：release-management §9-2 后半。
- **推荐拍板**：允许发布管理（桌面限定）申请该高危权限，安装授权时明示；移动端降级为「只做登记、委托桌面端成员核验」。

**9. SDK 运行信息只读字段（环境信息采集）**
- 涉及：feedback §9-1。
- **推荐拍板**：桥握手 ctx 注入 appVersion / platform / 壳版本（壳层小改）；注入前 MVP 用户手填版本号。

**10. 「组织默认启用插件」机制（公告全员可达边界）**
- 涉及：announcement §9-1（影响验收④通知侧的实际到达率）。
- **推荐拍板**：组织策略增「预置插件清单」（组织管理/壳层能力）；机制落地前 MVP 以组织内安装引导文案缓解，公告验收按「已装插件成员」口径执行。

**11. ★ 仓库锚定通路的更新探测缺口**
- 涉及：release-management §9-4（plugin-release.md 已知限制：checkForUpdates/upgrade 只认内置目录）。
- **推荐拍板**：验收④「用户经 Spark 网络收到更新」走内置目录签名链路；仓库锚定探测补全进内核 backlog，若阶段⑥想主打仓库锚定通路则须内核优先修。

### 档三 · 可延后（不阻塞 MVP，开工后择机拍板；均附推荐口径）

1. **看板中间态权威源**（project §9-9 + kanban §9-1，X11）——推荐采纳 kanban 建议：子事务内签名状态操作为权威源；组合交互版开工前拍板即可。
2. **移动端写边界**（project §9-5 + git-repo O4）——推荐 MVP 移动端整插件只读（讨论/子事务提交也不放开），与 catalog「移动端只读」口径一致；按能力粒度声明随档二-6 细化。
3. **项目文档是否进事务决议**（project §9-7）——推荐不进；重要文档定稿可手动发起决议操作。
4. **子事务类型开放集 + 原生卡片升级类型来源**（project §9-8 + kanban §9-7）——推荐未预设类型显示为通用子事务；原生卡片升级时由用户选类型。
5. **项目生命周期终态**（project §9-10）——推荐 MVP 只做「归档 = 停止公开索引 + 镜像/文档只读标注」，完整语义随事务协议补。
6. **镜像打包粒度**（git-repo O2）——推荐逐 Git 对象散 blob（增量天然、复用度高），大仓库体验排后续。
7. **附件体积上限**（git-repo O3）——推荐设提示阈值（如 10MB）与拆分建议，硬上限复用内核体积卫生机制。
8. **仓库与议题从属字段**（git-repo O8）——推荐 MVP 一议题一仓库，更名/迁移表达排后续。
9. **论坛正文格式**（forum §10-1）——推荐 MVP 纯文本，markdown 随渲染选型后续加。
10. **forum_topic_events 是否 governance:true**（forum §10-4）——推荐 append-only 即可（它是内容管理动作非决议）。
11. **板块治理权限来源**（forum §10-5）——推荐 MVP 读名册管理员角色，版主权排门槛插件体系就位后。
12. **通知噪音与节流**（forum §10-6 + kanban §9-8）——推荐论坛「回复不通知、仅新主题通知」，看板只做最少事件集；真实使用后校准。
13. **移动端长文写作**（forum §10-7）——随移动端表单适配一起做，不单独拍。
14. **append-only 下删除诉求的 UI 表达**（forum §10-8）——推荐「关闭 + 隐藏」事件 + 提交时如实告知不可收回（feedback 的公开性明示横幅是现成范式）。
15. **反馈默认目标议题冷启动发现**（feedback §9-2）——推荐内置 Spark 议题 affairId 常量 + 公共目录搜索 + 邀请链接三路兜底。
16. **反馈去重边界**（feedback §9-3）——推荐契约 preflight 只给线索、合并永远人工，UI 上向用户解释此边界。
17. **组织空间内测反馈的提交身份**（feedback §9-4）——推荐提交身份 = 操作者个人域身份（关注即副本语义），组织内测时目标 = 组织内项目议题。
18. **刷反馈克制**（feedback §9-6）——推荐客户端每日提交数温馨提示，硬门槛归目标议题规则文档，本插件不设。
19. **状态操作权限的规则文档表达位**（kanban §9-3）——推荐规则文档 schema 增「状态操作权限」字段（随协议批次），MVP 固定 = 写权集合成员。
20. **卡片与子事务基数**（kanban §9-4）——推荐按 kanban 起草口径确认（子事务→多看板允许，原生卡片→单一子事务）。
21. **列—状态映射声明位置**（kanban §9-5）——推荐 MVP 放看板配置（插件集合），对外一致性诉求出现时再评估进规则文档。
22. **列内手动排序同步语义**（kanban §9-6）——推荐维持 MVP 的 local 视图偏好，不升级。
23. **发布权 / 公告权集合的初始化与演化**（announcement §9-3 + release-management §9-5）——推荐 MVP 管理员初始化直改；发布权（供应链敏感）的后续变更挂组织治理事务，排「规则挂事务」迭代。
24. **releaseRef 引用线形**（announcement §9-4 + release-management §9-7）——推荐 releaseRef = 发布单集合记录 id（字符串自由字段，展示级），契约落地后升级为类型化引用。
25. **版本上报机制**（release-management §9-1）——推荐 opt-in 专用集合上报 + 分布视图如实标注非全量；MVP 只做骨架。
26. **撤回的内核侧语义（撤回清单）**（release-management §9-3）——推荐提协议守护 backlog；MVP 撤回 = 组织内登记 + 公告告知，已安装用户不回滚。
27. **论坛与 affair 容器的边界与迁移**（forum §10-2）——推荐 MVP 独立 forum_* 集合不动，数据结构按议题客户端方向预留，迁移问题等内核 affair 容器全量落地后再议。

## 4. 各文档单项简评

- **project.md**：核心文档，机制依据最扎实（规则文档、阶梯、公示期诚实呈现均贴权威口径），与 roadmap 验收逐条对照的 §8 是七份中最好的验收写法。主要欠账：SDK 能力面假设超前（X9）、发版卡片与发布包分发两处与兄弟文档撞车（X1/X2）、`system:exec` 声明位置与 `background` 视图先行使用未确认线形（X5/X6）。
- **git-repo.md**：边界声明清晰（「无协议层是设计要点」），PR 子事务操作集（pr.open/update/review/merged/closed）定义是七份中最细的事务语义设计，验收可执行。欠账：O1 镜像清单载体是阻塞性内核对齐项；作为库被组合与作为独立应用双形态下 affairTypes 注册口径未写（X8）。
- **forum.md**：从 spark-example 源码逐项做复用评估（§5）是独有亮点，演化纪律真实可查；但对 affair 容器的定位略摇摆（既是独立讨论区又是「议题客户端演化母体」），且「被项目库组合」是单向声称（X4）；category 文内自相矛盾（X7）。
- **announcement.md**：对「应用消息不走网络、同步的是数据不是消息」的把握准确，限流/幂等/补发设计最完整（§3），全员可达边界的自我揭短（§9-1）诚实。欠账：与 release-management 的发版卡片分工在 MVP 期撞车（X1）；background 依赖与 project 口径不一（X5）。
- **feedback.md**：回流三层路径（直建/兜底/契约）设计是全场对「契约未实现」最干净的回答，实际上把验收⑤从「降级达成」拉回「正路达成」（X3）；数据主权（台账只是指针）与隐私纪律（附件 opt-in + 不可收回明示）到位。欠账：MVP 主路径押在未确认落地的 `sdk.affairs.create` 上（X9）；默认目标议题冷启动依赖 indexer 覆盖度这一已知受限项。
- **kanban.md**：「权威状态只有一个来源、看板只持有呈现与编排数据」的原则与绑定记录/自动绑定设计是自举插件群中最完整的数据分层；中间态权威源不仅提了问题还给了带论证的建议（§3.4），是开放问题写作的范本。欠账：独立形态与组合形态的权限归属（affairs:* 由组合者声明）写得清，但与 project 只读看板 MVP 的衔接细节（列映射来源）依赖档三-21 的拍板。
- **release-management.md**：与已落地权威文档（plugin-release / plugin-dist / 存证导出核验）的对齐最严密，「本插件只验不签、不持有私钥」的边界正确，「登记值不是新信任源、是把构建侧承诺钉进存证链」的表述精确。欠账：与 project.md 的包分发路径说法不一（X2）、发版卡片撞车（X1）、验收④的通路选型踩仓库锚定探测缺口（档二-11）。
