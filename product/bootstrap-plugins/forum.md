# 论坛/讨论板插件 产品设计（自举）

> 状态：草案 v0.2（2026-10-09 拍板后修订，待评审）
>
> 依据：`code/docs/product/plugins/catalog.md`（里程碑一清单：「论坛/讨论板——开发讨论、方案沉淀的主题讨论区，可由 spark-example 演化」）、`code/docs/product/plugins/plugin-types.md`（应用视图插件定位）、`code/docs/product/roadmap.md` 第三节（阶段⑥验收）、`wiki/architecture/community-affairs.md`（事务/议题背景与 SDK 能力面）。演化基线为 `code/plugins/spark-example/` 真实源码（0.1.3，已上架应用市场），逐项复用评估见第 5 节。

## 1. 定位与目标场景

**定位**：自举阶段⑥的**应用视图插件**（plugin-types §4：最表层、最可替换的一类；官方论坛客户端只是参考实现，不具特殊地位）。承载 Spark 开发共同体的**主题式异步讨论**——与「项目」插件的事务/议题（带采纳/关闭规则的决策容器）分工：论坛管**发散的讨论与方案沉淀**，议题管**收敛的决策**。论坛里聊成熟的方案，经引用进入议题形成决议。

目标场景（自举社区日常）：

1. **开发讨论**：「SDK 桥协议要不要加事件订阅」「移动端副本策略怎么定」——有主题、有楼层、可沉淀的慢讨论，区别于会话消息的即时闲聊；
2. **方案沉淀**：设计草案、技术调研以主题帖发布，经讨论修订后成为团队的公共知识，可被议题/文档长期引用；
3. **新成员补课**：按板块浏览历史主题，签名与存证保证帖子内容未被事后篡改；
4. **演进预留**：内核 affair 容器落地后（community-affairs C11「议题客户端（论坛形态）」），本插件是**公共议题平台参考客户端**的演化母体——数据结构按此方向预留（见第 3、10 节）。

**不是什么**：不是决策工具（无表决/采纳规则，那是事务类型插件的事）；不是即时聊天（消息走会话，不重复造）；不是文档库（定稿文档归「项目」插件的文档件，论坛帖是讨论过程记录）。

## 2. 用户角色与核心流程

**角色**（权限控制在业务层实现，对齐 spark-example 的 `canPublishPost` 模式与开发指南 §8「权限控制在业务层实现」）：

| 角色 | 来源 | 能做什么 |
|---|---|---|
| 组织管理员 | 内核名册角色（`sdk.runtime` / `org:read`） | 建/改/归档板块；置顶、加精、关闭主题；发主题、回帖 |
| 组织成员 | 名册角色 | 发主题、回帖、编辑自己帖子的新版本（见 §3 编辑语义）、浏览全部 |
| 外部成员 / 未装插件者 | — | 经应用消息**声明式摘要**看到纯文本通知（消息自描述，对齐 spark-example `buildPostSummary` 的可达性约定） |

**核心流程**：

1. **开板块**（管理员）：设定名称、简介、默认排序；板块即长期主题分区（如「内核」「SDK」「发布」「产品」）；
2. **发主题**（成员）：选板块 → 标题 + 正文（长文）→ 可选域身份签名 → 写入 append-only 集合 → 本机即时通知 + 各成员设备同步后本地生成通知（服务号模型 §20.4.3）；
3. **讨论**（成员）：楼中楼回复（两级，对齐 spark-example `buildCommentThread` 结构）；回复可签名；
4. **沉淀**（管理员/楼主）：主题标记「已解决/已沉淀」，精华主题在板块顶部聚合；成熟结论由人引用到议题（事务）中走决策；
5. **阅读与追溯**：按板块/状态浏览；验签徽标沿用「重算后比对」模式（spark-example `verifyPostSignature`），任何成员可核验帖子未被篡改。

## 3. 数据模型（板块/主题帖/回复的集合与记录结构）

集合命名换新域前缀 `forum_*`（插件域为 `plugin:spark-forum`，新插件无存量迁移问题；spark-example 的 weibo→spark-example 更名教训已注明「更名/改域属不兼容升级」，此处全新开始）。同步策略声明沿用「写入前必须声明、启动时统一声明一次」的 `ensureCollectionsDeclared` 模式。

| 集合 | 同步策略 | 说明 |
|---|---|---|
| `forum_org_config` | lww | 组织级配置（创建者、开通时间），对齐 `weibo_org_config` |
| `forum_boards` | lww | 板块记录：可改简介/归档，覆盖语义符合「当前生效配置」直觉 |
| `forum_topics` | append-only | 主题帖：内容型数据仅追加、自动链式存证；编辑与状态变更不发覆盖，发**新版本/事件记录**（见下） |
| `forum_replies` | append-only | 回复（两级楼中楼） |
| `forum_topic_events` | append-only | 主题状态事件（置顶/加精/关闭/已解决），操作者 + 理由 + 时间，治理动作全部留痕可审计 |

**Board**：`{ id, orgId, name, intro, sort, archived: boolean, createdBy, createdAt, updatedAt }`

**Topic**：`{ id, orgId, boardId, title, content, contentFormat, tags[], authorRootId, createdAt, signature?, supersedesId?, replyCountSnapshot? }`
- `contentFormat`：`plain | markdown`（MVP 定其一，见 §10）；
- `signature`：可选域身份签名，载荷沿用 `{orgId}:{topicId}:{authorRootId}:{内容哈希}` 四元组绑定模式（`buildPostSignPayload`），把组织、帖子、作者、内容指纹编进载荷，防剪贴重放与作者字段替换；
- **编辑语义**：append-only 下「编辑」= 发一条 `supersedesId` 指向旧版的新记录，视图只展示最新版，历史版本仍在链上可审计——不留「事后改帖」的暗箱；
- 状态（open/resolved/featured/pinned/closed）**不放在 Topic 记录里**，由 `forum_topic_events` 按时间序推导——append-only 集合不做覆盖，状态是派生量。

**Reply**：`{ id, orgId, topicId, parentReplyId?, content, authorRootId, createdAt, signature? }`（结构对齐 `WeiboComment`，两级楼中楼经 `parentReplyId` 组装）。

**TopicEvent**：`{ id, orgId, topicId, kind: 'pin'|'unpin'|'feature'|'resolve'|'close'|'reopen', operatorRootId, reason?, createdAt, signature? }`——治理动作签名留痕，对齐「治理类数据另标 governance」的精神；是否声明 `governance: true` 见 §10。

**正文长度**：放弃 260 字微博约束；主题帖上限建议 20000 字，回复 5000 字（参数集中在 model 层，同 `WEIBO_MAX_TEXT_LENGTH` 的写法）。超限长文/附件走 `sdk.content` blob（cid 入帖），见 §5 需新增项。

## 4. 界面与交互要点

三栏式桌面布局（移动端单栏逐层递进），技术形态完全沿用 spark-example 已验证的：Vue 3 + Element Plus 自包含 bundle、iframe 桥自挂载 `#app`、vite 多入口（主视图 + message-card 独立 bundle）。

- **板块列表页**：板块卡片（名称/简介/主题数/最近活跃）；管理员有「新建板块」入口；
- **板块页**：主题列表，排序 = 置顶优先 + 最近回复倒序；状态标签（已解决/精华/已关闭）；发帖按钮；「刷新/手动同步」沿用 `syncOrganizationData`（`org:sync`）；
- **主题详情页**：标题 + 作者 + 签名徽标（点击可验签，「重算后比对」）+ 正文 + 楼层回复（两级）+ 回复框；管理员操作区（置顶/加精/关闭，填理由入事件流）；
- **组织选择器与角色徽标**：沿用 `ExampleView.vue` 的头部模式（当前组织下拉、`listMineOrganizations`、管理员/成员角色 tag）；
- **消息卡片视图**（`message-card`）：主题卡片 = 标题 + 板块 + 摘要预览 + 「查看/去回复」动作，回调经 `onCardAction` 定位到对应主题；未装插件的设备渲染声明式纯文本摘要（`【新主题·板块名】标题` / `【新回复】主题标题：预览…`），summary 强制、自成一体；
- **通知**：发帖者本机即时回音 + 成员侧同步后本地生成，localStorage 去重台账，遇内核限流（10 条/60s）中止本轮留待下次——整套机制照搬 spark-example 的 `notifyNewPost` / `notifyTimelinePosts` 双路径；
- **体验红线**：普通成员全程无感「集合/同步策略」概念；未加入任何组织时空态提示（沿用现有 `el-empty` 模式）。

## 5. 从 spark-example 演化的复用评估（逐项）

评估基线为实际读到的源码（manifest 0.1.3、`index.ts`、`model.ts`、`service.ts`、`ExampleView.vue`、`post-card.ts`、`background.ts`、`vite.config.ts`）。

### 可直接复用（照搬模式，小改参数）

| 项 | 源码出处 | 复用方式 |
|---|---|---|
| iframe 桥入口与多视图分发 | `index.ts`（`connectPluginBridge` 握手 → `__sparkPluginSDK` 注入 → 自挂载 `#app`；按 `__sparkPluginView` 分发主视图/卡片视图） | 结构原样沿用，换视图组件 |
| message-card 独立 bundle 引导 | `post-card.ts`（独立 vite 入口、cardData 经 props 传入） | 原样沿用，卡片 data 放 `{topicId, orgId}` 引用（沿用「data 只放引用、正文经 docs 查询」的纪律） |
| 服务层集中 SDK 调用 | `service.ts`（视图不直接碰 `sdk.docs`，全部经 service 层，便于单测与权限审计） | 架构纪律沿用 |
| 集合声明模式 | `ensureCollectionsDeclared`（幂等、启动统一声明） | 原样沿用，换集合名与策略 |
| append-only + lww 选型理由 | `WEIBO_COLLECTION_SCHEMAS` 注释（内容型 append-only 自动存证、配置型 lww） | 决策框架沿用（见 §3 表） |
| 签名载荷与验签 | `buildPostSignPayload`（orgId+postId+作者+内容哈希四元绑定）、`verifyPostSignature`（重算后比对，不回放随帖 payload）、`signPost`（拒绝授权降级不阻断） | 模式原样沿用；FNV-1a 纯 TS 哈希可直接搬（沙箱不假设 WebCrypto） |
| 双路径应用消息通知 | `notifyNewPost`（发帖者本机即时）+ `notifyTimelinePosts`（成员侧同步后本地生成）+ localStorage 去重台账 + 限流中止 | 机制照搬，摘要文案换 |
| 两级评论树组装 | `buildCommentThread`（postId 过滤 + parentCommentId 分桶 + createdAt 排序） | 逻辑原样，字段改名 |
| 文档结构演进纪律 | `model.ts` 头注（只加可选字段、不改不删既有字段；signature 为可选新增） | 作为本插件后续版本演进纪律沿用 |
| UI 骨架 | `ExampleView.vue`（组织选择器、角色 tag、刷新/手动同步、el-alert/el-empty 空态）、Element Plus 自包含构建、`vite.config.ts` 多入口 | 布局模式沿用，组件按论坛改版 |
| 单测模式 | `tests/`（mock SDK 驱动 service 层） | 测试结构沿用 |

### 需改造（机制在、语义要变）

| 项 | 现状 | 改造点 |
|---|---|---|
| 发帖权限 `canPublishPost` | 仅管理员可发帖、全员可评论 | 反转为**全员可发主题与回复**；管理员权限移到板块管理与主题治理操作；板块级发言限制（如公告式只读板块）做成板块配置字段 |
| 长度约束 | `WEIBO_MAX_TEXT_LENGTH = 260` 字微博体 | 放宽为主题 20000 / 回复 5000 字，参数化集中在 model 层 |
| 数据形状 | 平铺时间线（post → comment） | 三层结构（board → topic → reply），查询从「按 orgId 过滤」变为「boardId / topicId 二级过滤 + 状态派生」 |
| 消息摘要 `buildPostSummary` | 固定 `【新帖】` 前缀 | 按事件类型分化（新主题/新回复/状态变更），前缀带板块名；summary ≤200 字符约束不变 |
| 集合与域 | `weibo_*` 集合 + `plugin:spark-example` 域 | 全新 `forum_*` + `plugin:spark-forum`；**不做旧数据迁移**（示例插件数据无保留价值，且其自身已声明更域不迁移先例） |
| 组织配置 `ensureOrgConfig` | 单文档 lww | 沿用但扩字段（板块初始化标记、默认板块种子） |
| 卡片回调 | 「去评论」定位到帖子 | 「去回复」定位到主题并滚动楼层 |
| supportedSpaces | `["org", "personal"]` | 收敛为 `["org"]`——开发讨论是组织场景，个人空间无讨论对象 |

### 需新增（spark-example 没有的能力）

| 项 | 内容 | 依赖 |
|---|---|---|
| 板块管理 | 建/改/归档板块的界面与 `forum_boards` 集合 | 无新依赖 |
| 主题状态机 | `forum_topic_events` 事件流 + 派生状态（置顶/精华/已解决/关闭） | 无新依赖 |
| 编辑=新版本 | `supersedesId` 版本链与「只看最新版」视图 | 无新依赖 |
| 长文与附件 | 超上限正文/图片附件走 `sdk.content` blob（内容寻址、持有即做种），帖内只存 cid | SDK `content` 模块（community-affairs §7.2 已列，`storage:read/write` 权限复用） |
| 议题引用 | 帖内可粘贴议题/事务 ID，渲染为链接卡片，点击跳转「项目」插件 | 插件间跳转/契约机制——**契约层为设计草案未实现**（plugin-types「插件之间」状态说明），MVP 退化为纯文本引用 |
| 只读监督接口 | `listTopics` / `listBoards` 等 readonly 契约方法，供监督/聚合方消费 | 同上，契约未实现，记入 §10 |
| 后台运行时 | `background.ts` 回声 Bot 仅为教学演示，论坛是否需要后台任务（如定期汇总） | QuickJS 后台能力现状有限，MVP 不用 |

## 6. 插件间组合关系

按 plugin-types「插件默认互为数据孤岛、经内核中介契约协作；契约层尚未实现」的现状与「项目插件以库依赖做构建期组合」的方向：

| 对方 | 关系 | MVP 形态 | 终态方向 |
|---|---|---|---|
| 项目（议题）插件 | 讨论 → 决策的上下游：论坛沉淀的方案被议题引用；议题讨论区的界面件可由本插件的 UI 组件演化 | 纯文本引用议题 ID | 「项目」以**库包（library package）**构建期复用本插件的主题/回复 UI 组件与 schema（已拍板：project.md §5.1 库依赖表认领为「论坛讨论组件（远期候选）」，X4）；议题本体是 affair 容器 |
| 公告通知插件 | 单向：论坛不产生公告；管理员可用公告推「必看主题」 | 各自独立 | 公告卡片链接到论坛主题 |
| 问题反馈插件 | 反馈帖在论坛讨论、确认后回流为开发事务 | 人工搬运 | 契约接口一键「转为议题」 |
| 积分规则包（自举版） | 高质量主题/被采纳方案是贡献评定输入 | 规则包外人工评定 | 契约提供「可锚定的数据快照」（主题+采纳状态+存证锚）供发行策略引用 |
| 监督类插件 | 论坛暴露只读接口供聚合 | 未启用时降级显示（契约未实现，不阻塞） | readonly 契约 + 优雅降级 |

降级纪律沿用 hoa-plugins 与 spark-example 的先例：一切跨插件依赖 `required: false`，缺失即降级、不阻塞主流程。

## 7. manifest 声明草案

```json
{
  "id": "spark-forum",
  "domain": "plugin:spark-forum",
  "name": "论坛",
  "version": "0.1.0",
  "entryView": "default",
  "description": "组织主题讨论区：板块、主题帖与楼中楼回复，签名防抵赖与链式存证，面向开发讨论与方案沉淀。",
  "category": "foundation",
  "icon": "assets/icon.svg",
  "supportedSpaces": ["org"],
  "views": [
    { "id": "default", "type": "app", "title": "论坛" },
    { "id": "topic-card", "type": "message-card", "title": "主题卡片" }
  ],
  "permissions": ["storage:read", "storage:write", "org:read", "org:sync", "message:app", "identity:sign"],
  "sdkVersion": "1",
  "window": { "defaultWidth": 1080, "defaultHeight": 720 },
  "package": {
    "updateManifestUrl": "<待定，随分发仓库锚定迁移>",
    "packageName": "spark-plugin-spark-forum-0.1.0.spkg"
  }
}
```

说明：

- 权限面与 spark-example 完全一致（六项均为已生效权限）——**MVP 不申请任何未落地的高级权限**；`identity:sign` 保持「使用时询问、拒绝降级不阻断」语义；
- 不声明 `background`（QuickJS 后台的 echo bot 是教学演示，论坛 MVP 无后台任务）；
- `category` 已统一为 `foundation`（X7 已拍板：自举插件群统一 foundation，catalog 定位即基础件，不再沿用 spark-example 的 `social`）；`window` 取比默认 880×620 更宽的三栏布局初始尺寸（合法范围内）；
- 仓库声明文件 `spark-plugin.json` 对照示例另配（`category: "foundation"`，与 manifest 一致；release asset 命名规则），id 随分发模型迁移为规范化仓库地址的纪律不变；`spark-forum` 已随七插件 id 统一拍板转正（档一-5）。

## 8. 分期：MVP / 后续

**MVP（自举必需，全部用已落地能力）**：

1. 板块管理（管理员建/改/归档）+ 板块列表与板块页；
2. 主题帖：标题 + 长正文（纯文本或 markdown 其一）、全员可发、append-only + 签名可选 + 验签徽标；
3. 两级楼中楼回复、签名可选；
4. 编辑=新版本（supersedesId）与历史版本可查看；
5. 主题状态事件流（置顶/已解决/关闭）与派生状态标签；
6. 消息卡片 + 双路径本地生成通知 + 声明式摘要降级；
7. 单测覆盖 model/service 层（沿用现有测试模式）。

**后续（依赖未落地能力或真实使用反馈）**：

1. 搜索与标签筛选（本地数据先做起）；
2. 附件/超长正文走 `sdk.content` blob；
3. 与「项目/议题」的引用卡片与跳转（待插件间契约/库包机制）；
4. 只读监督契约接口（`listTopics`/`listBoards`，供监督聚合）；
5. affair 容器落地后演化为公共议题客户端形态（community-affairs C11）；
6. 积分联动：贡献快照供规则包锚定（经济内核 2026-10-07 已决策暂缓，节奏随其恢复）；
7. 板块级发言策略（只读公告板块、凭证门槛板块——门槛插件体系就位后）。

## 9. 验收标准

对照 roadmap 第三节自举验收中属于本插件的部分：

1. **讨论在 Spark 内进行**：开发共同体的技术讨论主题帖与回复全部经本插件产生，数据经 org 同步到达全部成员设备，断网重连后收敛一致；
2. **方案可沉淀可检索**：板块/主题结构下能找到历史方案帖；帖内容经 append-only + 链式存证，任何成员可用验签徽标与 `sdk.evidence` 只读核验证明未被篡改；
3. **可达性不依赖安装**：未装插件的成员设备在应用会话收到自成一体的纯文本摘要（消息自描述）；
4. **权限与降级**：签名授权被拒时帖子照发（少徽标）；消息限流时不丢帖、通知下轮补齐；非组织成员无写入入口；
5. **治理留痕**：置顶/加精/关闭等操作全部在 `forum_topic_events` 留痕、操作者可验签；
6. **可替换性自证**：插件卸载重装后数据原样还在（数据在内核同步层、属于组织，视图可换——plugin-types §4 的应用视图定义）；
7. 移动端（Android）单栏布局可用。

## 10. 开放问题

1. **正文格式** → **已拍板（档三-9）**：MVP 纯文本；markdown 随渲染选型（含 iframe 沙箱 XSS 面评估）后续加；
2. **与 affair 容器的边界与迁移** → **已拍板（档三-27）**：MVP 独立 `forum_*` 集合不动，数据结构按议题客户端方向预留；迁移问题等内核 affair 容器全量落地后再议；
3. **插件间契约未实现** → **已拍板（档一-1）**：插件间契约不作为阶段⑥任何验收项前置，MVP 全部按降级形态执行，契约接入排后续迭代；
4. **状态事件集合的同步策略** → **已拍板（档三-10）**：`forum_topic_events` 用 append-only 即可（它是内容管理动作非决议），不声明 `governance: true`；
5. **板块治理权限来源** → **已拍板（档三-11）**：MVP 读内核名册管理员角色；版主权排门槛插件体系就位后；
6. **通知噪音** → **已拍板（档三-12）**：「回复不通知、仅新主题通知」，真实使用后校准；
7. **移动端长文写作体验** → **已拍板（档三-13）**：随移动端表单适配一起做，不单独拍；
8. **删除诉求** → **已拍板（档三-14）**：以「关闭 + 隐藏」事件表达 + 提交时如实告知不可收回；
9. **英文仓库 id、分发仓库锚定地址与开发排期** → **已拍板（档一-5）**：id 转正 `spark-forum`，排期随插件群立项统一定。
