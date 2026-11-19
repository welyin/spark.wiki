# 待实现清单：产品已明确、实现未做

> 工作记录（非正式分册）。只登记"**产品方向已拍板，但代码 / 工程尚未落地**"的事项；
> 还在争论的问题在 [open-questions.md](open-questions.md)。
> 按 docs 文档结构（foundation → community → affairs → economy → plugins）排序；
> 事项完成后移出本表（**整行删除、不重新编号**——编号被附一 Q 表与 docs 交叉引用），并在文末校对记录留痕（代码路径 / commit）。
> 文末两个附录：**已决与不要做**（拍板留痕，防重新提议被否决机制）、**影响面映射**（交架构师任务包索引）。

## foundation 底座

（本区 6 条（#1–#6）已全部落地移出，核实依据见文末「2026-10-09 校对记录」。）

## community 共同体

| # | 事项 | 产品定义出处 | 当前实现状态 | 登记 |
| --- | --- | --- | --- | --- |
| 17 | **内置界面插件化（聊天 / 通讯录 / 组织管理 / 文件 / 应用市场）**：五个默认内置界面全部抽为可整体替换的独立插件（数据全在内核：DM 底座与通讯录数据、组织数据、文件 blob、分发验签）；完成后壳层只剩空间切换器与设置骨架；群聊未来在聊天插件内实现（属插件自身演进，不进 Spark 里程碑） | `communication.md`（code 仓库 docs/product/community/communication.md）；`catalog.md`（code 仓库 docs/product/plugins/catalog.md）（2026-09-07 拍板） | **部分完成**：聊天 / 通讯录已为默认内置插件（`spark-chat` / `spark-contacts` .spkg + 壳层 BuiltinAppHost，35d665b A18-A20）；组织管理 / 文件 / 应用市场仍内置 `code/app/src`（OrgSettingsPanel 等组件、AppsPage；catalog 标"内置（插件化重构中）"） | 2026-09-07 |
| 26 | **成员记录加类型字段（个人 / 组织）+ 加入协议按创世策略声明验证成员类型**（内核改造，含 UI 成员列表类型标记、邀请流程分流）；架构任务 A50 | `model.md`（code 仓库 docs/product/community/model.md） 修订节（2026-09-10 组织 / 共同体合并决策） | **部分完成**：内核已落地——`org/types/member.rs` `kind` 字段（org-genesis §3.2）+ `genesis.rs` `enforce_member_kind` 加入 / 共同体邀请验证（35d665b / 186f7a2）；UI 成员列表类型标记未见（app 侧无 memberKind 引用，2026-10-09 核实） | 2026-09-10 |
| 27 | **副本健康度改按全副本设备计数**：内核 replica / health 计算与 UI 提示口径迁移，组织成员代理口径退役；架构任务 A51 | `membership.md`（code 仓库 docs/product/community/membership.md） §四修订（2026-09-10 拍板） | 未做（2026-10-09 核实：`core/src/org/replica.rs` 仍按（成员 × PC 设备）履职对计数，未迁移到 docs 的全副本设备口径） | 2026-09-10 |
| 28 | **创世策略新增"接受的成员类型"声明字段与默认模板**（叶 = 仅个人、共同体 = 仅组织）、创建 / 设置 UI；架构任务 A52 | `model.md`（code 仓库 docs/product/community/model.md） 修订节（2026-09-10 组织 / 共同体合并决策） | 未做（2026-10-09 核实：GenesisPolicyRecord 无"接受的成员类型"声明字段，现为 domain_type 硬编码矩阵 `genesis.rs` `enforce_member_kind`；创建 / 设置 UI 未做） | 2026-09-10 |
| 38 | **系统未读徽标 / 标题前缀聚合面上移壳层**：壳层基于内核会话快照（`messages.*` 命令域已有的会话列表 / 未读字段）自行聚合未读并维护系统徽标与窗口标题，不依赖任一聊天插件在场（换插件角标语义不变）；落地前插件版聊天迁移期无系统角标（communication §三缺口清单已补记） | spark-chat 评审（2026-10-07，U3 / R5）；`communication.md` §7.1 | 未做 | 2026-10-10 |

## affairs 事务

| # | 事项 | 产品定义出处 | 当前实现状态 | 登记 |
| --- | --- | --- | --- | --- |
| 7 | **决议事务存留两层结构**：决议结论锚定组织存证链（内核保证）+ 事务本体组织自选保留策略 | `affair-model.md`（code 仓库 docs/product/affairs/affair-model.md） §复制"例外层"（2026-09-07 正文落笔）；[Q10](open-questions.md) 已决（否决强制副本） | **部分落地**：决议结论 `evi:resolution` 存证条目已锚组织存证链（35d665b A21，`core/src/affair/effect.rs`）；事务本体组织自选保留策略未做 | 2026-09-06 |
| 19 | **中心化决策结构的密钥保管提醒**：组织配置中心化决策结构（如单管理员独断）时，向掌权者明确提示密钥劫持风险与保管纪律（生物识别 / 芯片隔离 / 助记词备份引导） | `governance.md`（code 仓库 docs/product/affairs/governance.md）"权力越集中，钥匙越要看好"（2026-09-07 拍板） | 未做 | 2026-09-07 |
| 20 | **治理模型重构：单点禁令 → 公示延迟禁令**：内核从"章程级必须集体决策"改为"公示 + 延迟生效 + 留痕（唯一硬约束）"，决策结构由组织策略声明、内核确定性求值；wiki 规格与代码同步重构（`wiki/architecture/community-affairs.md` §4.5"单点禁令/延迟否决解锁硬校验"、`org-signature`、`affair` 规格；代码 `org/sigset.rs` 策略求值与合入侧校验） | `governance.md`（code 仓库 docs/product/affairs/governance.md） 透明与延迟禁令节（2026-09-07 拍板 = A） | 未做；现状代码按单点禁令硬校验实现（2026-10-09 核实：`core/src/affair/rules.rs:143/324` multisig m<2 拒绝仍在，与 governance.md"决策结构自由声明、独断亦可"口径冲突，待重构） | 2026-09-07 |
| 21 | **门限签名设计与实现**：可识别门限方案选型（**签名者可溯 = 硬前提**：谁参与了签名必须可查，不满足宁可不做）→ 设计一次到位 → 实现 + 向量测试。核心价值 = 组织对外单一稳定公钥（外部系统不懂 Spark 语义也能验签，对外交互场景）；策略语言需支持**分片分布声明**（哪些人持有分片、阈值多少）。签名形式集合 = anyAdmin / mOfN / threshold，组织策略自选 | `governance.md`（code 仓库 docs/product/affairs/governance.md） 组织签名节（2026-09-07 拍板：保留并做出来，不搞远期预留） | 未做；现状仅 `sigSetV` 版本字段预留（`credential/types.rs:188`；spark-threshold-vouch 是插件层门限担保，非内核门限签名） | 2026-09-07 |
| 22 | **自我审查机制落地**：① 个人内容过滤规则（关键词 / 来源屏蔽 / 分类）——客户端 / 插件实现，内核零改动；② 组织域内容处置操作（折叠 / 移除本域内容，公示 + 留痕 + 可申诉）；③ indexer 索引侧过滤 | `public-topics.md`（code 仓库 docs/product/affairs/public-topics.md） 自我审查节（2026-09-07 拍板：内核不做内容理解，判断归人 / 组织 / 插件） | **部分完成**：① 个人内容过滤规则已落地（spark-chat `filter-rules.ts` + FilterSettings.vue，35d665b A20）；② 折叠已有（affair Moderate/fold op + 主持人展示层折叠）、移除本域内容未做；③ indexer 索引侧过滤未做 | 2026-09-07 |
| 32 | **participation 阶梯门槛的内核强制**：内核 op 入站链与关闭条件计数路径均不按阶梯门槛过滤（仅 ladderParams 静态检查），门槛只靠客户端收敛——绕过 UI 的客户端可任意投票入日志，§5.5「门槛必须可验证」落空一半；spark-affairs 侧已先在计票层按名册过滤缓解（planResolution，21322b2），内核强制点需单独立项 | `wiki/architecture/community-affairs.md` §5.5；spark-affairs 评审（2026-10-07，待核 1 / S10） | 未做（2026-10-10 核实：`core/src/affair/rules.rs:400-402` 仅静态检查，op 入站链无阶梯卡点） | 2026-10-10 |
| 33 | **applyOrgEffects 回执写入门禁口径拍板**：回执写入是否要求调用方为目标 org 的成员 / 管理员（当前仅 affairs:write 桥权限 + 本机 `org:effectrcpt:` 留痕）；维持现状则回执对外证明力文案统一按「本机受理留痕」降级（wiki/community-affairs §7.2 注记与 spark-affairs UI 已先行降级，2026-10-10） | spark-affairs 评审（2026-10-07，待核 5 / P5） | 待拍板 | 2026-10-10 |

## economy 经济

| # | 事项 | 产品定义出处 | 当前实现状态 | 登记 |
| --- | --- | --- | --- | --- |
| 8 | **经济内核**：积分发行 / 兑付销毁 / 发行恒等式 / 兑付单状态机（2026-10-10 恢复，与自举插件并行） | `economy/`（code 仓库 docs/product/economy/） 五篇；`roadmap.md`（code 仓库 docs/product/roadmap.md） §七 | 积分发行、兑付、导出复算与跨组织操作已通过离线回归。自举组织采用三台设备多数见证，等待多端集中实测 | 2026-09-06 |

## plugins 插件

| # | 事项 | 产品定义出处 | 当前实现状态 | 登记 |
| --- | --- | --- | --- | --- |
| 9 | **插件间契约**（业务插件只读接口 + 监督驾驶舱聚合） | `plugin-types.md`（code 仓库 docs/product/plugins/plugin-types.md）（自承设计草案） | 契约协商与签名快照已有实现，直建子事务等自举降级路径保留 | 2026-09-06 |
| 23 | **治理策略引用插件契约发布物**：数据持有插件按契约发布可锚定数据快照（插件签名 + 存证锚 + 时点），策略文本声明引用为资格 / 权重输入（股权加权等）；求值器验证来源 / 完整性 / 时点（快照须早于决议开始），不理解数据语义。**不设"求值器直接读插件集合"的通道**（2026-09-07 拍板） | `governance.md`（code 仓库 docs/product/affairs/governance.md） 决策结构条；`plugin-types.md`（code 仓库 docs/product/plugins/plugin-types.md） 契约节 | 未做；依赖插件间契约（#9）与策略引擎接线（#20） | 2026-09-07 |
| 24 | **代码仓库工作流落地（取消独立 Git 协议层）**：项目仓库经内核文件同步分发为**只读镜像**；桌面随代码仓库应用安装本地 git CLI、移动端 isomorphic-git 只读；PR = 子事务 + bundle / patch 附件（blob）；维护者本地合并、串行约定；**wiki 侧 Git over P2P 独立协议层设计作废重订** | `public-topics.md`（code 仓库 docs/product/affairs/public-topics.md）（2026-09-07 拍板：写从协议问题变为制度问题） | **产品设计已拍板**（wiki/product/bootstrap-plugins/git-repo.md v0.2 + decisions.md 档一-3/档一-4/档二-5：单维护者回执合并、一次性导入+哈希入创世、镜像清单=签名事务操作）；实现未启动（代码仓库应用插件 / PR 子事务 / git CLI 工具链落地未做） | 2026-09-07 |
| 25 | **插件库包机制与构建工具链**：库包角色（纯代码、无数据域、不单独运行）；manifest 依赖声明以仓库地址 + commit/哈希为准（不以包注册中心名为准）；构建工具链双产物（安装包 = 全量依赖打进 + SBOM + 锚定签名；库包 = npm 包 / git 仓库引用，Spark 不自建包仓库）；安装时依赖树展示 | `plugin-types.md`（code 仓库 docs/product/plugins/plugin-types.md） 组合节（2026-09-07 拍板：组合 = 构建期代码复用，不是 iframe 拼装） | 未做；**2026-10-09 拍板**：manifest 增 libraries 仓库哈希锚定 + SBOM 渲染（档二-3），随架构 A33 落地 | 2026-09-07 |
| 10 | **里程碑业务插件**：自举 6 个 + 小区自治 10 个（MVP 铁三角 = 签名表决 + 公共账本 + 信息公示优先） | `plugins/catalog.md`（code 仓库 docs/product/plugins/catalog.md） | 自举线七件 MVP 全部实现并评审合入（2026-10-09：project/git-repo/forum/announcement/feedback/kanban/release-manager），待两节点真机验收；小区自治线未启动 | 2026-09-06 |
| 11 | **手机屏幕手写签字**：投票 / 签名征集场景在手机屏上手写签名并随事务存证（MVP 签名表决插件的组成部分；业委会场景实名签字的配套） | Q05 拍板时用户提出（2026-09-06） | 未做 | 2026-09-06 |
| 29 | **公开发布开关对插件暴露**：`sdk.affairs.create` 增公开发布声明位（或独立 publish 接口），复用已落地的 C10 `indexer_publish_meta` 通路；community-affairs §8 已定「declareCollection 增公开发布开关为参数化扩展」口径 | `bootstrap-plugins/decisions.md` 档二-2（2026-10-09 拍板） | SDK 和议题/项目创建页已支持公开发布选择 | 2026-10-09 |
| 30 | **组织预置插件清单机制**：组织策略增「预置插件清单」（组织管理 / 壳层能力），解决公告全员可达边界；机制落地前 MVP 以组织内安装引导文案缓解，公告验收按「已装插件成员」口径执行 | `bootstrap-plugins/decisions.md` 档二-10（2026-10-09 拍板） | 组织策略与应用空间已支持预置应用，公告触达按已装插件成员验收 | 2026-10-09 |
| 31 | **SDK 运行信息注入**：桥握手 ctx 注入 appVersion / platform / 壳版本（壳层小改）；注入前 MVP 用户手填版本号 | `bootstrap-plugins/decisions.md` 档二-9（2026-10-09 拍板） | 未做（对应架构 A57） | 2026-10-09 |
| 34 | **SDK 补 `identity.publicKey` 只读查询面**：消除 spark-affairs `ensureActor` 以一次签名调用（`spark-affairs:actor-probe`）探测公钥的副作用（多触发一次 identity:sign 使用时询问语义） | spark-affairs 评审（2026-10-07，S8 / §2.4） | 未做 | 2026-10-10 |
| 35 | **indexer 目录查询面进桥 / SDK**：`plugin_affairs_indexer_directory/query` 已注册 Tauri 命令（`app/src-tauri/src/lib.rs`）但未进桥 dispatcher / `sdk.affairs`，公共目录「能查的命令在内、插件够不着」；与 #29 发布开关配套（发布 + 搜索才构成公共目录闭环） | spark-affairs 评审（2026-10-07，S9 / 待核 4）；`bootstrap-plugins/project.md` §9.3 | 议题、项目、反馈已接公共索引搜索；可按经发布人授权的地址获取签名创世，或导入邀请后关注 | 2026-10-10 |
| 36 | **个人 / 公共身份签名面（平台拍板）**：插件以用户个人身份签名（而非插件域身份）的 SDK / 内核面；决定「一人一票 = 一人」语义与公共履历承诺能否成立。spark-affairs 的 identityMode 开关已于 2026-10-10 移除（名不副实，载荷自报标签无密码学效力），本面落地前各插件不得再引入同类开关 | spark-affairs 评审（2026-10-07，P3 / 待核 3）；前轮评审 community-sdk-shell-plugins-review 阻塞 3 遗留 | 待拍板 | 2026-10-10 |
| 37 | **affair-ui 共享库件抽取**：讨论流时间线、阶梯名册、决议状态呈现、按创世关注等展示层按 plugin-types 库依赖机制抽为共享库包（纯代码无数据域），spark-affairs 与 spark-project 构建期复用，防两套平行实现漂移；spark-affairs 的 model.ts 视图映射与子组件（AffairLadderCard / AffairResolutionCard 等，2026-10-10 已拆分）是首批候选内容 | spark-affairs 评审（2026-10-07，R3.2）；依赖 #25 库包机制 | 未做 | 2026-10-10 |
| 39 | **应用会话迁入聊天插件的 SDK 契约**：SDK 需补「聊天应用代管全部应用会话」数据面（appList / appMarkRead / appDeleteConversation 等；现有 listAppMessages 只服务本插件自己的服务号），先补契约再按 communication §4.2 把应用会话列表从壳层挂载区迁入 spark-chat | spark-chat 评审（2026-10-07，U4 / R6.2）；`communication.md` §4.2 | 未做 | 2026-10-10 |
| 40 | **SDK 通讯录事件面带空间标识**：`sdk.contacts.onChanged` 载荷增 `{scope:'personal'} \| {scope:'org',orgId}`（或拆 onPersonalChanged / onOrgChanged），桥侧按内核事件来源填充；spark-contacts sdk-host 的一变双发伪事件合成（ContactsSynced + OrgSynced 双重全量重拉）随之删除 | spark-contacts 评审（2026-10-07，U2 / R5） | 未做 | 2026-10-10 |
| 41 | **名片解析内核化**：SDK 增 `contacts.parseCard(text)`（四种格式解析 + 地址裁剪 + 签名名片验签，复用内核 `sort_addresses` / `trim_qr_addresses` 唯一权威实现）；spark-contacts card.ts 解析面届时删除，`sendRequest` 入参 peerId / addresses 由内核从名片原文自行提取（插件只递原文）；落地前需拍板内核 `contact_send_request` 对插件上行寻址的信任 / 校验口径（评审待核 2） | spark-contacts 评审（2026-10-07，U3 / R3） | 未做 | 2026-10-10 |
| 42 | **插件与壳层的构建期 / 类型双漂移面收敛**：plugins/* 的 vite alias 与 package.json 锚定 `app/node_modules` 深路径（app 依赖升级静默击穿全部插件构建）+ 壳层 DTO 本地同形拷贝双写（各插件 host-types.ts）；随 #25 库包机制 / 构建工具链一并收敛 | spark-chat 评审 S4、spark-contacts 评审 U5（2026-10-07）；依赖 #25 | 未做 | 2026-10-10 |
| 43 | **内置插件发行口径拍板**：内置插件是否约定随壳层升级、不走插件自更新通道——拍板后统一处理 manifest `package.updateManifestUrl` 空串（spark-chat / spark-contacts；ai-chat / spark-moments 已填仓库清单 URL） | spark-chat 评审（2026-10-07，S3 / 待核 4） | 待拍板 | 2026-10-10 |
| 44 | **沙箱 iframe 平台能力实测清单**：`sandbox="allow-scripts"` 下 `navigator.clipboard.writeText` 与 Blob `anchor.download` 在 WebView2（Windows）/ WKWebView（macOS）/ Android WebView 的实际放行行为（spark-chat FilterSettings「沙箱内可用」注释断言需实测背书；spark-contacts 复制邀请码已有 try/catch 兜底）；含 spark-contacts 移动壳加载路径走查 | spark-chat 评审待核 1、spark-contacts 评审待核 1 / 4（2026-10-07） | 未做（待实测） | 2026-10-10 |
| 45 | **消息 id 前端生成的碰撞口径**：多设备同毫秒并发发送的 `m{ts}-{seq}` 碰撞下，内核幂等去重对「同 id 不同内容」的处理（丢弃 / 拒绝 / 覆盖）需核实并视危害升级（seq 每页面会话复位）；必要时 id 生成改 uuid 或内核分配 | spark-chat 评审（2026-10-07，S1 / 待核 5） | 待核 | 2026-10-10 |
| 46 | **插件实例跨账号生命周期核实 + 插件分类体系文档**：① 壳层登出 / 切换账号是否保证销毁全部插件 iframe——若是，`resetMessagesCache` / `resetFilterRulesCache` 无运行态调用方不构成跨账号泄漏；若否，则为跨账号消息缓存残留（隐私问题，需升硬伤）；② `foundation` 分类预期用途无文档定义，spark-chat 等内置基础应用是否归 `foundation` 待分类体系文档确认 | spark-chat 评审（2026-10-07，S6 / 待核 2、S8 / 待核 6） | 待核 | 2026-10-10 |
| 47 | **spark-minichat 端到端验收补全**：以真实 .spkg 走完「市场 / 侧载安装 → 读写同一数据」整链路（目前仅渲染进程双桥单测 builtin-chat-data-sharing）；打包脚本入口核实（plugins/scripts 通用 build-plugin-package.mjs 是否支持 minichat）；组织空间会话在样例 UI 的实机走查 | spark-minichat 评审（2026-10-07，待核 1 / 2 / 3） | 未做 | 2026-10-10 |
| 48 | **spark-contacts bundle 瘦身**：产物 2.1 MB（Element Plus + jsQR 全量打进）按需引入或评估轻量组件库 | spark-contacts 评审（2026-10-07，S2） | 未做（低优先级） | 2026-10-10 |
| 49 | **ai-chat 双实现收敛与记忆口径统一（U2/R4 全量）**：插件内聊天改为复用 bot 会话（收发都走内核消息），`service.ts` 的 provider 注册表退役（消除与 background.ts 的双份后端调用实现）；主聊天窗口路径从内核会话历史取最近 N 条构建 messages 上下文（openai/ollama 记忆对齐 codebuddy 的 session resume），需内核向 QuickJS 后台暴露会话历史只读面。UX 形态与内核 API 面均需拍板。**已做部分**（2026-10-10）：两侧 SSE/Ollama 解析器口径由 `plugins/ai-chat/tests/backend-parity.test.ts` 双端锚定；codebuddy 会话续接改 resume-first 自愈（S5 消化） | ai-chat 评审（2026-10-07，U2 / R4） | 待拍板 | 2026-10-10 |
| 50 | **SDK 内核加密 secret 存储能力（平台级）**：插件持引用、内核保管明文、使用时由内核注入请求头；ai-chat 为首个消费方（现状兜底：apiKey 拆 `scope:"local"` 机密集合 + https 强制 + 日志纪律，评审 R1.1–1.5 已落地） | ai-chat 评审（2026-10-07，R1.6） | 待拍板 | 2026-10-10 |
| 51 | **org 空间 bot 会话可达性核实（一般化）**：其他成员能否向 `bot:{pluginId}:*` 会话投递消息——个人空间已证不可（`core/src/message/inbound_dm/chat.rs:186-194`，对端消息一律按 from 推导会话），org 空间会话模型未逐行核实；若可达，codebuddy 类 exec 后端构成对 bot 宿主机的远程 prompt-injection→exec 驱动面。对一切在 org 空间跑后台 bot 的插件普遍成立（ai-chat 已收敛 personal 空间而豁免，spark-example 等仍在 org） | ai-chat 评审（2026-10-07，待核 1） | 待核 | 2026-10-10 |
| 52 | **sled 静态加密（平台级）**：插件文档与 local scope 机密集合落盘为明文（仅身份文件有 scrypt 加密）；apiKey 已保证不出本机（#50 前置兜底已落地），静态加密属纵深防御，若有内核计划可重估优先级 | ai-chat 评审（2026-10-07，待核 4） | 待拍板 | 2026-10-10 |
| 53 | **spark-feedback 内置 Spark 议题创世与常量回填**：`BUILTIN_SPARK_AFFAIR_ID` 现为占位空串（`code/plugins/spark-feedback/model.ts:33`），档三-15 三路兜底的「内置路」生效前提 = Spark 自身议题创世后回填常量；回填前自动降级到「已关注议题 / 公共目录搜索」两路（搜索路待 #35） | `bootstrap-plugins/decisions.md` 档三-15；spark-feedback 评审遗留 | 发布构建可注入 SPARK_PROJECT_AFFAIR_ID；等待维护者签发正式议题并随正式发布验证 | 2026-10-10 |
| 54 | **spark-forum 后续项**：① 回复验签入口（主题验签徽标已有，回复楼层缺验签 UI 入口；forum.md 主题详情页口径含验签徽标）；② 通知台账「发送 ↔ 标记已送达」双轮并发瑕疵复核（A61 迁 sdk.data local 后仍需核并发安全） | `bootstrap-plugins/forum.md`；spark-forum 评审建议 | 未做 | 2026-10-10 |
| 55 | **spark-kanban 后续项**：① `listAffairCards` O(N) 全日志读 → 提 SDK backlog（readGenesis / 创世摘要查询出口）；② 多终态列映射（档三-21 列—状态映射的扩展，设计迭代）；③ 状态操作排序冗余简化（代码质量项）；④ 查询上限的分页 / 检索（forum / release-manager 同口径，当前视图层已加「仅显示最近 N 条」如实标注兜底） | `bootstrap-plugins/kanban.md`；spark-kanban 评审建议 | 未做（截断标注已落地） | 2026-10-10 |
| 56 | **spark-project 库件锚定提升与代码视图接入**：git-repo 库件已就位（lib.ts + namespace 参数化，commit ec0a6b2），project 侧提升 vendor 锚定 commit 即可接入代码视图；顺带：PR 处置载荷的合并回执字段回接（档一-3「回执即生效」的展示闭环）；vendor kanban 副本旧式 localStorage 台账随锚定提升自然更新（上游已修） | `bootstrap-plugins/project.md` §9；spark-project 评审遗留 | 已接项目代码视图、PR 回执与父项目签名通告。bundle、patch 与跨设备关注列入集中验收 | 2026-10-10 |
| 57 | **公开议题的子事务可发现性拍板**：子事务不带 publish 位，公开议题下子事务的公共目录可发现性未见权威口径（与 #29 发布开关语义相关） | spark-project 评审遗留；`bootstrap-plugins/decisions.md` 档二-2 | 待拍板 | 2026-10-10 |
| 58 | **插件验签的 publicKey 与声称身份绑定校验（域身份目录前置）**：forum / announcement / release-manager 的验签均不校验签名 publicKey 与声称的 author / publisher rootId 绑定（插件群同姿态的既定缺口）；域身份目录能力落地后统一补 | 三插件评审遗留确认（2026-10-09） | 待拍板（依赖域身份目录） | 2026-10-10 |

## 文档治理（决定已做出、清理未执行）

（本区 2 条（#12、#13）已于 2026-10-09 执行完毕移出，见文末「2026-10-09 校对记录」。）

---

## 附一：已决与不要做（拍板留痕）

> open-questions Q01–Q21 全部拍板（2026-09-06 / 09-07），归档于此。新问题在 [open-questions.md](open-questions.md) 登记、拍板后移入本表。**本表同时是"不要做"清单**：架构师不得重新提议已被否决的机制。

| 编号 | 已决 = 结论 |
| --- | --- |
| Q01 | 身份可恢复 ≠ 数据可恢复：onboarding 如实告知 + 副本健康度可见（todo #1）；自动快照留评估（09-06） |
| Q02 | 个人设备一律全信任，**不做设备级分级**；要隔离就另开根身份（09-06） |
| Q03 | 中继采新口径（公网节点自然属性 / 内核共享池）；旧 wiki 文标 superseded（todo #12）（09-06） |
| Q04 | 连通性靠**组织自备一台公网可达节点**（部署前置）；内核不加机制、共享池纯自愿（09-07） |
| Q05 | 导出包附成员名册存证锚快照**前置**（todo #6）；手机手写签字（todo #11）（09-06） |
| Q06 | 组织 K=3 **只告知、不干涉**；"公共数据账号"不方案化（09-07 已废弃：全员 PC 数据节点）（09-06） |
| Q07 | 空域历史**不做兜底**：有人持有期间留史、自愿归档、内核零机制（09-07） |
| Q08 | **不做**验证人批量冻结：拉黑 / 撤销信任 + 申诉推翻 + 换插件（09-07） |
| Q09 | 业委会选举**记名 + 全员可审计 = 法规必须**；无记名保密投票排远期（09-06） |
| Q10 | **否决强制副本**：决议结论锚组织存证链 + 事务本体组织自选（todo #7）（09-07） |
| Q11 | 维持沉默通过制，**不做正向批准 / 送达门槛**：效力源于成员的承认与执行（09-07） |
| Q12 | 记账主体自选 + 加入明示知情同意（一般规则，**不搞家庭特殊化**）（09-07） |
| Q13 | 前两个里程碑只做**单组织积分闭环**；跨组织双边 / 代理链 / 出清归其后（09-07） |
| Q14 | 交付佐证 = 模板层可替换插件（catalog 已登记）；内核交付流程 = 兑付单状态机（09-07） |
| Q15 | 资本结构三层论：信息面可映射（插件）/ 结算面系统外（银行）/ 权力面 = 内核经济对象封死 + 插件数据组织自选；**对外不得宣称软件能防法币私分**（09-07） |
| Q16 | L0/L1/L2 = **安装通路信任级**（非开源度 / 敏感度）：L0 侧载 / L1 仓库锚定（主路径）/ L2 官方签名（增强、非可复现构建——勘误）；验证类必须 ≥ L1（L0 拒装）。遗留：wiki 产品侧可补三档定义表（可选） |
| Q17 | 个人域 **K=3 目标制**（目标兼上限、核心数据全量、大块分块回补、驱逐不杀最后副本）；**废弃跨身份密文托管**；个人域数据不出自有设备（09-06） |
| Q18 | 数据目录入 OS 用户目录借 OS 权限隔离（本机静态纵深防御），**不硬绑**"一台设备一个账号"（09-06 决 B，09-07 复审维持 B）（todo #5） |
| Q19 | **不做**信用分体系、**不做**自动仲裁 / 随机陪审团；wiki 排期文档对齐（todo #13）（09-06） |
| Q20 | org_user_id 改代码三联动（标识面 / 签名面 / 邀请定向分离，域串 `org-access:{orgId}` 不变）（todo #2）（09-06） |
| Q21 | 组织删除通路**整体移除**（守卫扩到全部域）：所有域只可退出、退出留史（todo #18）（09-07） |

---

## 附二：影响面映射（交架构师的任务包索引）

> 用法：本表 + [open-questions.md](open-questions.md)（已决 = **不要做**的清单，防止重新提议被否决机制）即完整设计任务包。docs 各篇为产品权威；wiki 规格与代码按本表定位。

| # | 影响面（wiki 规格 / 代码模块） |
| --- | --- |
| 7 | `docs/protocol/affairs/affair*`；`core/src/affair/`、组织存证链（`org/`） |
| 8 | 母稿 §9；`code/docs/architecture/economy/credits.md`、`code/core/src/economy/` 与 `code/core/src/kernel/economy_ops.rs` |
| 9 | `wiki/architecture/plugins/`（plugin-data-api、契约格式）；插件 SDK / bridge |
| 10 | `plugins/catalog.md` 各行；新插件仓库（spark-* 系列） |
| 11 | 签名表决插件 + 移动端手写输入 |
| 17 | `code/app/src`（组织管理 / 文件 / 市场三个内置界面；聊天 / 通讯录已抽出为 spark-chat / spark-contacts）；`wiki/architecture/plugins/`（SDK / bridge）、`code/app/src-tauri`（插件宿主） |
| 19 | 组织管理应用·策略配置界面（`code/app/src`） |
| 20 | `wiki/architecture/community-affairs.md` §4.5、`wiki/protocol/community/org-signature.md`、`docs/protocol/affairs/affair*`；`core/src/org/sigset.rs`、`core/src/affair/rules.rs`（单点禁令硬校验）、`policy/`、合入侧校验（`org/service/*`） |
| 21 | `wiki/protocol/community/org-signature.md`（sigSetV 版本位）；可识别门限方案选型 + `org/sigset.rs` 扩展 + 向量测试 |
| 22 | spark-chat（个人过滤规则已有，其余客户端按需跟进）、`core/src/index/`（indexer 过滤）、内核域内容处置操作（移除本域内容待新增，走公示延迟） |
| 23 | `core/src/policy/eval.rs`、`kernel/policy_ops.rs`、plugin-data-api（契约发布物格式）、`core/src/affair/`（决议开始时点快照锚） |
| 24 | `wiki/product/bootstrap-plugins/git-repo.md`（已按新口径重订）；`core/src/sync/`（blob 分发）、代码仓库应用插件、PR 子事务（`core/src/affair/`） |
| 25 | 插件 SDK / CLI、`docs/protocol/plugins`（manifest 依赖声明与哈希锁定）、打包格式与 SBOM |
| 26 | `core/src/org/types/member.rs`（kind 已有）、`org/genesis.rs`（enforce_member_kind 已有）；成员列表 UI 类型标记（`code/app/src` / spark-contacts） |
| 27 | `core/src/org/replica.rs`（计数口径迁移）、组织管理应用 UI 提示口径 |
| 28 | `core/src/org/genesis.rs`（GenesisPolicyRecord 增声明字段）、创建 / 设置 UI |
| 29 | plugin-sdk `sdk.affairs` 门面（packages/plugin-sdk src/bridge）、`core/src/index/`（C10 indexer_publish_meta 通路已落地，复用） |
| 30 | 组织策略线形（`core/src/org/`）、组织管理应用（`code/app/src`）/ 壳层预置安装流程 |
| 31 | 壳层插件宿主（`code/app/src-tauri`）、plugin-sdk 桥握手 ctx |
| 32 | `core/src/affair/rules.rs`（ladderParams 静态检查处）、op 入站链（`kernel/op.rs` / `affair_ops.rs`）、关闭条件计数（`affair/close.rs`） |
| 33 | `core/src/kernel/affair_ops.rs`（affair_apply_org_effects 门禁）、`wiki/architecture/community-affairs.md` §7.2 回执口径 |
| 34 | plugin-sdk `sdk.identity` 模块（packages/plugin-sdk）、桥 dispatcher identity 面 |
| 35 | `app/src-tauri/src/lib.rs`（已注册命令）、桥 dispatcher、`sdk.affairs` 门面、`core/src/index/` |
| 36 | 平台身份 / 签名面（`core/src/identity/`、plugin-sdk `sdk.identity`）；各事务插件投票语义 |
| 37 | `plugins/spark-affairs`（model.ts 视图映射 + 卡片子组件）、`plugins/spark-project`、plugin-types 库包机制（#25） |
| 38 | 壳层未读聚合（`code/app/src` 标题 / 徽标面、`app/src-tauri` system-set-badge）；`core` message 模块会话快照（已有） |
| 39 | plugin-sdk `sdk.messages`（packages/plugin-sdk）、桥 dispatcher、spark-chat（应用会话列表 UI 迁入） |
| 40 | plugin-sdk `sdk.contacts` 事件面、`core/src/contact/`（事件来源标识）、spark-contacts sdk-host（伪事件合成删除） |
| 41 | `core/src/contact/`（parseCard + 验签 + send_request 校验口径）、plugin-sdk `sdk.contacts`、spark-contacts card.ts（届时删除） |
| 42 | `code/plugins/*/vite.config.ts` 与 package.json、各插件 host-types.ts、#25 构建工具链 |
| 43 | 各内置插件 manifest `package.updateManifestUrl`、壳层升级 / 插件自更新通道（`app/src-tauri` market） |
| 44 | `PluginIframeHost.vue` 沙箱属性、spark-chat FilterSettings / spark-contacts NewFriendsPanel（clipboard / Blob 实测） |
| 45 | spark-chat `store.ts`（消息 id 生成）、`core/src/message/`（幂等去重口径核实） |
| 46 | 壳层插件宿主生命周期（`code/app/src`，登出 / 切账号 iframe 销毁）、`docs/product/plugins/`（category 分类体系定义） |
| 47 | `code/plugins/spark-minichat`、`plugins/scripts/`（打包脚本）、`app/src-tauri` market 安装链路 |
| 48 | `code/plugins/spark-contacts/vite.config.ts`（Element Plus / jsQR 打包面） |
| 49 | `code/plugins/ai-chat`（ChatView / service.ts provider 注册表退役、background.ts）、`core/src/plugin/`（后台会话历史只读面）、`core/src/message/`（会话历史读取） |
| 50 | plugin-sdk（secret 引用面）、`core/src/plugin/host_env/`（内核注入请求头）、`code/plugins/ai-chat`（首个消费方） |
| 51 | `core/src/message/`（org 空间会话归属 / inbound 路由核实）、在 org 空间跑后台 bot 的插件（spark-example 等） |
| 52 | `core/src/storage/`（sled 落盘层）、身份文件加密既有实现（`core/src/identity/`）参照 |
| 53 | `code/plugins/spark-feedback/model.ts`（BUILTIN_SPARK_AFFAIR_ID 常量）、Spark 自身议题创世（运营动作） |
| 54 | `code/plugins/spark-forum`（ForumView 回复楼层验签入口、service 通知台账两轮写入） |
| 55 | plugin-sdk `sdk.affairs` 查询面（readGenesis / 创世摘要出口）、`code/plugins/spark-kanban`（model/service 排序与列映射） |
| 56 | `code/plugins/spark-project`（vendor 锚定 + spark-libraries.lock.json + 代码视图）、`code/plugins/spark-git-repo`（库件） |
| 57 | `wiki/product/bootstrap-plugins/project.md`、档二-2 发布开关语义（子事务可发现性） |
| 58 | plugin-sdk `sdk.identity` 验签面、`core/src/identity/`（域身份目录）、forum / announcement / release-manager 验签入口 |

---

## 2026-10-09 校对记录

> 以 code/docs 为权威产品定义、code 仓实际代码为准逐条核实（核实基线：code 仓 `409f1c5`；重点 commit `35d665b` 内核批次一~二、`186f7a2` 共同体全链路）。移出条目整行删除、剩余条目不重新编号。

### 移出条目（已落地 / 已执行，附核实依据）

| # | 条目 | 核实依据 |
| --- | --- | --- |
| 1 | 个人域 K=3 目标制（分块 / 回补 / 配额 / 健康度） | `core/src/sync/blob/`（fetch / quota / evict / health / migrate）全套落地；35d665b「个人域 blob 层 A1-A4：内容寻址分块 + presence 账本 + 按需回补、配额驱逐（rank≥K 才可驱逐）、健康度与 onboarding」；与 docs `personal-data.md` K=3 节口径一致（代码位次规则 rank≥K 才可驱逐，比"驱逐不杀最后副本"更强，语义相容） |
| 2 | org_user_id 改造 | 35d665b A16「org_user_id 三联动（accessKey rootPubkey 补充 + 双键回查）」；`core/src/org/access_key.rs`（含存量迁移切换窗口判定，membership §4.4-4）、`org/types/member.rs`、`org/sigset.rs`、kernel 各 ops 全面启用 org_user_id |
| 3 | 改密传播三件套 | `core/src/pw/`（`pwv:self` 单密码校验器 + grace 7 天，pw/mod.rs:40-48、528-540）、`core/src/epoch/`（epoch 轮换 + D′ ack 水位门控，epoch/mod.rs:594/870）、重封链路（kernel/identity、host/dm_handler/profile_apply.rs）；35d665b A5「改密三件套接线」 |
| 4 | 手机端每 7 天强制密码验证 | `core/src/pw/mod.rs:44-48` 密码考试（超 7 天未真实输密 → 移动端挂起生物识别）；壳层 `root-password-exam-status` 命令接线（app/src/api，35d665b A6） |
| 5 | 设备层数据隔离（OS 账号） | `app/src-tauri/src/layout.rs`：桌面数据目录入 OS 用户目录（Windows `%LOCALAPPDATA%\spark` 等）+ 旧布局一次性迁移与回退 + 移动端沙箱豁免（35d665b A7，identity.md §4.3） |
| 6 | 导出包附成员名册存证锚快照 | `core/src/evidence/export.rs` roster 段（exportV2，formatVersion=2）+ `verify_roster_layer` 核验方分层验证；`verify_ladder_roster` 已生产接线（`kernel/affair_ops.rs:181`）；35d665b A11-A12 |
| 12 | wiki 旧中继文档标作废 | `wiki/product/p2p-relay.md` 顶部 superseded 指引（指向 relay-strategy.md）2026-09-08 已加，本次补充 code/docs `network.md` 新口径指针；`notify-relay.md` 保持有效未误标 |
| 13 | wiki 排期文档立场对齐 | `wiki/product/development_plan.md` 远期储备已移除「信用分体系、随机陪审团仲裁机制」，改列「明确不做」（对齐 `roadmap.md` §六 / Q19） |
| 14 | 组织数据面去管理员化 + 名册开放授权框架 | 35d665b A14 数据账号退役→全员数据节点（`org/roles/tests.rs` `legacy_data_accounts_field_ignored`）+ A15 开放授权 `org:disclosure`（`org/service/disclosure.rs`、`policy/disclosure.rs`）+ 城门：读门禁已接线 `kernel/inbound_dm/orgq.rs:274` `verify_read_auth`（含 A15 城门名册回查；旧 B1 文档求值已随口径切换下线） |
| 15 | 移除「管理员指定网关」能力 | `org/types/member.rs` 已无 gateways 字段；全仓无指定 / 指派网关 API；`GatewayManager.vue` 已删；`org/gateway.rs` 仅余私有 DHT 成员提示纯逻辑（履职网关只读展示）；35d665b A9/A44 网关去指定 |
| 16 | 组织副本健康度展示核对 | 表内 2026-09-08（A41）已标落地；本次复核确认：`org/replica.rs` 组织级合计 + 成员级明细、kApplicable 前端分流（OrgSettingsPanel.vue / NetworkStatusBar.vue）均在 |
| 18 | 移除组织删除通路 | 35d665b A13 删除通路全拆 + leaveOrganization：壳层无 `org_delete` 命令、OrgSettingsPanel.vue 以「退出组织」替换「删除组织」；`org/service/create.rs:255` `delete_organization_impl` 全域删除守卫（全部域类型 fail-closed 拒绝、无生产调用方，禁止新增调用方） |

### 状态更新（仍在表内）

- #7：未做 → **部分落地**（决议结论 `evi:resolution` 存证条目已锚组织存证链；事务本体保留策略未做）
- #8：出处与表述按 docs 修正——roadmap §七（2026-10-07）经济内核暂缓、不再作为阶段⑥自举前置（原"里程碑⑥前置"表述与 docs 冲突，以 docs 为准）
- #17：未做 → **部分完成**（聊天 / 通讯录已插件化；组织管理 / 文件 / 应用市场仍内置）
- #20：维持未做（复核确认 `affair/rules.rs:143/324` 单点禁令硬校验仍在，与 governance.md 新口径的落差即本条待办本身）
- #22：→ **部分完成**（① spark-chat 个人过滤规则落地；② 折叠已有、移除本域内容未做；③ indexer 过滤未做）
- #24：维持未做（插件 / PR 子事务落地未做）；现状表述更正——wiki 侧重订已完成（bootstrap-plugins/git-repo.md），旧 Git over P2P 传输层文档已不存
- #26：未做 → **部分完成**（内核类型字段 + 加入验证已落地；UI 成员列表类型标记未见）
- #27 / #28：维持未做，状态行补代码核实备注

### 发现的 docs 与代码不一致（仅记录，未改 docs）

- `roadmap.md` 内部口径未同步：§二总览表与 §三「前置」段仍写「经济内核是里程碑一（阶段⑥）前置」，§七（2026-10-07 决策）已改为「暂缓、不再作为阶段⑥自举的前置」——以 §七最新决策为准；
- `plugins/catalog.md`「已有可复用插件」表滞后于代码：spark-affairs / spark-verify-hoa / spark-threshold-vouch / spark-minichat 已开发未登记；聊天 / 通讯录行仍标「内置（插件化重构中）」，而 spark-chat / spark-contacts 已以默认内置插件（.spkg）形态分发。

---

## 2026-10-09 拍板同步记录

> 来源：项目所有者对「自举插件设计稿待拍板清单」（review/bootstrap-plugins-cross-review.md §3，44 条）全部拍板完毕（评审推荐口径全部确认），留痕于 `bootstrap-plugins/decisions.md`。本次同步仅更新状态与登记，编号未重排、附一 / 附二结构未动。

- **#9**：补注 2026-10-09 拍板——契约不作为阶段⑥验收前置，自举插件 MVP 全部按降级口径（直建子事务 / 手动公告 / 本机复算）先行，契约层排后续迭代（对应架构 A31/A32）。
- **#24**：状态更新为「产品设计已拍板（git-repo.md v0.2 + decisions.md 档一-3/档一-4/档二-5：单维护者回执合并、一次性导入+哈希入创世、镜像清单=签名事务操作）；实现未启动」。
- **#25**：补注 2026-10-09 拍板——manifest 增 libraries 仓库哈希锚定 + SBOM 渲染（档二-3），随架构 A33 落地。
- **#10**：状态更新为「设计定稿、待开发」（自举 6+1 个插件 bootstrap-plugins/ v0.2）；七插件 id 已转正（spark-project / spark-git-repo / spark-forum / spark-announcement / spark-feedback / spark-kanban / spark-release-manager）。
- **新增 #29**：公开发布开关对插件暴露（档二-2，`sdk.affairs.create` 增公开发布声明位，复用 C10 indexer_publish_meta 通路；对应架构 A55）。
- **新增 #30**：组织预置插件清单机制（档二-10，组织策略增预置清单；落地前 MVP 安装引导文案缓解；对应架构 A58）。
- **新增 #31**：SDK 运行信息注入（档二-9，桥握手 ctx 注入 appVersion / platform / 壳版本；对应架构 A57）。
- 附二同步补 #29 / #30 / #31 影响面映射行。

---

## 2026-10-10 登记记录

> 来源：spark-affairs 评审（wiki/review/spark-affairs-review.md，2026-10-07）处置完毕——硬伤 H1（投票闭环）/ H2（message-card 白名单）已于当日修复（21322b2），插件侧剩余项（P3 identityMode 开关移除、P4 affairTypes 修正、P5 回执文案降级、S6 计票名册过滤、S7 详情组件拆分）本次全部落地，平台缺口 / 待拍板项登记如下，评审文件随之退役删除。

- **新增 #32**：participation 阶梯门槛的内核强制（评审待核 1 / S10）。
- **新增 #33**：applyOrgEffects 回执写入门禁口径拍板（评审待核 5 / P5 平台侧）。
- **新增 #34**：SDK 补 identity.publicKey 只读查询面（评审 S8）。
- **新增 #35**：indexer 目录查询面进桥 / SDK（评审 S9 / 待核 4，与 #29 配套）。
- **新增 #36**：个人 / 公共身份签名面平台拍板（评审 P3 / 待核 3，前轮阻塞 3 遗留）。
- **新增 #37**：affair-ui 共享库件抽取（评审 R3.2，依赖 #25）。
- 评审待核 2（读授权门禁口径）核实结论：read-gate 落地在内核 orgsync 查询面，spark-affairs 零托管集合、零凭证消费，机制对本插件不适用，无待办。
- 评审待核 6（message-card 白名单扩表）已随 21322b2 落地（桥白名单补 affairs 只读面），无待办。
- 附二同步补 #32–#37 影响面映射行。

---

## 2026-10-10 登记记录（spark-chat / spark-contacts / spark-minichat 评审处置）

> 来源：三份评审（wiki/review/spark-chat-review.md、spark-contacts-review.md、spark-minichat-review.md，2026-10-07）处置完毕——四处硬伤已于 10-07/09 修复（chat H1 friendOf 桩接 `contact:read` 只读面 / H2 链接 scheme 白名单；contacts H1 意图通道 sdk.navigation / H2 camera allow 按 manifest.deviceCapabilities 下发），本次插件侧剩余项落地（chat U1–U4、S2/S5/S6/S7；contacts U1/U3/U4/S4；minichat U1/U2、S1–S4），平台缺口 / 待核项登记如下，三份评审文件随之退役删除。

- **新增 #38**：系统未读徽标 / 标题前缀聚合面上移壳层（chat 评审 U3 / R5；communication §三缺口清单已同步补记）。
- **新增 #39**：应用会话迁入聊天插件的 SDK 契约（chat 评审 U4 / R6.2）。
- **新增 #40**：SDK 通讯录事件面带空间标识（contacts 评审 U2 / R5）。
- **新增 #41**：名片解析内核化（contacts 评审 U3 / R3，含内核 send_request 校验口径拍板 = 评审待核 2）。
- **新增 #42**：插件与壳层的构建期 / 类型双漂移面收敛（chat 评审 S4 + contacts 评审 U5，依赖 #25）。
- **新增 #43**：内置插件发行口径拍板（chat 评审 S3 / 待核 4）。
- **新增 #44**：沙箱 iframe 平台能力实测清单（chat 评审待核 1 + contacts 评审待核 1 / 4）。
- **新增 #45**：消息 id 前端生成的碰撞口径（chat 评审 S1 / 待核 5）。
- **新增 #46**：插件实例跨账号生命周期核实 + 插件分类体系文档（chat 评审待核 2 / 6）。
- **新增 #47**：spark-minichat 端到端验收补全（minichat 评审待核 1 / 2 / 3）。
- **新增 #48**：spark-contacts bundle 瘦身（contacts 评审 S2，低优先级）。
- contacts 评审 S1（organization 域 SDK 面）此前已登记（`code/app/TODO.md`「默认内置插件」节 + communication §三缺口清单），不重复建行；待核 3（「发消息」兜底路径）随 H1 修复（sdk.navigation 落地）消解，无待办。
- 附二同步补 #38–#48 影响面映射行。

---

## 2026-10-10 登记记录（六个自举插件评审处置）

> 来源：六份评审（wiki/review/spark-{feedback,forum,announcement,kanban,release-manager,project}-review.md，2026-10-09）处置完毕——硬伤与不合理项均已于合入前修复（见各评审「已修」节与对应 commit），本次落地插件侧建议项并登记遗留，六份评审文件随之退役删除。
>
> 本次落地（插件侧建议项，测试全绿）：feedback `isValidCid` 别名拆分；forum 板块名 / 简介服务层纵深校验 + 摘要 200 字符硬约束（板块名脏数据截断）+ 查询上限「仅显示最近 N 条」标注；announcement 撤回验签 UI 入口 + 撤回弹窗带标题 + 撤回 orgId 复核防御（`findApplicableRetraction`）；kanban statusKey 判重 + 绑定键 / 签名载荷分隔符消歧（`\n`）+ `submitStatusOp` 双 readLog 合并；release-manager 发布单 id 确定性派生（`releaseIdOf`，append-only 拒重兜底幂等）+ 「核验通过」标签改「哈希核验通过」+ 版本上报 trust 服务层枚举收敛 + 查询上限截断标注 + 登记向导补签名材料资产手工录入区（`extraArtifacts`）+ 移动端核验服务层拒绝（platform 注入，档二-8）。
>
> decisions.md 同步：档二-4 补录「插件加载时补发 = 用户打开插件视图时」口径澄清（验收按「已装且打开过插件的成员」执行）；档二-11 补录验收编号勘误（以 release-management.md §8 编号为准）。

- **新增 #53**：spark-feedback 内置 Spark 议题常量回填（档三-15 内置路前提）。
- **新增 #54**：spark-forum 回复验签入口 + 通知台账双轮并发瑕疵复核。
- **新增 #55**：spark-kanban 后续项（listAffairCards 全日志读 SDK backlog、多终态列映射、排序冗余简化、查询上限分页）。
- **新增 #56**：spark-project 库件锚定提升与代码视图接入（含 PR 合并回执字段回接、vendor 副本随锚定更新）。
- **新增 #57**：公开议题的子事务可发现性拍板。
- **新增 #58**：插件验签 publicKey 与声称身份绑定校验（域身份目录前置，插件群同姿态）。
- 已登记不重复建行：公共目录搜索路（#35）、两节点真机验收（#10，含 release-manager 档二-11 实机流量观测）、SDK 运行信息注入（#31，release-manager 服务层 platform 参数已先行就位）、updateManifestUrl / package 字段随仓库锚定分发迁移补齐（各设计稿 manifest 节均已注明）、maintainers 插件域身份口径（decisions.md 实施期补录已在）。
- 附二同步补 #53–#58 影响面映射行。
