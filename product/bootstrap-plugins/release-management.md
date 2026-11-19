# 发布管理插件 产品设计（自举）

> 状态：草案 v0.2（2026-10-09 拍板后修订，待评审）
>
> 本文是里程碑一（Spark 自举，阶段⑥）基础插件「发布管理」的产品设计：构建产物登记、签名发布、渠道与更新跟踪。机制依据：`code/docs/product/plugins/catalog.md`（自举清单行）、`code/docs/product/roadmap.md` 第三节（阶段⑥验收）、`wiki/architecture/plugins/plugin-release.md`（打包签名 / GitHub Release workflow / 信任级别，已落地）、`code/docs/protocol/plugins/plugin-dist.md`（仓库锚定安装与更新清单校验，字节级权威）、`wiki/architecture/sync/evidence-anchoring-export.md`（存证锚定 / 导出包 / 核验 CLI，已落地）、`wiki/architecture/plugins/plugin_system.md` 与 [plugin-interop]（插件间契约，设计草案未实现）、`code/docs/dev/plugin-development-guide.md` 与 `code/packages/plugin-sdk/src`（SDK 实际能力面）。本文为产品设计，不含实现代码；权威文档未覆盖的空白一律记入 §9 开放问题，不做编造。

## 1. 定位与目标场景

**一句话**：组织内的「发布登记处 + 编排台 + 跟踪面板」——外部构建机 / CI 产出的发布包，在本插件登记为发布单、核验签名与哈希、写入存证链、按渠道声明推送，并跟踪「谁已经收到 / 跑到哪个版本」。

- **边界（三段分工，catalog 与 roadmap 既定）**：
  - **构建打包在系统外工具链**（构建机 / CI，plugin-release.md 的 workflow 即现状）——本插件**不构建**；
  - **签名验签、包哈希进存证链、P2P 分发是内核 / 协议能力**（Ed25519 签名链、存证链、应用市场、仓库锚定、广播索引均已落地或协议化）——本插件**不重新实现**；
  - **本插件做的是产品面**：登记（产物成为组织内可引用的发布记录）、编排（登记 → 核验 → 发布 → 渠道推进的状态机与责任人）、跟踪（渠道状态与版本分布的可见性）。
- **目标场景**（阶段⑥自举）：Spark 自身的每个版本——从 CI 产出 .spkg + 签名清单起，到开发共同体成员经 Spark 网络收到更新止——全程在 Spark 组织内可见、可核验、可追责。长期同样服务任何在 Spark 上开发的插件 / 应用项目。
- **类型定位**：应用视图插件（plugin-types 第 4 类）——发布数据在组织同步面、属于组织，换一个发布管理视图数据原样还在；同时以**库包**形态被「项目」插件构建期组合（见 §5）。

**明确不做**：不做构建与 CI 编排；不自建包仓库（plugin-types 既定，npm / git 仓库引用即可）；不做私钥管理（签名密钥属构建侧 / 内核信任链配置，本插件只验不签发布包——发布单本身的防抵赖签名是 `identity:sign`，与包签名是两件事）；不做强制更新策略（内核无此机制）。

## 2. 用户角色与核心流程

### 角色

| 角色 | 定义 | 关键能力 |
| --- | --- | --- |
| 发布者 | 发布权集合成员（团队场景 = 维护者 / 发布负责人；集合由本插件配置数据登记，业务层校验，与 dev-guide §8 一致） | 登记发布单、推进状态、登记渠道推送结果、撤回（追加撤回记录） |
| 核验者 | 任何成员（含独立核验方） | 查验发布单、复算包哈希、导出存证包用核验 CLI 离线核验 |
| 用户 / 成员 | 组织内装了本插件或经市场收到更新的成员 | 看版本列表与变更说明、按渠道指引更新、（opt-in）上报本机运行版本 |

内核不认识「谁能发版」——发布权是本插件的业务层校验（校验发布者域身份是否在登记集合内），不编码成内核规则。

### 核心流程（产物登记 → 签名发布 → 渠道 → 用户收到更新）

1. **登记发布单**：CI 产出发布资产（`.spkg` + `update-manifest.json` + `.sig` + `.pub.pem` + checksums，plugin-release.md 既定产物集）后，发布者在主视图登记：版本号、资产清单（每个资产的 sha256 / size / 来源 URL）、变更说明、目标渠道、关联事务（发布决议 / 里程碑议题 id）。发布单经 `sdk.identity.sign` 签名后写入 append-only 集合——**发布单内容（含包哈希）随之进入存证链**（governance 语义集合，见 §3），这是「包哈希进存证链」的产品侧落点。
2. **核验与签名发布**：插件对登记资产做**核验编排**——重新抓取 / 读取资产、复算 sha256 与 size 对齐 `update-manifest.json`（plugin-dist §5 同一校验口径）、验 `.sig`（信任链沿用内核市场配置，plugin-dist §4.3）、核对声明文件 `spark-plugin.json` 的 `version` / `releaseAssetPattern` 派生资产名（§2.2）。全部通过 → 发布单状态推进为「已发布」，核验证据（各资产哈希、验签结果、验签公钥指纹）随状态记录入链；任一项失败 → 状态「核验失败」+ 失败原因原样记录，不替发布者遮掩。**签名动作本身发生在构建侧**（CI 用私钥签清单），本插件做的是验签登记，不持有私钥。
3. **渠道推进**：发布者按渠道逐条登记推送动作（渠道定义见 §3）：内置目录更新、仓库锚定声明文件 bump（`spark-plugin.json` version 更新）、广播发布声明（gossipsub `/spark/plugin-announce/1.0.0`，plugin-dist §8）、`.spkg` 侧载包归档。每条渠道动作 = 一条 append-only 记录（渠道、时间、操作者签名、结果引用）。本插件登记与跟踪渠道，**分发执行是内核 / 协议的事**。
4. **用户收到更新**：成员端经应用市场能力探测与安装更新（`checkForUpdates` / `upgrade`，验签 + 逐字节哈希校验，plugin-dist §4.2/§5）；版本公告经公告通知插件推送消息卡片（联动见 §5），未装公告插件的成员看到纯文本摘要（消息自描述约定）。本插件提供「当前版本 → 最新版本」对照视图。
5. **更新跟踪**：成员（opt-in）上报本机插件 id + 运行版本 + 信任级（`signed` / `repo-anchored` / `sideloaded`）→ 本插件聚合出版本分布视图（多少人在哪个版本、哪条渠道来的、滞后比例）。上报机制的协议形态权威文档未覆盖，MVP 口径与降级见 §7 / §9。
6. **撤回 / 废止**：发现问题版本 → 追加撤回记录（append-only 不可删改，已扩散的包不可收回——community-affairs「做不到」既定口径）→ 渠道视图标注「已撤回」，公告插件联动发撤回通知；内核市场侧是否支持「撤回清单」机制未见权威口径，记入 §9。

## 3. 数据模型

插件数据层（`sdk.data.declareCollection` / 旧通道 `sdk.docs.defineCollection`，数据归本插件命名空间，组织空间经 orgsync 同步）：

| 集合（逻辑名） | merge / 策略 | scope | 内容 |
| --- | --- | --- | --- |
| 发布单 `releases` | append-only（governance 语义） | sync | `{ id, orgId, pluginId(目标插件仓库地址), version(semver), artifacts: [{ kind: 'package'\|'manifest'\|'sig'\|'pubkey'\|'checksums', fileName, sha256, size, url }], changelogRef?(内容面 cid), decisionRef?(关联事务 id), channels: [渠道 id], publisher: {domain, publicKey, signature, payloadHash}, createdAt }` |
| 状态记录 `release_events` | append-only | sync | `{ releaseId, type: 'verified'\|'published'\|'channel-pushed'\|'verify-failed'\|'retracted', detail(验签结果 / 渠道结果引用 / 失败原因), operator 签名, at }`——状态机由事件流派生，不改原发布单 |
| 渠道 `channels` | lww-record | sync | `{ id, kind: 'market-catalog'\|'repo-anchored'\|'announce'\|'sideload', target(目录条目 / 声明文件地址 / announce topic / 归档位置), note }`；渠道是声明性登记，不携带执行凭据 |
| 版本上报 `version_reports` | append-only | sync | `{ pluginId, version, trust, reporter(域身份), at }`——成员 opt-in 上报，最小字段，不含设备指纹（见 §9 隐私口径） |
| 发布权配置 | lww-record | sync | 发布者域身份集合、渠道开关；组织管理员初始化 |
| 草稿 / 本地视图状态 | scope = local | local | 未提交的登记草稿、本机已读位 |

**与存证链的挂接点**（三处，全部复用内核既定能力）：

1. **发布单与事件集合声明 governance 语义**（`governance: true` → 强制 append-only + 链式存证，dev-guide §6）：包哈希随发布单条目入链，「包哈希进存证链」由集合声明天然达成，无需插件自建哈希链；
2. **锚定**：组织锚根随内核锚定机制（治理事件驱动 + 每日兜底，evidence-anchoring-export §1.2）覆盖本插件集合——发布单详情页展示当前链头哈希（`sdk.evidence.headHash()`）与「已锚定 / 待锚定」状态，不伪造时效；
3. **导出核验**：任何核验者可经内核导出 API 按 `domain` / `collection`（evidence-anchoring-export §2 的 scope 收窄）导出发布单集合存证包，用独立核验 CLI（`evidence-verify`，五步核验 + 名册回查）离线验证——发布记录的「不可抵赖」对外成立。

字段说明与约束：

- **`pluginId` 用仓库地址形态**（plugin-dist §1：名字可抢注、URL 不可抢注），发布单登记即按 §1.2 规范化；
- **资产哈希的双重核对**：发布单登记的 `artifacts[].sha256` 必须与 `update-manifest.json` 内 `assets[].sha256` 一致（核验步骤 2 校验），两处不一致即「核验失败」——登记值不是新的信任源，而是把构建侧承诺**钉进存证链**供事后比对；
- **变更说明长文**走内容面 blob 引用（`changelogRef`），发布单本体保持小体量；
- **版本上报的纪律**：append-only、不聚合即不可见个体之外的信息；聚合视图只显示计数分布，单条记录的查询权限口径待评审（§9）。
- **分发路径口径（X2 已拍板）**：发布包本体分发统一走内核 plugin-dist 通路（仓库锚定 / 内置目录 / 广播索引一族）；内容面至多承载 changelog 与冗余备份，不作为包本体分发路径。

## 4. 界面与交互要点

- **主视图（app 视图）三个区**：
  - **版本列表**：版本号 / 状态（登记 → 核验中 → 已发布 / 核验失败 / 已撤回）/ 渠道进度 / 包哈希（截断显示，可点复制全值）/ 发布者与时间；核验失败红色标注失败原因原文；
  - **发布详情页**：资产清单逐项（fileName + sha256 + size + 验签结果 + 信任级）、存证状态（链头哈希、锚定状态、导出存证包入口）、状态事件时间线（每条含操作者签名可查）、关联事务深链（装了项目插件则跳详情，未装显示 id）；
  - **渠道与更新跟踪**：渠道清单与各自最近一次推送记录；版本分布条形图（各版本人数、信任级分布、滞后率）——如实标注「仅含 opt-in 上报成员，非全量」；
- **登记向导（发布者）**：粘贴 / 导入 `update-manifest.json` 自动解析资产清单 → 人工核对 → 补变更说明与关联事务 → 签名提交；向导不替发布者做判断，核验未过不得推进「已发布」（业务层硬约束，失败态也可被看到）；
- **诚实呈现**：撤回不删除痕迹；「已锚定」与「仅入链未锚定」分态显示；版本分布视图的数据缺口（未上报成员）如实呈现；信任级原样展示 `signed` / `repo-anchored` / `sideloaded`，不美化；
- **降级**：版本卡片由本插件（含库件形态）唯一推送，不依赖公告插件（拍板档一-2：releaseRef/版本号为幂等键，契约落地后收敛到公告插件统一通道）；导出存证包依赖桌面端内核命令，移动端标注「请在桌面端导出」。

## 5. 插件间组合关系

- **作为库被「项目」插件组合（主形态）**：本插件以**库包**（library package）形态产出——发布登记表单 / 版本列表组件、核验编排与渠道跟踪逻辑、schema 定义——「项目」插件构建期依赖 + 哈希锁定打进安装包（plugin-types「组合」节既定），在项目工作区渲染为「发布页」（project.md §4 既定落点）。库是纯代码、无自己的数据域：**数据写到组合者（项目插件）的命名空间**，发布单 `orgId` / 议题关联归项目议题语境；独立安装形态（本插件自带数据域独立运行）保留，服务「只要发布管理不要完整项目」的小团队。
- **与公告通知插件的联动（发版推送消息卡片）**：发布单推进到「已发布」→ 调公告插件接口发版本公告（版本号、变更摘要、发布单引用）→ 成员消息列表出现版本公告卡片。目标形态 = 公告插件 provides `spark.announce`（announcement.md §5 既定草案），本插件 consumes；**但插件间契约是设计草案、尚未实现**，故：
  - **MVP 口径（已拍板档一-2，X1）**：MVP 期版本卡片由**本插件（含被项目组合后的库件形态）唯一推送**——本插件直接经 `sdk.messages.sendAppMessage` 推版本卡片（releaseRef/版本号为幂等键，summary ≤200 字符自含完整语义，未装插件原生降级渲染，p2p-app-messages §20 口径）；announcement MVP 只做手动公告；契约落地后收敛到公告插件统一发布；
  - consumes 一律 `required: false`，接口缺失退化为「已发布」状态 + 手动通知，不阻塞。
  - 反向联动：公告插件版本公告的 `releaseRef` 指向本插件发布单 id——两插件的引用线形需对齐（announcement.md §9 第 4 条同此开放问题）。
- **与代码仓库 / 看板库件**：发布单可引用里程碑议题 / 合并决议事务 id（`decisionRef`），只存引用不读对方数据；展示侧深链降级规则同上。
- **监督面**：发布集合是公开的组织同步数据，append-only + 签名天然可审计，任何监督视图可只读聚合（发布频率、撤回率、渠道滞后），本插件不提供也不阻止。
- **内核 / 协议能力（只消费）**：Ed25519 签名验签与市场信任链、存证链 / 锚定 / 导出包 / 核验 CLI、应用市场安装与更新探测（`checkForUpdates` / `upgrade`）、仓库锚定与广播索引（plugin-dist 全部）、应用会话消息卡片、域身份签名（`identity:sign`）、组织数据同步。

## 6. manifest 声明草案

```json
{
  "id": "spark-release-manager",
  "domain": "plugin:spark-release-manager",
  "name": "发布管理",
  "version": "0.1.0",
  "entryView": "default",
  "description": "构建产物登记、签名核验编排、渠道与更新跟踪：发布单与包哈希入存证链，发布全程可核验、可追责。",
  "supportedSpaces": ["org"],
  "category": "foundation",
  "views": [
    { "id": "default", "type": "app", "title": "发布" },
    { "id": "release-card", "type": "message-card", "title": "发布卡片" }
  ],
  "permissions": [
    "storage:read",
    "storage:write",
    "org:read",
    "org:sync",
    "message:app",
    "identity:sign"
  ],
  "sdkVersion": "1",
  "window": { "defaultWidth": 960, "defaultHeight": 640 }
}
```

声明说明与未定项：

- `supportedSpaces: ["org"]`——发布是组织域业务；`category: "foundation"` 与自举基础件定位一致；
- **库包双产物**：同一源码工程另打出库包（npm 包或 git 仓库引用，plugin-types 既定，Spark 不自建包仓库）供「项目」插件构建期依赖——库包无 manifest 数据域语义，具体打包形态随工具链落地（§9）；
- **核验编排需要的网络抓取**：核验步骤需按资产 URL 重新抓取复算哈希——现行权限面只有 desktop 限定的 `network:fetch` 高危权限（dev-guide §5），组织空间插件申请该权限的口径、以及移动端无法抓取时的降级（只做登记不核验 / 委托桌面端成员核验）待评审（§9）；MVP 可从「发布者本机导入资产文件复算」起步，不要求在线抓取；
- **契约字段未写**：consumes（`spark.announce`）的 manifest 字段属 plugin-interop 设计草案，现行 `PluginManifest` schema 不支持，落地后补声明；
- `org:sync` 必要性同公告插件开放问题（新数据 API 组织空间口径待 dev-guide 统一）；
- `package`（updateManifestUrl / packageName）与 `spark-plugin.json` 随仓库锚定分发落地时补齐——本插件自身即首批「经本插件登记发布」的 dogfood 对象。

## 7. 分期：MVP / 后续

### MVP（阶段⑥所需最小集）

1. 三类核心集合（发布单 / 状态事件 / 渠道）+ 发布者签名登记 + 业务层发布权校验；发布单集合 governance 语义（包哈希入链）；
2. 登记向导：导入 `update-manifest.json` 解析资产清单 → 本机导入资产文件复算 sha256 / size 比对（plugin-dist §5 口径）→ 验签结果登记（验签调用内核既有面）→ 状态机推进（含失败态）；
3. 渠道登记与跟踪：四类渠道（内置目录 / 仓库锚定 / 广播声明 / 侧载）的推送记录与时间线；
4. 版本卡片推送：本插件（含库件形态）唯一推送（拍板档一-2：releaseRef/版本号为幂等键，MVP 通道 = 本插件直接 `sdk.messages`），summary 纪律与公告插件一致；
5. 详情页存证状态展示（链头哈希 / 锚定状态）+ 桌面端导出存证包引导（内核命令既有）；
6. 撤回记录与诚实呈现。

桌面端的发布单详情可导入 `.spkg`、原始 `update-manifest.json` 和 `update-manifest.sig`。清单含 SBOM、或发布单补登了证书等附件时，同时选择相应原文件。核验事件记录清单原文、分离签名、命中的市场公钥指纹和实际文件摘要。推进发布会重新验证事件签名与当前设备的市场信任链。旧版仅复算哈希的待发布记录可重新核验，已经发布和撤回的历史事件继续保留。真实 CI 发版、组织间同步和离线导出复核留待集中验收。

发行人可以在登记时勾选允许公开共享安装包。发布完成后，发布权成员可以在详情选择该 `.spkg`，经系统确认，以签名清单里的包 SHA-256 作为 CID 做种。成员从组织内同步到的发布单把签名清单交给本机市场，原有的版本与新增权限检查继续生效。详情会显示本版本的实际字节来自 Spark 节点、本机缓存或官方 HTTPS。未授权公开、没有可用提供者和超过现有 blob 单包上限（10 MiB）的发行包走 HTTPS。两个独立设备互传与阻断 HTTPS 后的流量验证列入集中验收。

### 后续迭代

- 契约接入：consumes `spark.announce`（公告统一发布）、provides 发布登记只读接口（供公告插件自动起草、监督视图聚合）；
- 版本上报与分布视图：上报协议形态确认后落地（§9），含信任级分布与滞后提醒；
- 在线核验编排：`network:fetch` 口径确认后，按资产 URL 抓取复算 + 双源交叉（plugin-dist §3.4）自动核验；
- 与 CI 的对接面：workflow 发布完成后自动向组织提交登记草稿（表单预填），减少手工录入；
- 渠道健康度：仓库锚定安装的更新探测通路补全后（plugin-release.md 已知限制），渠道视图显示各通路实际可达性；
- 库包形态正式化 + 被项目插件组合的实装联调。

## 8. 验收标准

逐条对应 roadmap 第三节阶段⑥验收中的「发布包经签名发布、包哈希进入存证链」「用户通过 Spark 网络收到版本更新」两项：

1. **签名发布可核验**：一次真实发版（CI 产出 .spkg + 签名清单）经本插件登记——发布单含全部资产 sha256 / size 与验签结果，验签信任链与内核市场一致（`signed`）；任一资产哈希被篡改后登记核验必判「核验失败」且原因原样可见；
2. **包哈希进存证链**：发布单条目在组织存证链可查（`sdk.evidence.headHash()` 推进），经内核导出 API 按 domain/collection 导出存证包，独立核验 CLI 离线核验通过（链完整性 + 锚 + 名册回查三层如实分列）；篡改任一历史发布单条目后 CLI 核验必失败；
3. **用户经 Spark 网络收到更新**：成员端不访问中心化发布页——经应用市场更新探测（**内置目录签名链路**，拍板档二-11；仓库锚定通路的更新探测补全进内核 backlog 后再启用）发现新版本、验签 + 哈希校验后安装，版本公告卡片经应用会话送达（未装插件成员见纯文本摘要）；全程流量观测确认更新发现不依赖中心化发布页之外的带外通道；
4. **渠道可追责**：每条渠道推送有 append-only 记录（操作者签名 + 时间 + 结果引用），撤回版本在两节点均显示「已撤回」且无删除痕迹；
5. **权限与防抵赖**：非发布权集合成员无登记路径（业务层校验实测）；发布单签名经 `sdk.identity.verify` 独立验签；
6. **契约降级**：公告插件契约接口不存在时，登记 / 核验 / 渠道跟踪全部照常（本插件自行推卡片），无系统级报错；
7. **库组合**：发布管理库件被「项目」插件构建期组合后，发布页数据落在项目插件命名空间、与本插件独立安装形态互不串扰（沙箱孤岛纪律）。

## 9. 开放问题

1. **版本上报机制** → **已拍板（档三-25）**：opt-in 专用集合上报 + 分布视图如实标注非全量；MVP 只做集合与视图骨架；
2. **核验编排的抓取权限** → **已拍板**：验收③口径按档一-6——本机导入复算覆盖验收③（验签信任链与内核市场一致 + 发布单入链），在线抓取复算（network:fetch）非验收要件；`network:fetch` 申请口径按档二-8——发布管理（桌面限定）可申请该高危权限，安装授权时明示，移动端降级为只做登记、委托桌面端成员核验；
3. **撤回的内核侧语义** → **已拍板（档三-26）**：提协议守护 backlog；MVP 撤回 = 组织内登记 + 公告告知，已安装用户不回滚；
4. **仓库锚定安装的更新探测缺口** → **已拍板（档二-11）**：验收④走内置目录签名链路达成；仓库锚定更新探测补全进内核 backlog；
5. **发布权集合的初始化与演化** → **已拍板（档三-23）**：MVP 管理员初始化直改；发布权（供应链敏感）的后续变更挂组织治理事务，排「规则挂事务」迭代；
6. **库包的打包与分发形态** → **已拍板（档二-3）**：monorepo 双产物（安装包 + npm/git 库包）构建约定随工具链一期落地（架构任务 A33）；
7. **与公告插件的引用线形对齐** → **已拍板（档三-24）**：`releaseRef` = 发布单集合记录 id（字符串自由字段，展示级），契约落地后升级为类型化引用；
8. **英文仓库 id 与开发排期** → **已拍板（档一-5）**：id 转正 `spark-release-manager`，排期随插件群立项统一定。

---

> 关联：`code/docs/product/plugins/catalog.md`（里程碑一清单行）、`code/docs/product/roadmap.md` 第三节（阶段⑥验收）、`wiki/architecture/plugins/plugin-release.md`（打包签名与发布 workflow）、`code/docs/protocol/plugins/plugin-dist.md`（仓库锚定与清单校验权威规格）、`wiki/architecture/sync/evidence-anchoring-export.md`（存证锚定 / 导出 / 核验）、同目录 [announcement.md](announcement.md)（公告联动与契约降级口径）、[project.md](project.md)（库组合落点「发布页」）。
