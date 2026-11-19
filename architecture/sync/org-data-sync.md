# 组织数据同步设计（账号角色模型）

> 本文档重新定义组织数据的同步模型：角色绑定账号而非设备，数据职责与网关职责分离，
> 同步 API 与个人数据完全同一个（[个人数据同步·分期与插件 API](personal-data-sync-phases) §4）。
> 替代 [组织与网络设计](../identity/organization) 中"组织网关"与"K 副本策略"两节的旧模型。
>
> ⚠️ 决策变更（2026-09-10）：组织与共同体已合并为统一概念（成员分个人/组织两类，加入类型由创世策略声明；副本按全副本设备计数）。本篇涉及"叶组织/共同体域"二分与 K 副本/健康度口径的规则以 [docs/product/community/model.md](../../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53。

## 1. 认知纠偏：组织里没有节点，只有账号

旧模型把组织角色绑在节点（设备）上：网关是"2–3 个长期在线节点"，K=3 按节点计副本。
这带来与个人域完全同构的问题——同一个人换了设备，组织眼里就是"新节点"：角色失效、
成员表陈旧、副本记账失真。

新模型与个人域对齐：

- **成员 = 账号**（组织身份，见 [组织与网络设计](../identity/organization) 身份体系）；
- **设备 = 账号的端点**（deviceUid 绑定，与个人域同一套机制），不入成员表、不计副本、
  不被指派角色；
- **角色绑定账号**：账号的任一在线设备都能履行该账号的角色职责。

## 2. 三种账号角色

| 角色 | 职责 | 明确不做 |
| --- | --- | --- |
| 网关账号 | 组织地址发布、跨组织信封代收、离线信封暂存转发 | 不存组织明文数据，不是数据权威 |
| ~~数据账号~~（A14 已退役） | ~~保存 `data-accounts` 集合全量；执行插件权限钩子，响应成员查询与写入~~ | ~~不承担寻址/暂存（可兼任网关，但职责独立记账）~~ |
| 成员账号（A14：**全员数据节点**） | 全量持有 `all-members` 集合；**A14 起同为数据节点**——`data-accounts` 集合副本池 = 全体成员（复制组与 all-members 趋同），K=3 集体口径 = 全员 PC 副本合计 ≥3（⚠️ 2026-09-10 决策：K 改按全副本设备计数，待 A53 改写）；插件钩子执行点 = 任一服务节点本地 | 不计入逐账号强制指标（集体口径，不达标只提醒） |

> **A14 修订（2026-09-08，membership §4.1/§4.2）**：数据账号角色整体退役——无指定（`org_set_data_accounts`/`org_set_member_role`/`org::roles` 显式配置已移除，`dataAccounts` 字段读取即忽略、保存即老化）、无缺省角色；副本池 = 全体成员账号。下文 §3/§4 的"数据账号"表述按本条口径理解（全员数据节点）。

**推导为唯一通路**（2026-09-08 A9 / network §4.2 修订：**网关不可指定**——
指定能力不是被禁用而是不存在，`OrganizationRecord.gateways` 指定通路已移除、
存量字段读取即忽略；**数据账号仍可显式指定**）：

- **网关账号 = 全体成员候选（不可指定）**：网关职责不需要信任门槛（作恶只能
  丢密文信），谁在线谁服务；成员被移除时网关资格自动消失，无陈旧角色。
  **候选 ≠ 活跃**：全员皆候选，但同时对外发布地址/代收的活跃集由协议自限制
  在 3 个（计分推导：在线 > 最近活跃 > 小时轮换 > 字典序，叶子不履职——
  见 network §4.2），避免大组织人人发布、暂存重复；
- **数据账号缺省 = 全体管理员**：管理员按定义即"被信任的人"，与红线 1 天然
  吻合；多管理员组织自动获得 `(1,1,1)` 式跨账号副本，K=3 零配置达成；
- **管理员任免 = 数据职责自动进出**：晋升管理员即自动成为数据账号——UI 须
  明确提示"成为管理员 = 承担组织数据副本，需至少一台 PC"（接 §4 达标提醒）；
  降级自动退出数据职责，其设备上的 `data-accounts` 数据先与复制组同步确认、
  再主动清理本地——把"收不回"收敛为"不再持有"；
- **显式指定覆盖缺省（仅数据账号）**：管理员可在成员中收窄/调整数据账号
  人选（如指定某管理员不担数据职责）；显式配置作为组织结构的一部分
  （`all-members` 集合，全员同步）。网关无此入口（A9）；
- "零配置"的含义分两层：**配置层**，管理员无需理解任何角色概念，创建即用；
  **数据层**，已有的组织元数据（`org:meta`/`ct:org` 等 `accounts: all-members`
  集合）分布与旧模型逐字节一致、依然全员全量；**例外**：邀请记录
  （`org:inv:in/out:`）是 per-account 关系状态且含邀请码凭据，已退出
  all-members 回归 personal 域（仅 pdsync 自设备同步，F7 裁决，见
  [邀请记录键碰撞修复设计](org-invite-scope-fix)）；插件业务数据是新增能力，声明
  `all-members` 即等价于旧模型的全员复制，声明 `data-accounts` 才是新的
  分布行为；
- 网关暂存的信封一律密文（noise 通道加密），网关作恶只能丢信、不能读信。

## 3. 插件 API：与个人数据同一个声明

```ts
declareCollection({
  name: "finance:ledger",
  // scope 缺省 sync；同步到组织内由内核按运行空间处理，插件不感知 org/personal
  // accounts 缺省即 data-accounts；all-members 全员驻留须显式声明
  devices: "all",                 // 设备维度：all（缺省）/ pc-backup / pc-only / mobile-only
  confidentiality: "filtered",    // 保密维度：filtered（缺省）；新建组织同步集合可选 member-epoch-v1（§5）
  merge: "lww-record",
});
// encrypted 集合的授权名单 API（已随 C7 退役，留档——以下两行不再存在）：
// grantAccess("finance:ledger", [memberA, memberB]);   // 内核自动派发密钥
// revokeAccess("finance:ledger", [memberB]);           // 内核自动轮换 epoch
```

驻留是**两个正交维度**，不是 residency 一个轴（原 residency 拆分而来，
personal scope 的 residency 即 devices 轴）：

| 维度 | 取值 | 含义 |
| --- | --- | --- |
| `accounts`（org scope 专有） | `data-accounts`（缺省） | **仅数据账号**全量驻留；普通成员不驻留，按需经权限钩子查询（§5）。默认最小扩散面 |
| | `all-members` | 组织内**所有成员账号**全量驻留——组织结构（成员表/角色）、组织通讯录、组织名称与资料（内核显式声明）；插件选择此值须显式声明 |
| `devices`（两个 scope 通用） | `all` / `pc-backup` / `pc-only` / `mobile-only` | 约束每个**持有账号**内部驻留到哪类设备，语义与个人域完全一致 |

组合示例：

- `all-members + pc-backup`：组织共享文件库/相册——记录全员同步，blob 本体
  各成员的 PC eager、手机 lazy 占位；
- `data-accounts + pc-only`：业务数据只落在数据账号的 PC 上——数据账号履职
  不需要手机持有全量，手机同样是查询端；
- `all-members + mobile-only`：端侧采集类组织插件（巡检/签到凭证）——罕用，
  与个人域 mobile-only 同定位，枚举保留；

组合约束：

- ~~`encrypted` 必须搭配 `accounts: data-accounts`——all-members 全员驻留与
  "限制可见"语义冲突，声明时校验、冲突即拒绝~~（已随 C7 退役，留档）；
- org scope 的集合声明本身作为 `all-members` 系统数据全员同步（声明先行，
  与个人域同理）——数据账号合入数据前必须已知其策略；

- **驻留 ≠ 访问**：devices 只约束持久驻留；未驻留的设备经查询通道临时取
  （优先本账号其他设备，其次数据账号），本地缓存可淘汰——个人域
  pc-backup/lazy 语义的直接泛化；
- `merge`、内建 blob、`save`/`del`/`saveBlob` 语义与个人域完全一致（[个人数据同步·分期与插件 API](personal-data-sync-phases) §4）；
- 权限不进 API 调用点，由插件在声明时注册钩子（见 §5）。

## 4. 复制拓扑与 K=3 的重定义

组织数据的复制分两层，两层都是既有机制的直接复用：

1. **账号间**（org scope 复制组）：`all-members` 集合的复制组 = 全体成员账号；
   `data-accounts` 集合的复制组 = 全体数据账号。账号间走同一套
   hello/need/data + 删除日志协议，仅验签规则从"from == 自己 rootId"
   放宽为"from ∈ 复制组 ∩ 组织成员"。
2. **账号内**（personal scope 复用）：每个账号把自己持有的组织数据切片在自有
   设备间同步——**就是现有 pdsync，零新增机制**。数据账号的设备间同步天然就是
   "组织数据的个人域备份"。

由此 K=3 的口径从"组织内 3 个节点"重定义为：

> ~~**全体数据账号的 PC 类设备副本合计 ≥ 3，且每个数据账号至少 1 台 PC 计入**
> （手机不计入，与个人域同口径）。~~
>
> ⚠️ **2026-09-10 决策变更**：副本责任落在**设备层**——K 按**全副本设备**计数（不再以数据账号为计数主体、不再限定 PC 类），**成员资格是持有副本的前提**。本节下文"账号间/账号内两层 + 每账号至少 1 台 PC"的达标规则、UI 两级记账均按旧口径留档，新口径的规格化（健康度指标、达标判定、逐账号下限是否保留）待 A53 改写。

- **共同达成，而非账号内部各自 K=3**：K 保证的是组织数据整体的存续与可用，
  与拷贝挂在哪个账号名下无关；且跨账号副本是跨家庭/跨网络的真独立失败域，
  冗余质量优于同一屋檐下的多台设备（火灾/盗窃/宽带故障是相关失败）；
- **每账号下限 1 台 PC**：防止"纯靠别人凑数"的空心数据账号——它既要能响应
  权限查询/写入路由，也要名副其实地持有一份副本；
- 例：`(1,1,1)` 三个数据账号合格；`(3)` 单数据账号合格（小组织默认形态，
  与旧口径一致）；`(2,0)` 不达标；
- **不达标只提醒，不自动处置**：系统检测并高亮提示管理员（哪个账号缺设备），
  补设备/增设数据账号/撤销角色的决定权全在管理员，系统永不自动变更角色；
  数据面的副本不足自动补推可保留，角色面不动；
- UI 记账从"副本 m/K（按成员节点）"改为**两级呈现**：组织级"数据副本 m/3"
  （跨数据账号合计）+ 逐数据账号"本账号设备 n ≥ 1"达标标签；
- `all-members` 集合无 K 概念：全员全量，每个成员都是副本；
- 删除传播沿用删除日志机制，"全员确认"GC 的等待集合 = 该集合的复制组
  （`data-accounts` 集合即全体数据账号确认后才回收日志条目）。

## 5. 普通成员的按需访问与权限

> **A14/A15 改订注记（2026-09）**：本节「成员向数据账号按需查询」模型已随
> 全员数据节点（A14，membership §4.1）改变——成员即数据节点、本地直读，
> orgq 按需查询机制仅对非成员（credential/public 开放集合）与已退出成员
> 降级视图保留；读授权语义随 A15 收敛为「写时开放声明 + 读时城门」
> （membership §4.3、`protocol/community/policy`（已迁 code 仓库 docs/protocol/community/） §8），
> 旧「名册三档 + 字段掩码」读取点判定由开放声明吸收。本节以下段落保留为
> 机制档案（在线投递/缓存/离线排队口径不变）。

`data-accounts` 集合对普通成员是"可查询、不驻留"：

- **查询**：成员向任一在线数据账号发起按集合/前缀的拉取；过滤方式按
  confidentiality 分流——`filtered` 执行插件 `canRead` 钩子（~~`encrypted`
  由**内核按 readers 名单过滤**~~——已随 C7 退役，见本节末 confidentiality
  轴注记）；
- **写入**：成员写入经数据账号接收（校验成员身份 + 插件 `canWrite` 钩子），落库后
  按 data-accounts 复制组扩散；
- **插件运行位置**：`filtered` 要求数据账号设备运行对应插件（钩子在数据
  账号侧执行）；~~`encrypted` 不要求——数据账号只是密文仓库 + 名单过滤，
  无需安装业务插件~~（已随 C7 退役）；
- **缓存**：成员本地可缓存查询结果提升体验，但缓存**不是副本**：不计入任何指标、
  可随时淘汰、成员被移除时按远程指令尽力擦除；
- **离线**：全部数据账号离线 → 缓存只读（标注陈旧），新写入本地排队，数据账号
  上线后经统一同步链路收敛（与个人域离线语义相同）。

职责划分：

- **spark 提供**：组织结构（成员表/角色/分组树）、查询通道、缓存生命周期；
- **插件定义**：组织内部权限规则（按角色/分组/逐成员均可）——钩子注册在声明里，
  spark 不内置任何权限模型。

`confidentiality` 轴（**一期实现**，见 §8）：

> C7 在 2026-09 退役了 `encrypted`、集合读者名单与 owner 发钥。后续 A51 新增独立选项 `member-epoch-v1`。当前组织签署策略授权轮换，内核为每个已验绑的在册成员包裹当代域密钥。授权包随 `org:structure@v1` 复制，记录值以密文随自身集合复制。个人和组织成员均可收钥。子组织由持有子组织根私钥的现任管理员，用共同体域身份收发针对该域的 orgsync 信封。权限、应用范围与旧集合兼容见[插件数据 API §5.2](../plugins/plugin-data-api#52-成员代际加密)。以下旧 `encrypted` 设计属于历史档案。

- **目的**：`filtered` 防的是普通成员越权（靠数据账号诚实执行过滤）；
  ~~`encrypted` 额外防的是**数据账号自己**——设备被攻破/丢失/送修、人员好奇心，
  拿到的都只是密文。数据账号从"必须信任"降级为"密文仓库 + 路由"。尤其
  "数据账号缺省 = 全体管理员"扩大了明文暴露面，`encrypted` 是敏感集合的
  必要对冲~~（已退役，留档）；
- `filtered`（默认）：数据账号持明文、执行 `canRead`/`canWrite` 钩子过滤；
  信任前提是"数据账号由管理员信任的成员担任"；
- ~~`encrypted`：按访问组对称加密（epoch 轮换），数据账号只存密文，不执行
  也无法执行内容级钩子~~（已退役，留档）；
- ~~**分工：内核管密码学机械层，插件只管名单**~~（已退役，留档）：
  - 内核（全做）：存储中间件透明加解密（`save`/`read` 不暴露密码学给插件）、
    密钥生成与 epoch 轮换、密钥派发（按成员组织身份公钥加密、经 dm 信封
    定向投递）、密钥经 pdsync 扩散到成员自设备、监听授权名单变更自动触发
    派发/轮换；
  - 插件（只做一件事）：按自己的权限模型评估"谁该有访问权"，把结果**物化
    为显式账号名单**，经 API 维护（grant/revoke）。内核不需要理解插件的
    权限逻辑，只认名单这个数据——插件逻辑可以任意复杂（"金额超阈值仅
    某角色"也行），只要结论能落成名单；
- **内核不校验插件数据的写权限**。插件数据的写权限：`filtered` 由数据账号
  执行插件 `canWrite` 钩子；~~`encrypted` 由 AEAD 密码学保证——集合密钥同时
  提供完整性，非密钥持有者构造的写入解密验证失败、被读取方丢弃，"密钥持有
  者集合 = 写权限集合"无需内核再校验。残留面仅为垃圾存储（攻击者须为组织
  成员、有签名、可溯源、可限流），风险有界~~（已退役，留档）；
- ~~**名单 owner 独立于 spark 管理员**（"财务数据不想给 spark 管理员看"的解法）：
  名单结构 = `{ owners, readers }`；插件声明时指定初始 owner（如业务负责人
  本人），之后名单自治——变更 owners/readers 需**现有 owner 签名**，内核只
  验签、不理解任何业务角色；spark 管理员不天然是 owner，他要读数据必须被
  owner 加入 readers。信任模型由此解耦：spark 管理员是**基础设施**的信任
  锚点（成员表/角色/重置接管），插件数据**内容**的信任锚点是 owner；
  - 防锁死：owner 全部离开/丢光设备 → 集合锁死。恢复路径 = spark 管理员
    可发起**重置接管**（新 epoch + 新名单），但历史密文以旧密钥加密、
    接管者拿不到——**只能重启、不能偷看历史**；历史数据恢复须仍在组的
    旧读者配合重加密迁移~~（已退役，留档）；
- ~~授权名单及其**变更历史**是全员可见的组织数据（明文元数据——"谁能看"
  这件事可见，保密的只是 value）。**这是有意取舍而非泄露**：组织内"财务
  能看到财务数据"属于常识，不应作为秘密保护；全员可见同时构成审计兜底——
  任何 owner 变更、谁被加入读者，都会留下公开痕迹~~（已退役，留档）；
- ~~密钥生命周期：加入名单 = 内核以该成员组织身份公钥加密当前 epoch 密钥、
  dm 信封投递；退出/降权 = 轮换 epoch，新数据密码学不可读，历史数据不追溯
  重加密（其成员期内本就有权持有）。**密钥永不进入组织同步流量**——只走
  dm 定向投递与成员自己的 pdsync 自设备同步，数据账号间的复制组同步流量里
  只有密文~~（已退役，留档）；
- ~~`encrypted` 下数据账号无法做内容级校验（解不开）：写入真伪由 AEAD 在
  读取方验证把关，内容合法性由能解密的读取方把关~~（已退役，留档）；
- ~~元数据口径：记录 key、体积、时间戳、vv、授权名单保持明文（同步协议需要），
  加密只保护 value~~（已退役，留档）。

## 6. 与旧模型的对应与迁移

| 旧模型 | 新模型 |
| --- | --- |
| 网关节点（管理员指定 2–3 个长期在线节点） | 网关账号：缺省全体成员候选、活跃集自荐限 ~2–3；职责收窄为寻址 + 密文暂存，角色绑账号 |
| K=3 按成员节点复制、全员全量 | `all-members` 集合全员全量（无 K）；`data-accounts` 集合按全体数据账号 PC 设备合计计 K=3（⚠️ 2026-09-10 决策：K 改按全副本设备计数，待 A53 改写） |
| 火种节点承担常驻副本 | 数据账号的 PC 类设备（同一件事，主体从节点变成账号） |
| org-pull 权威成员间同步 | 收敛为统一同步协议的 org scope 账号间复制组 |
| 组织内 1:1 单聊"随组织同步链路" | 消息集合由消息插件自行声明（建议 `data-accounts` + 参与者钩子）；网关只暂存密文信封，职责不变 |

成员移除的语义变化：旧模型下被踢成员设备上的全量组织数据物理不可追回；新模型下
被踢成员只持有 `all-members` 元数据（其成员期内本就有权持有）与可擦除缓存——
`data-accounts` 数据从"收不回"变为"从未给过"。

## 7. 安全红线

1. 数据账号是 `filtered` 模式下的明文全量点：角色指派即授予全部组织数据访问权，
   仅限管理员信任的成员担任；~~`encrypted` 集合不受此约束（数据账号只持密文）~~
   （已随 C7 退役，留档）；
2. 内核的权限强制只面向内核自己的数据（组织结构/角色），两级：管理员/成员。
   插件数据的权限永远由插件负责（钩子或名单），内核不介入；~~**授权名单的
   管理权属于名单 owner（插件指定的业务负责人），不属于 spark 管理员**——
   管理员的唯一兜底是重置接管（只能重启、读不到历史）~~（授权名单/重置接管
   机制已随 C7 退役，留档）；
3. 权限钩子在**数据账号侧**执行——成员侧 UI 的隐藏只是体验，不是安全边界；
4. 网关账号不接触组织明文数据，暂存信封全密文；
5. 组织结构（`all-members` 集合）全员可见是设计前提；敏感分组信息不应放组织结构，
   应由插件放 `data-accounts` 集合自行控权；
6. ~~`encrypted` 集合只加密 value：记录 key、体积、时间戳、授权名单等元数据明文
   可见——授权名单公开是有意取舍（"谁能看财务数据"在组织内不是秘密）~~
   （已随 C7 退役，留档）。

## 8. 分期与实现排期

> O1–O4 均属一期范围（`encrypted` 一期实现），O4 排最后仅因依赖 O2/O3 的
> 声明与查询通道先行落地。字节级协议见 [protocol/org/org-orgsync](../../protocol/org/org-orgsync)；
> 插件 API 权威说明见 [插件数据 API](../plugins/plugin-data-api)。
>
> **C7 注记（2026-09）**：O4（encrypted 轴）已整体退役——acl/orgkey/
> orgkey-deliver/readers 过滤从实现删除，`confidentiality` 收缩为单值
> `filtered`（决策与删除面见 [community-affairs](../community-affairs) §5）。
> 下文 O4 条目保留为历史实施档案。
>
> **实施状态（2026-08-10）**：
> - **O1 已完成**（`aa4a851`）：角色缺省推导 + 显式覆盖（`org::roles`）、
>   网关活跃集确定性轮换限流 3、sync-state 账号键迁移、两级 K 记账概览、
>   `org_set_data_accounts`/`org_set_member_role` 接口与 UI 两级展示；
>   待打磨：晋升管理员的"承担数据副本"提示文案；O1 工作项 1（成员表
>   deviceUid 端点集聚合）未做——当前以单 nodeInfo 端点 + 账号键记账过渡，
>   多设备端点集随 O2 一并处理；
> - **P6（本模型依赖的声明式 API 地基）已完成**：声明注册表（代际/校验）、
>   `pdoc:`/`pdecl:` 入 pdsync、驻留裁剪、内建 blob（热切/调和/lazy + GC）、
>   变更通知（QuickJS onChange + iframe 桥）、iframe 桥全链（`40db8fb`/
>   `7e4ca1f`/`d51e4c5`）；
> - **O2 已完成**（工作区未提交）：声明 org 轴（accounts/confidentiality/space）
>   与校验、`org:coll:` 声明先行同步、`orgd:` 受管写、orgsync-hello/need/data
>   三信封（独立 OrgsyncOut 出站通道、per-recipient hello dlogAck、发送面按
>   复制组裁剪）、复制组验签 + 键域白名单、org 域 dlog（水位按
>   `(rootId,peerId)`）与 GC 等待集合=复制组、内建 all-members 集合
>   （org:structure/contacts/invites，键不搬家）、存量键双 dlog、能力探测
>   回退、成员表端点化（deviceUid 聚合+墓碑化+线形兼容）、doc:plugin: 迁移；
> - **O3 已完成**（工作区未提交）：orgq-req/resp（requestId 在途关联 256/30s、
>   8s 等待超时回退、分页+分批）、filtered 钩子宿主执行（QuickJsOrgqHook，
>   2s fail-closed、插件未运行降级+hello degraded 降标）、成员侧缓存
>   （5000 条淘汰）与移除擦除、离线写排队-上线 flush（send-then-delete）、
>   在线查询/写入投递三通路（QuickJS/Tauri/iframe）；
> - **O4 已完成**（工作区未提交；**后随 C7 整体退役删除**，见本节首部 C7 注记）：org:acl（创世 declaredBy 锚+时间窗+epoch
>   单调+重置不复用 epoch，经 org:structure 全员传输）、透明加解密
>   （AES-256-GCM、AAD 绑定、epoch 标签，save/read 对插件透明）、orgkey-deliver
>   （根签名信封+域身份 body 签名、X25519+HKDF+AES-GCM box、grant 逐 epoch/
>   revoke 轮换/离线 pending）、内核 readers 过滤（删除收 readers+审计）、
>   accessKey 成员表分发（仅本人可改）、grantAccess/revokeAccess/listAccess
>   双通路（权限+前缀归属+orgId 绑定）；安全评审 R/O 系发版门槛项全闭合；
> - **测试基线**：core lib 340、kernel_orgsync_inbound 35（多轮稳定）、
>   unit_org 162、org_vectors 10、src-tauri 166 全绿，cargo check 零 warning；
> - **挂账**：~~双端/三端真实联调（O2 验收）~~ **已收口（2026-09-02，PASS）**——
>   见 [testing/org-o2-acceptance](../../testing/org-o2-acceptance)；联调新发现两项
>   **已实施（2026-09 落地，1173 测试全绿，评审待收尾）**：F1 成员表
>   whole-record LWW 丢更新 → [org:meta 结构化合并设计](org-meta-lww-fix)
>   （实施后 §4 字段组并发期望矛盾经裁决按方案 A 收口为已知残余，见该文
>   §4 裁决注记）；F2 成员侧声明 declaredBy 与 acl 创世锚冲突 →
>   [声明全员同步与确定性收敛设计](org-acl-genesis-fix)；
>   **F1/F2/F3 e2e 终验通过（2026-09-02 晚，规避编排移除后直验）**；
>   **F7（已收口，2026-09-03 联调复跑确认）**：入站邀请记录键碰撞 + 无 pmeta
>   覆盖（多被邀请人 join 间歇失败 ~5/8，详见验收记录 §3 F7）——邀请记录
>   （in/out）退出 org:invites 全员集合回归 personal 域 + 入站写显式记账 +
>   unlock 存量迁移，不 rekey、零键迁移，见
>   [邀请记录键碰撞修复设计](org-invite-scope-fix)；评审通过
>   （review/org-f7-review），协议会签通过
>   （protocol/org/f7-invite-scope-cosign），§2 口径已同步修订；
>   **收口条件达成：org_orgq 复跑 10 轮 F7 签名零复现（9 绿 + 1 次 F6 worker
>   停滞抖动）+ 7 场景全量 7/7**；
>   ~~**F6 worker 出站停滞**~~ / ~~**F8 成员表丢新成员**~~ **均已收口
>   （2026-09-03 深夜联调复跑确认）**——F6 修复（[org-sync-stall-fix](org-sync-stall-fix)，
>   评审 org-f6-review）：tick 注入合并 + 四阶段超时 + 心跳日志 + 故障注入，
>   复跑确认停滞签名消除；F8 修复（[org-meta-rmw-fix](org-meta-rmw-fix)，评审
>   org-f8-review）：`update_record_atomic` 原子段 + 写入口全收敛 + 收侧 WARN。
>   **收口复跑：org_orgq 连跑 15 轮全绿、收侧「members 减少」WARN 归零、
>   8 场景全量 8/8**（验收记录 §3 F8/§5）；
>   golden vectors 缺 orgsync/orgkey/
>   acl 组；orgkey pending 重投：**hello 触发重投接线已落地（2026-09，
>   测试全绿）**；两项残余（收端暂存重评估 + `orgkey:pending:` 键迁出
>   同步命名空间）按裁决实施完毕，见
>   [org-acl-genesis-fix §7](org-acl-genesis-fix)；
>   replica.rs overview 记账切 orgsync 平面：**前置已落地（阶段二，
>   orgsync 反哺记账）；K 口径细分（all-members 无 K / data-accounts 按
>   （数据账号×PC 设备）计 K=3）裁决已定、待实施，见
>   [org-followups-batch2 §1](org-followups-batch2)**；
>   ~~已退出成员 wm 键清理~~ **已收口（阶段二）**；
>   ~~QuickJS 后台运行时内同步在线查询（当前经桥承担）~~ **方案已定、
>   待实施**（[org-followups-batch3 §3](org-followups-batch3)）；
>   ~~host_env.rs/inbound_dm/orgsync.rs 两既有超限文件待拆~~ **已收口
>   （阶段二）**；晋升管理员提示文案；
>   **两项普查已执行（阶段二）并裁决**：friend 系 7 个 raw 调用点 +
>   `_pdsync` 函数 raw 句柄普查（F7 遗留）——真实朋友记录两点补本机
>   记账、自记录/快照路径维持现状，见
>   [org-followups-batch2 §2](org-followups-batch2)（待实施）；
>   **阶段四A（per-member 分拆 + legacy 退役）**：P0–P2 已实施、评审
>   通过（org-p1-split-review / org-p2-channel-review，1229 全绿）；
>   P2 评审上报两疑点已裁决（stub 压低 pmeta.ts=0；对账触发收紧为
>   「invitee 自写分量到达」），裁决实现经 org-p2-rulings-review 会签
>   （1232 全绿），见
>   [org-member-split-and-legacy-retirement §10](org-member-split-and-legacy-retirement)；
>   **P3（legacy 出站停发）已实施**；**P4（入站清除）用户拍板立即执行
>   （2026-09，推翻初裁 B 的「线上数据保护」前提），C8/P4 已执行完毕——
>   legacy org-share/org-pull 平面整体退役删除**——符号级最终删除
>   清单 + 随迁点去向 + 协议影响清单冻结于
>   [org-member-split-and-legacy-retirement §11](org-member-split-and-legacy-retirement)；
>   P2 遗留挂账归宿：多设备擦除账号级传播已在 P3 落地（wipe 经
>   delete_personal 墓碑 + pdsync 覆盖自设备）；claim 残留函数与 pull
>   空壳 plumbing 入 P4 删除清单（§11.1）；
>   **联调前置（2026-08-31 记；2026-09 已修复）**：org 域 vv
>   计数仍是 per-key（`sync/meta.rs::generate_updated_meta`、
>   `inbound_dm/orgq.rs` 墓碑 bump）——个人域同构的「折叠失明」缺陷
>   （同集合第二条记录对已持首条的成员不可见，见 sync-storm-fix §Z.4）
>   在 orgsync 平面未修；已按 [org 域 vv 折叠失明修复设计](org-vv-fix)
>   修复（`org_tombstone_local` 原语 + 共享序号分配器收口），复现回归
>   与双端收敛用例已绿（repro_org_fold 4、kernel_orgsync_inbound 36），
>   评审通过（见 review/org-vv-fix-review）。

### O1 概念账号化（前置：不动同步协议，先改模型与记账）

工作项：

1. 成员表端点化：`OrganizationMember.nodeInfo`（单 peerId）改为按 deviceUid 聚合的
   端点集（复用个人域 deviceUid 绑定与同设备陈旧 peerId 墓碑化机制）；
   nodeInfoClaim 回填链路不变，仅落库键从 peerId 维度改为 deviceUid 维度；
2. 角色配置（2026-09-08 A9 修订）：`OrganizationRecord.gateways` 指定通路
   **已移除**（存量字段解析兼容、读取即忽略、保存即老化）——网关候选 = 全体
   成员，活跃集计分推导（network §4.2）；数据账号 = 全体管理员（role=='admin'），
   `dataAccounts` 显式覆盖字段（rootId 列表，可选）保留；
3. 网关活跃集推导：连接管理按计分（在线状态 + 最近活跃 + 设备类型 + 确定性
   轮换）选择 3 个活跃网关，替代"固定 2–3 节点"假设；
4. K 记账重写：org-sync-state 从"按成员 peerId"改为"按数据账号 × PC 设备"
   （deviceClass=pc 计入）；UI 两级呈现（组织级 m/3 + 逐账号 n≥1 达标标签）；
   不达标仅高亮提醒，无自动处置。

验收：成员换设备（同 deviceUid 新 peerId）角色与记账不漂；晋升/降级管理员
自动进出数据职责并有 UI 提示；`getOrgSyncOverview` 输出新口径。

### O2 声明 API 与复制组同步（协议主体）

工作项：

1. `declareCollection` 支持 org scope：accounts/devices/confidentiality 轴校验
   （encrypted+all-members 拒绝）；声明记录 `org:coll:` 全员同步（声明先行）；
2. VersionedStorage 中间件支持 org 前缀（`orgd:`）受管写：put/delete 自动
   pmeta/墓碑/删除日志（dlog 按 (orgId, collection) 作用域）；
3. orgsync 三信封（[org-orgsync §20.3/§20.4](../../protocol/org/org-orgsync)）：复制组发现（roles
   声明）、验签规则（from ∈ 复制组 ∩ 成员表）、hello 防抖触发复用个人域 watcher；
4. 存量迁移：org:meta / ct:org / org:inv 改写为内建 `all-members` 集合；
   org-pull/org-share 出站改能力探测回退、入站保留（灰度口径同
   [personal-data-sync-phases §1.1](personal-data-sync-phases)）；
5. 插件 `doc:plugin:` 旧通道下线为 declareCollection 迁移（映射见插件数据 API 文档）。

验收：双端/三端联调——新增/修改/删除/离线补拉/解散重建五组用例；
旧端回退路径验证；删除日志 GC 等待集合 = 复制组的正确性测试。

### O3 按需查询通道与权限钩子

工作项：

1. orgq-req/orgq-resp（[org.md §20.5](../../protocol/org)）：查询分页、写入受理、
   按 from 限流；
2. filtered 钩子执行：数据账号侧后台运行时承载 `canRead`/`canWrite`
   （插件未运行的数据账号对该集合降级为只存不服务，并在 hello roles 中降标）；
3. 成员侧缓存：独立命名空间（`orgq:cache:{orgId}:{collection}:`），可淘汰、
   不计副本、成员移除时按指令尽力擦除；
4. 离线语义：数据账号全离线 → 缓存只读（UI 标注陈旧）+ 写入本地排队。

验收：权限过滤正确性（钩子拒绝/名单拒绝/通过三组）；缓存淘汰与擦除；
全离线排队-上线收敛；插件未运行时的降级行为。

### O4 encrypted 落地（**已随 C7 退役**，留档）

> **已退役（C7，2026-09）**：本阶段交付物（acl 记录与合并、透明加解密、
> orgkey-deliver、readers 过滤、grantAccess 族 API）已从实现全部删除——
> 见本节首部 C7 注记与 [community-affairs](../community-affairs) §5。
> 以下工作项与验收保留为历史实施档案。

工作项：

1. acl 记录（`org:acl:`）+ owner 签名合并规则 + 创世自签 + 管理员重置接管
   （[org.md §20.7](../../protocol/org)）；
2. 存储中间件透明加解密：AES-256-GCM、AAD 绑定、epoch 标签（§20.2.2）；
   密钥表 `orgkey:`（personal 域，经 pdsync 扩散自设备）；
3. orgkey-deliver（§20.6）：grant 逐 epoch 投递、revoke 轮换、离线暂存到达；
4. 内核 readers 名单查询过滤（§20.5 encrypted 分流）；
5. 插件 API：`grantAccess`/`revokeAccess`/`listAccess`（owner 侧）。

验收：非 readers 查询拿不到元数据（denied）；伪造写入解密验证失败被丢弃；
revoke 后新数据对该成员不可读（旧数据仍可读——成员期内有权持有）；
重置接管能重启集合但读不到历史；密钥不出现在任何组织同步流量中（流量审计）。
