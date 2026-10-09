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

## affairs 事务

| # | 事项 | 产品定义出处 | 当前实现状态 | 登记 |
| --- | --- | --- | --- | --- |
| 7 | **决议事务存留两层结构**：决议结论锚定组织存证链（内核保证）+ 事务本体组织自选保留策略 | `affair-model.md`（code 仓库 docs/product/affairs/affair-model.md） §复制"例外层"（2026-09-07 正文落笔）；[Q10](open-questions.md) 已决（否决强制副本） | **部分落地**：决议结论 `evi:resolution` 存证条目已锚组织存证链（35d665b A21，`core/src/affair/effect.rs`）；事务本体组织自选保留策略未做 | 2026-09-06 |

| 19 | **中心化决策结构的密钥保管提醒**：组织配置中心化决策结构（如单管理员独断）时，向掌权者明确提示密钥劫持风险与保管纪律（生物识别 / 芯片隔离 / 助记词备份引导） | `governance.md`（code 仓库 docs/product/affairs/governance.md）"权力越集中，钥匙越要看好"（2026-09-07 拍板） | 未做 | 2026-09-07 |
| 20 | **治理模型重构：单点禁令 → 公示延迟禁令**：内核从"章程级必须集体决策"改为"公示 + 延迟生效 + 留痕（唯一硬约束）"，决策结构由组织策略声明、内核确定性求值；wiki 规格与代码同步重构（`wiki/architecture/community-affairs.md` §4.5"单点禁令/延迟否决解锁硬校验"、`org-signature`、`affair` 规格；代码 `org/sigset.rs` 策略求值与合入侧校验） | `governance.md`（code 仓库 docs/product/affairs/governance.md） 透明与延迟禁令节（2026-09-07 拍板 = A） | 未做；现状代码按单点禁令硬校验实现（2026-10-09 核实：`core/src/affair/rules.rs:143/324` multisig m<2 拒绝仍在，与 governance.md"决策结构自由声明、独断亦可"口径冲突，待重构） | 2026-09-07 |
| 21 | **门限签名设计与实现**：可识别门限方案选型（**签名者可溯 = 硬前提**：谁参与了签名必须可查，不满足宁可不做）→ 设计一次到位 → 实现 + 向量测试。核心价值 = 组织对外单一稳定公钥（外部系统不懂 Spark 语义也能验签，对外交互场景）；策略语言需支持**分片分布声明**（哪些人持有分片、阈值多少）。签名形式集合 = anyAdmin / mOfN / threshold，组织策略自选 | `governance.md`（code 仓库 docs/product/affairs/governance.md） 组织签名节（2026-09-07 拍板：保留并做出来，不搞远期预留） | 未做；现状仅 `sigSetV` 版本字段预留（`credential/types.rs:188`；spark-threshold-vouch 是插件层门限担保，非内核门限签名） | 2026-09-07 |
| 22 | **自我审查机制落地**：① 个人内容过滤规则（关键词 / 来源屏蔽 / 分类）——客户端 / 插件实现，内核零改动；② 组织域内容处置操作（折叠 / 移除本域内容，公示 + 留痕 + 可申诉）；③ indexer 索引侧过滤 | `public-topics.md`（code 仓库 docs/product/affairs/public-topics.md） 自我审查节（2026-09-07 拍板：内核不做内容理解，判断归人 / 组织 / 插件） | **部分完成**：① 个人内容过滤规则已落地（spark-chat `filter-rules.ts` + FilterSettings.vue，35d665b A20）；② 折叠已有（affair Moderate/fold op + 主持人展示层折叠）、移除本域内容未做；③ indexer 索引侧过滤未做 | 2026-09-07 |

## economy 经济

| # | 事项 | 产品定义出处 | 当前实现状态 | 登记 |
| --- | --- | --- | --- | --- |
| 8 | **经济内核**：积分发行 / 兑付销毁 / 发行恒等式 / 兑付单状态机（2026-10-07 起暂缓，不再作为里程碑⑥自举前置） | `economy/`（code 仓库 docs/product/economy/） 五篇；`roadmap.md`（code 仓库 docs/product/roadmap.md） §七（2026-10-07 暂缓决策） | 代码为零；暂缓实现（2026-10-07 决策：不急于实现，不再作为阶段⑥自举的前置） | 2026-09-06 |

## plugins 插件

| # | 事项 | 产品定义出处 | 当前实现状态 | 登记 |
| --- | --- | --- | --- | --- |
| 9 | **插件间契约**（业务插件只读接口 + 监督驾驶舱聚合） | `plugin-types.md`（code 仓库 docs/product/plugins/plugin-types.md）（自承设计草案） | 未实现，第一版单插件闭环；**2026-10-09 拍板**：契约不作为阶段⑥验收前置，自举插件 MVP 全部按降级口径（直建子事务 / 手动公告 / 本机复算）先行，契约层排后续迭代（对应架构 A31/A32） | 2026-09-06 |
| 23 | **治理策略引用插件契约发布物**：数据持有插件按契约发布可锚定数据快照（插件签名 + 存证锚 + 时点），策略文本声明引用为资格 / 权重输入（股权加权等）；求值器验证来源 / 完整性 / 时点（快照须早于决议开始），不理解数据语义。**不设"求值器直接读插件集合"的通道**（2026-09-07 拍板） | `governance.md`（code 仓库 docs/product/affairs/governance.md） 决策结构条；`plugin-types.md`（code 仓库 docs/product/plugins/plugin-types.md） 契约节 | 未做；依赖插件间契约（#9）与策略引擎接线（#20） | 2026-09-07 |
| 24 | **代码仓库工作流落地（取消独立 Git 协议层）**：项目仓库经内核文件同步分发为**只读镜像**；桌面随代码仓库应用安装本地 git CLI、移动端 isomorphic-git 只读；PR = 子事务 + bundle / patch 附件（blob）；维护者本地合并、串行约定；**wiki 侧 Git over P2P 独立协议层设计作废重订** | `public-topics.md`（code 仓库 docs/product/affairs/public-topics.md）（2026-09-07 拍板：写从协议问题变为制度问题） | **产品设计已拍板**（wiki/product/bootstrap-plugins/git-repo.md v0.2 + decisions.md 档一-3/档一-4/档二-5：单维护者回执合并、一次性导入+哈希入创世、镜像清单=签名事务操作）；实现未启动（代码仓库应用插件 / PR 子事务 / git CLI 工具链落地未做） | 2026-09-07 |
| 25 | **插件库包机制与构建工具链**：库包角色（纯代码、无数据域、不单独运行）；manifest 依赖声明以仓库地址 + commit/哈希为准（不以包注册中心名为准）；构建工具链双产物（安装包 = 全量依赖打进 + SBOM + 锚定签名；库包 = npm 包 / git 仓库引用，Spark 不自建包仓库）；安装时依赖树展示 | `plugin-types.md`（code 仓库 docs/product/plugins/plugin-types.md） 组合节（2026-09-07 拍板：组合 = 构建期代码复用，不是 iframe 拼装） | 未做；**2026-10-09 拍板**：manifest 增 libraries 仓库哈希锚定 + SBOM 渲染（档二-3），随架构 A33 落地 | 2026-09-07 |
| 10 | **里程碑业务插件**：自举 6 个 + 小区自治 10 个（MVP 铁三角 = 签名表决 + 公共账本 + 信息公示优先） | `plugins/catalog.md`（code 仓库 docs/product/plugins/catalog.md） | 自举 6+1 个插件**设计定稿、待开发**（wiki/product/bootstrap-plugins/ v0.2，2026-10-09 拍板）；七插件 id 已转正：spark-project / spark-git-repo / spark-forum / spark-announcement / spark-feedback / spark-kanban / spark-release-manager；小区自治 10 个仍"计划"状态 | 2026-09-06 |
| 11 | **手机屏幕手写签字**：投票 / 签名征集场景在手机屏上手写签名并随事务存证（MVP 签名表决插件的组成部分；业委会场景实名签字的配套） | Q05 拍板时用户提出（2026-09-06） | 未做 | 2026-09-06 |
| 29 | **公开发布开关对插件暴露**：`sdk.affairs.create` 增公开发布声明位（或独立 publish 接口），复用已落地的 C10 `indexer_publish_meta` 通路；community-affairs §8 已定「declareCollection 增公开发布开关为参数化扩展」口径 | `bootstrap-plugins/decisions.md` 档二-2（2026-10-09 拍板） | 未做（对应架构 A55） | 2026-10-09 |
| 30 | **组织预置插件清单机制**：组织策略增「预置插件清单」（组织管理 / 壳层能力），解决公告全员可达边界；机制落地前 MVP 以组织内安装引导文案缓解，公告验收按「已装插件成员」口径执行 | `bootstrap-plugins/decisions.md` 档二-10（2026-10-09 拍板） | 未做（对应架构 A58） | 2026-10-09 |
| 31 | **SDK 运行信息注入**：桥握手 ctx 注入 appVersion / platform / 壳版本（壳层小改）；注入前 MVP 用户手填版本号 | `bootstrap-plugins/decisions.md` 档二-9（2026-10-09 拍板） | 未做（对应架构 A57） | 2026-10-09 |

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
| 8 | 母稿 §9（技术落点）；新建 `wiki/protocol/economy/` 与 `core` 经济模块（代码为零） |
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
