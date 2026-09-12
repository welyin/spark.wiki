# org-orgsync
> 状态：设计定稿，实现中。基于账号角色模型的新同步协议。
>
> ⚠️ 决策变更（2026-09-10）：组织与共同体已合并为统一概念（成员分个人/组织两类，加入类型由创世策略声明；副本按全副本设备计数）。本篇涉及"叶组织/共同体域"二分的规则（含 `org:genesis:`/`org:policy:` 键域语义与成员种类约束）以 [docs/product/community/model.md](../../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53。

## 20. orgsync：组织数据同步协议（账号角色模型）

> 状态：**设计定稿，实现中**（分期与验收见 [组织数据同步](org-data-sync) §8）。
> 上线后与 §4–§12 的 org-share/org-pull 旧链路并存一个版本；**阶段四A P3
> （2026-09）起旧链路出站已停发**（能力探测回退一并删除）；**C8/P4 起入站面
> 亦已统一清除，legacy org-share/org-pull 平面整体退役（已删除，留档）**——
> §20.8 保留为历史协议档案。
> **C7（2026-09）**：O4 encrypted 轴整体退役——`confidentiality` 收缩为单值
> `filtered`，`orgkey-deliver` 信封、`org:acl:` 授权名单键域、`orgkey:`
> 密钥表与内核 readers 过滤一并从实现删除（决策见
> [community-affairs](../../architecture/community-affairs) §5）；§20.2.2/§20.6/§20.7
> 及相关条目保留为历史协议档案，文中逐处标注。

### 20.1 总览

三族信封，全部走 dm 直连——信封线形、root 身份签名、新鲜度窗口、按 from 限流
均沿用 `p2p-dm`（已迁 code 仓库 docs/protocol/p2p/） dm 信封规则；`from`/`to` = 成员 rootId：

| kind | 方向 | 用途 |
| --- | --- | --- |
| `orgsync-hello` / `orgsync-need` / `orgsync-data` | 复制组成员互发 | 反熵同步（语义对齐 pdsync §5，维度从 category 换成 (orgId, collection)） |
| `orgq-req` / `orgq-resp` | 成员 ↔ 数据账号 | 按需查询 / 写入受理（O3） |
| ~~`orgkey-deliver`~~ | 名单 owner → reader | encrypted 集合密钥定向投递（O4）——**已退役（C7）**，随 encrypted 轴删除，留档见 §20.6 |

**授权校验**（取代 pdsync 的 `from == 自己 rootId` 规则）：

1. 公共前置：`from` ∈ 本地 `org:meta:{orgId}` 成员表，且信封验签/新鲜度通过；
2. orgsync 同步类：另要求 `from` ∈ 该集合**复制组**——`accounts: all-members`
   集合 = 全体成员；`accounts: data-accounts` 集合 = 当前数据账号集（含缺省推导的
   全体管理员）；不符**统一回 `rejected` 应答**（不区分 org 不存在/非成员/非复制组，
   消除资格探测 oracle）；hello 因逐集合裁决，对非复制组集合**逐集合跳过**、
   整体应答不受影响；
3. **键域白名单**：`orgsync-data` 逐条校验记录键属于信封声明集合的
   `orgd:{orgId}:{name}@v{version}:` 前缀（或 `org:coll:` 保留前缀），
   不符**整批拒收**——复制组成员信任基弱于自设备，键域校验不可省
   （对齐 pdsync §8.4 红线先例）；
3. orgq：`orgq-req` 只接受组织成员；`orgq-resp` 只接受数据账号且须为对应 req 的应答；
4. ~~orgkey-deliver：只接受当前 acl `owners` 成员（§20.7）~~——**已退役（C7）**，
   该信封与 acl 校验链已随 encrypted 轴删除；

### 20.2 存储键与记录线形

| 键 | 值 | 同步范围 |
| --- | --- | --- |
| `org:coll:{orgId}:{name}@v{version}` | 集合声明记录（§20.2.1），代际内不可变 | `all-members` 系统数据，全员同步（声明先行） |
| `orgd:{orgId}:{name}@v{version}:{key}` | 数据记录 + `pmeta:` 同款 DocMeta | 按声明的 accounts 复制组 |
| `dlog:org:{orgId}:{name}@v{version}:entry:{seq:016}` | 删除日志条目（语义同 pdsync §5.6） | 作用域 (orgId, name@version)，复制组内 |
| `dlog:org:{orgId}:{name}@v{version}:seq` | 本机该集合日志最大序号 | 本地 |
| `dlog:org:{orgId}:{name}@v{version}:wm:{rootId}:{peerId}` | 对端设备已收讫水位（只增不减） | 本地 |
| `dlog:org:{orgId}:{name}@v{version}:seen:{rootId}:{peerId}` | 我已收讫对端设备的最大序号 | 本地 |

- **水位/已收据按 `(rootId, peerId)` 键控**（2026-08-10 架构裁决）：日志 seq 空间
  按设备维护，同账号多设备的 ack 不可混用（pdsync 同款理由）；GC 等待集合 =
  复制组成员的**已知设备水位取 min**，无任何水位记录 → 阻塞不清；
- 远端墓碑合入接力补登 **org 域** dlog（`dlog:org:` 作用域）——A→B→C 拓扑中
  中继不断链；个人域 dlog 不含 `orgd:`/`org:coll:` 条目，**但存量组织键与
  `org:invpub:`/`org:member:`/`org:evi:anchor:` 例外**（见 §20.2.3 双面规则）；
- `org:coll:` 声明记录**并入 org:structure@v1 键域全员同步**（F2-P1，2026-09
  修订；此前随所属集合流量携带，data-accounts 集合的声明普通成员收不到——
  实现漂移）——声明是全员可见的组织元数据，传播范围与数据面 accounts 轴
  解耦，不经 hello 的复制组裁剪，声明先行对成员侧同样成立；

#### 20.2.3 内建 all-members 集合与存量键域（O2b 定稿）

存量组织数据**键不搬家**，以内建集合身份纳入 orgsync（内核在组织创建时
显式声明 `accounts: all-members`，存量组织经 hello 惰性补齐声明）：

| 内建集合 | merge | 键域（存量前缀，原样纳管） |
| --- | --- | --- |
| `org:structure@v1` | `whole` | `org:meta:{orgId}`（单记录组织结构）、`org:coll:{orgId}:`（§20.2.1 集合声明，F2-P1 并入）、`org:member:{orgId}:`（per-member 成员记录，阶段四A P1 并入，协议守护已会签——见 [org-member-split-cosign](org-member-split-cosign)）、`org:evi:anchor:{orgId}:`（存证节点锚记录，阶段四F 并入——已实施，线形见 `sync-evidence`（已迁 code 仓库 docs/protocol/） §6–§8）、`org:genesis:{orgId}` / `org:policy:{orgId}:` / `org:verifiers:{orgId}`（共同体 C0 协议先行并入——线形见 [community/org-genesis](../community/org-genesis) §2.1/§5 与 `community/credential`（已迁 code 仓库 docs/protocol/community/） §4）、`org:policydoc:{orgId}` / `org:disclosure:{orgId}:`（发布策略文档 / A15 名册开放声明，sigSet 合入校验后全员流动——线形见 `community/policy`（已迁 code 仓库 docs/protocol/community/） §2/§8）、`org:cleave:{orgId}:`（共同体退出留史，append-only） |
| `org:contacts@v1` | `lww-record` | `ct:org:{orgId}:*`（组织通讯录） |
| `org:invitations@v1` | `lww-record` | `org:invpub:{orgId}:{inviterRoot}:{inviteeRoot}`（管理面邀请投影，batch3 §2——双维度定键、值不含 inviteCode，真源是 personal 域 `org:inv:out:` 记录，同 batch 双写） |

- **C7 退役注记（2026-09）**：`org:acl:{orgId}:`（§20.7 授权名单键域）随
  encrypted 轴整体退役**移出本键域**（`builtin.rs` `data_prefixes` 注释同
  口径）；`confidentiality` 同步收缩为单值 `filtered`，encrypted 集合、
  acl 合并规则与 orgkey 投递机制全文留档见 §20.2.2/§20.6/§20.7；
- **邀请记录例外化**（F7，2026-09）：`org:inv:in:/out:` 是 per-account 一对一
  关系状态（入站 = invitee 私有应答状态、出站 = inviter 记账），**不进
  orgsync 流量**（键碰撞 + 传播面错位实证，org-invite-scope-fix §1）——仅经
  pdsync `org:inv` category 在自设备间同步（换设备应答/对账），键形状不变；
- **管理面邀请投影**（batch3 §2，2026-09）：`org:invitations@v1` 的值线形 =
  `{inviter, invitee, status, createdAt, updatedAt}`（公开元数据，**不含
  inviteCode**——出站记录本就不存邀请码，投影维持此边界）；真源为 personal
  域 `org:inv:out:` 记录，邀请发送/状态流转（回执受理、对账置 accepted）时
  与原记录**同一 batch** 双写；仅 Outgoing 方向有投影（入站记录维持 F7 裁决
  不进 orgsync）；`org:invpub:` **不是 pdsync category**（pdsync `org:inv`
  category 前缀为 `org:inv:in:`/`org:inv:out:`，不覆盖 `org:invpub:`——自设备
  面由真源记录承担）；与 F7 键域互不重叠；

- `whole` 语义补充（F1，2026-09）：`org:meta` 并发合入（vv 判 Concurrent）做
  **成员级结构化合并**（members 按 rootId 并集、分字段组按记录秩选取、
  accessKey 写一次保留、落库连带合并 vv），非整值 LWW——规则与收敛证明见
  [org-meta-lww-fix](../../architecture/sync/org-meta-lww-fix)；

- **per-member 成员记录**（阶段四A P1，2026-09，协议守护已会签）：
  `org:member:{orgId}:{rootId}` 逐成员一条，merge = `lww-record`（vv + ts
  既有规则）；并发合入（vv 判 Concurrent）做**条目级结构化合并**——字段组
  按条目秩 `(pmeta.ts, canonical 字节)` 选取、accessKey 写一次守卫（本地
  Some 且与 incoming 不同 → 保留本地 + WARN）、nodeInfo 端点集与 extra
  并集（`merge_member_record`，F1 成员条目逻辑降级复用）；**成员移除 =
  成员记录墓碑**（org 域 dlog 接力传播，复制组确认后 GC——GC 等待集合按
  当前成员表动态计算，被踢者出表后不阻塞其墓碑 GC）。双写/混跑期
  `org:meta` 的 members 段保留（旧端读它无感）：新端全部 org:meta 变更
  双写 whole + 变更成员条目，读路径为装配视图（summary + `org:member:`
  前缀扫描，条目逐 rootId 覆盖 whole 同名成员、墓碑排除）；收旧端 whole
  流量在合入点**就地投影**出成员条目（远端语义不 bump 本机）。设计全文
  见 [org-member-split-and-legacy-retirement](../../architecture/sync/org-member-split-and-legacy-retirement)；

- 存量键（`org:meta`/`ct:org`/`org:inv`）同时仍是 **pdsync category**
  （自设备同步不动）；内建集合的 vv 折叠/增量采集/墓碑采集/入站白名单
  均按上表键域作用；
- **存证节点锚记录**（阶段四F，协议先行）：`org:evi:anchor:{orgId}:{nodeId}`
  逐节点一条 LWW 自覆盖记录（ts/vv 裁决，每节点只写自己的键），并入
  org:structure@v1 全员流动；记录线形、签名载荷与分叉检测语义见
  `sync-evidence`（已迁 code 仓库 docs/protocol/） §6–§8。同步面不验签（密码学校验在
  治理/导出/核验消费点执行）；本地删除路由与 `org:member:` 同型
  （双登 org 域 dlog[org:structure@v1] + 个人域 dlog，见上双面规则）；
  **实施注意**：`versioned.rs` 的 managed/is_org_key/org_scope_of 前缀
  清单需随实施补 `org:evi:anchor:`（设计 §5 未列该文件，登记于此）；
- **删除日志双面规则**：内建集合存量键（`org:meta`/`ct:org`）**本地删除**
  同时落 org 域 dlog 与个人域 dlog；**远端 orgsync 合入的存量键墓碑**同样
  双登（2026-08-10 架构裁决）——成员间反熵走 org dlog，自设备 pdsync 删除
  传播不断（含旧版本自设备）；双登幂等（同一条目不重登）；`orgd:`/
  `org:coll:` 键两路均只登 org 域；`org:member:`（org:structure 键域，
  阶段四A P1）与 `org:invpub:`（org:invitations 键域）**本地删除**与存量键
  同路由**双登**（org 域 dlog 各按所属集合作用域 + 个人域 dlog——版本化
  中间件通用路由；二者均非 pdsync category，个人域条目不参与折叠/增量，
  墓碑经个人 dlog 到达自设备后与 orgsync 墓碑同义幂等；远端 orgsync 合入的
  墓碑走 B4 no-dlog 变体 + 本机补登 org 域 dlog，不进个人域）；`org:evi:anchor:`
  （阶段四F）删除同 `org:member:` 路由双登；`org:inv:*`
  自 F7 退出 orgsync 后只登个人域 dlog；
- 成员表端点线形见 §20.8。

| ~~`org:acl:{orgId}:{name}@v{version}`~~ | 授权名单（§20.7），仅 encrypted 集合 | **已退役（C7）**：键域随 encrypted 轴删除；退役前为 `all-members` 系统数据（全员可见的审计面） |
| ~~`orgkey:{orgId}:{name}@v{version}:{epoch}`~~ | 解包后的集合密钥（32B） | **已退役（C7）**：`orgkey:` 表已删除；退役前属 **personal 域**，仅经 pdsync 自设备同步，永不进组织流量 |

#### 20.2.1 集合声明记录

```json
{
  "name": "finance:ledger",
  "version": "1.0.0",
  "space": "org",
  "accounts": "data-accounts",
  "devices": "all",
  "confidentiality": "filtered",
  "merge": "lww-record",
  "declaredBy": "<64hex rootId>",
  "declaredAt": 1720000000000,
  "ts": 1720000000000
}
```

- 完整字段清单：`name`/`version`/`space`/`scope`/`accounts`/`devices`/
  `confidentiality`/`merge`/`declaredBy`/`declaredAt`/`ts`（`declaredAt` 为
  代际新旧排序依据，`ts` 对齐声明时间）；可选追加字段 `readPolicy`
  （共同体 C0 读授权门禁，协议先行尚无实现——线形见 `community/read-gate`（已迁 code 仓库 docs/protocol/community/） §2，
  代际内不可变纪律同本表）；

- **代际内不可变更**：同 name 同 version 的声明创建后冻结；升级 = 同名新 version
  的独立声明（插件数据 API §6）；合入冲突规则（F2-P2，2026-09 修订，替代旧
  「保留先见者」）：**策略一致**（scope/accounts/devices/merge/confidentiality/
  space 相同）而 declaredBy/declaredAt 不同 → 按 `(declaredAt, declaredBy)`
  字典序**小者胜**，败方原位替换（值 + 远端 pmeta 落库，不 bump 本机分量，
  全端收敛到同一声明）；**策略真实分歧** → 维持保留先见者 + 冲突日志
  （部署错误，不自动调和）。收敛后的 declaredBy 原作为 §20.7 创世 acl 锚的
  判定基准（acl 已随 C7 退役，该消费方已不存在）；
- **线上集合标识 = `{name}@v{version}`**：声明记录键、数据键、各信封的
  `collection` 字段一律携带代际后缀（不同代际的复制组/删除日志/授权名单完全隔离）；
  `version` 为字符串标签（字符集 `[0-9A-Za-z.-]`，禁 `:`/`@`；建议 semver，
  框架不解析语义，代际新旧按声明 `ts` 排序）；
- 插件 API 的 scope 只有 `sync`/`local` 两值（[插件数据 API](plugin-data-api) §2）；
  线上记录的 `space` 字段是**内核按插件运行空间解析后的结果**（`personal`/`org`），
  插件不感知——personal 集合的记录不出现在组织协议面，本节仅 org 侧；
- 校验规则：`confidentiality` **已收缩为单值 `filtered`（C7，encrypted 轴
  退役）**——原「`encrypted` 必须搭配 `accounts: "data-accounts"`（与
  all-members 语义冲突，声明即拒绝）」校验随轴删除；其余轴取值见 §20.2 表
  与 [组织数据同步](org-data-sync) §3。

#### 20.2.2 encrypted 记录值线形（**已退役（C7）**，留档）

> **已退役（C7，2026-09）**：encrypted 轴整体移除（[community-affairs](../../architecture/community-affairs)
> §5 决策 3），存储中间件透明加解密已删除，`confidentiality` 收缩为单值
> `filtered`。本节保留为历史协议档案。

```json
{ "epoch": 3, "nonce": "<base64，12B 随机>", "ct": "<base64>" }
```

- 算法 **AES-256-GCM**（与身份文件加密同族），密钥 = 该集合该 epoch 的 32B 对称密钥；
- 明文字节 = 插件 value 的 JSON 序列化 UTF-8；AAD = `"{orgId}:{collection}:{key}"`
  （防密文跨记录/跨集合搬迁）；
- 加解密由存储中间件透明完成，插件 `save`/`read` 不接触密钥与密文；
- `epoch`/`nonce`/`ct` 之外不携带任何明文内容；key、ts、vv 等元数据保持明文
  （同步协议需要，红线口径见设计文档 §7.6）。

### 20.3 `orgsync-hello`（摘要交换）

复制组成员连接建立 / 保活跳变 / 本地写变更防抖（1s，同个人域 watcher）后互发：

```json
{
  "orgId": "org_<16hex>",
  "collections": {
    "finance:ledger@v1.0.0": { "vv": { "<nodeIdA>": 12 }, "dlogAck": 7 },
    "org:structure@v1":      { "vv": { "<nodeIdA>": 40 }, "dlogAck": 3 }
  },
  "roles": ["data", "gateway"],
  "deviceClass": "pc"
}
```

- `collections` 键一律携带 `@v{version}` 代际后缀（§20.2.1 线上集合标识）；
- `collections`：本机持有的该组织各集合**折叠 vv**（逐 nodeId 取 max，同 pdsync §5.1；
  vv 分量为该节点 **per-node 单调序号**——节点全局分配器 `p2p:vvseq:{nodeId}` 逐次
  +1，跨个人域/组织域共享一条单调序列，非 per-key 计数，与个人域同口径）
  + 每集合 `dlogAck`（已收讫**收件人**该集合删除日志最大序号，作用域
  (orgId, collection)）——hello **按收件人逐成员生成**，dlogAck 取
  `seen:{收件人rootId}:{收件人peerId}`，不可一份 body 克隆群发（水位只增不减，
  虚高会腐蚀 GC）；
- **发送面裁剪**：hello 只发向复制组成员，且 `collections` 按"收件人 ∈ 该集合
  复制组"逐集合过滤（非复制组成员收不到 data-accounts 集合的任何
  摘要元数据）；声明（`org:coll:`）不受此裁剪影响——已并入 org:structure
  键域，随 all-members 集合全员可达（§20.2）；
- `roles`：本机账号当前履职状态（`data` = 数据账号在线可服务、`gateway` = 网关活跃
  自荐）；用于数据账号在线发现、orgq 路由与 K 记账；
- collections 条目可携带 **`degraded: true`**（O3）：数据账号对无插件运行时支撑
  的 filtered 集合降标（只存不服务），成员侧 orgq 路由避让；缺省即正常服务；
- `deviceClass`：`pc` / `mobile`（按 `DeviceRecord.os` 判定），K 记账只计 `pc`；
- 对端逐集合比对 vv：落后回 `orgsync-need`，领先推 `orgsync-data`，相等不动——
  与 pdsync §5.2 完全同构。

### 20.4 `orgsync-need` / `orgsync-data`

```json
// need
{ "orgId": "org_...", "collection": "finance:ledger@v1.0.0",
  "knownVv": { "<nodeIdA>": 9 }, "dlogAck": 7 }

// data
{ "orgId": "org_...", "collection": "finance:ledger@v1.0.0",
  "records": [
    { "key": "orgd:org_...:finance:ledger@v1.0.0:2026-08", "value": {...},
      "meta": { "vv": {...}, "ts": 1, "nodeId": "..." } },
    { "key": "orgd:org_...:finance:ledger@v1.0.0:2026-07", "value": null,
      "meta": { "vv": {...}, "ts": 2, "nodeId": "...", "tombstone": true }, "dseq": 8 }
  ],
  "batchSeq": 0, "batchTotal": 3 }
```

- 信封 `collection` 字段与记录键一律携带 `@v{version}` 代际后缀；
- 记录 `meta` 即 DocMeta 线形（`{vv, ts, nodeId?}`）：`tombstone` 仅墓碑携带
  且恒为 `true`，普通记录**省略该键**（serde `skip_serializing_if`）；`dseq`
  仅墓碑携带（golden vectors `spec/vectors/orgsync.json` 已钉住两形态）；
- `batchSeq` **0 基**（与 pdsync 一致，示例值即首批）；

- 增量采集、分批、墓碑 + dseq、ACK 重发（5s/15s 水位）、严格 GC（等待集合 = 该集合
  复制组）全部复用 pdsync §5.3/§5.6 语义，仅作用域换成 (orgId, collection)；
- ~~encrypted 集合：`value` 即 §20.2.2 密文对象，**复制组内互推全量密文、无名单过滤**
  （复制组成员都是数据账号；名单过滤只发生在 orgq 响应侧，§20.5）~~——
  **已退役（C7）**：encrypted 轴删除后不存在密文集合，本条留档；
- 接收方逐条按 vv 裁决合入（幂等，同个人域 apply 规则）。

### 20.5 `orgq-req` / `orgq-resp`（O3，按需查询与写入受理）

```json
// req：查询
{ "op": "query", "orgId": "org_...", "collection": "finance:ledger@v1.0.0",
  "prefix": "2026-", "limit": 500, "cursor": "<可省，上一页末 key>", "requestId": "..." }

// req：写入
{ "op": "write", "orgId": "org_...", "collection": "finance:ledger@v1.0.0",
  "records": [ { "key": "...", "value": {...} },
               { "key": "...", "value": null } ], "requestId": "..." }

// resp（查询应答）
{ "orgId": "org_...", "collection": "finance:ledger@v1.0.0", "requestId": "...",
  "records": [...], "complete": true, "servedAt": 1720000000000, "denied": false }

// resp（写入回执）
{ "orgId": "org_...", "collection": "finance:ledger@v1.0.0", "requestId": "...",
  "accepted": 2, "rejected": 0, "denied": false }
```

- 信封 `collection` 字段携带 `@v{version}` 代际后缀（同 §20.2.1 线上集合标识）；
- **`requestId` 与在途关联（O3 实现定稿）**：成员发起 orgq 时生成唯一 id
  （含随机段，防外推），写在途记录 `orgq:pending:{orgId}:{requestId}`
  （值含 targetRootId/orgId/collection/op/ts）；**应答侧校验** `from == targetRootId`
  且 orgId/collection/op 与在途一致，不符丢弃——杜绝同组织数据账号伪造应答
  投毒缓存；在途上限每组织 256（`ORGQ_PENDING_MAX`）、TTL 30s
  （`ORGQ_PENDING_TTL_MS`）防泄漏；迟到/无在途应答静默丢弃；资格检查先于在途
  检查（不泄露 requestId 是否在途）；
- **在线等待（成员侧实现口径）**：orgq-req 投递后等待应答有界超时 8s
  （`ORGQ_DELIVER_TIMEOUT_MS`），超时回退缓存语义（读回缓存/无缓存
  `UnavailableOffline`；写回退离线入队）；在途删除严格后于缓存/回执落库
  （等待契约 = pending 消失即应答可见）；写回执落 `orgq:resp:{requestId}`
  （TTL 清理）；
- `limit` 缺省 500、上限 2000；`cursor` 分页（字典序续扫）；响应按 dm 信封
  体积约束分批，`complete` 仅末批为 true；`records` 线形同 §20.4
  （查询应答带 meta，写入请求不带 meta——pmeta 由受理方落库时生成）；
- 查询应答 `denied`：filtered 插件未运行降级时为 `true`（空集，非读者连
  元数据都不给）；正常放行为 `false`（原 encrypted 非读者 denied 分支已随
  C7 退役）；
- **过滤分流**（数据账号侧）：
  - `filtered`：查询经插件 `canRead(member, collection, key?)` 钩子**逐条**过滤；
    写入经 `canWrite` 钩子；要求数据账号设备运行该插件（后台运行时）；插件
    未运行/钩子超时（2s）/异常 → **fail-closed**（只存不服务，回 denied）；
    数据账号发出的 hello 对无运行时支撑的 filtered 集合在 collections 条目标注
    `degraded: true`（roles 仍为 data；成员侧路由避让 degraded 数据账号）；
    钩子契约：**不得重入写类宿主能力**（在 io_lock 外执行但重入写会自锁超时按
    拒绝收场）；插件停止/重启时其钩子注册项清理（防"曾注册→升级未注册"
    fail-open 缝隙）；
  - ~~`encrypted`（**O4 已落地**）：查询由**内核按当前 acl `readers` 过滤**——
    非读者回 `denied: true` 空集（key/时间戳等元数据都不给）；写入**不做名单
    校验**（AEAD 完整性在读取方把关），但删除（`value: null`）要求
    `from ∈ readers`（§20.7）；数据账号无需安装业务插件~~——**已退役（C7）**：
    encrypted 轴整体删除，内核 readers 过滤分支随之移除，仅余 filtered
    钩子分流（留档口径见 §20.7）；
- 受理写入落库后按复制组规则扩散（§20.3/§20.4）；删除（`value: null`）记删除
  日志（墓碑 + org 域 dlog，与本地 del 口径一致）；
- **离线语义（成员侧）**：全部数据账号离线 → 读回缓存（标注陈旧）或
  `UnavailableOffline`；写入本地排队 `orgq:queue:{orgId}:{collection}:`，
  数据账号上线（hello roles 含 data）后自动重放（send-then-delete，投递失败
  保留重试；重放携带 pending 关联，回执可溯源）；
- **成员侧缓存**：`orgq:cache:{orgId}:{collection}:` 独立命名空间；**不是副本**、
  不计指标；淘汰 = 条数上限 5000/集合（`ORGQ_CACHE_MAX_KEYS_PER_COLLECTION`）
  最旧淘汰；成员被移除时按合入检测尽力擦除（缓存/队列/在线目录）；
- 在线数据账号目录 `orgq:da:online:{orgId}:{rootId}`（hello roles 含 data 时
  更新），成员侧路由按「数据账号集 ∩ 目录 ∩ 连接在线」选择目标；
- 限流沿用 dm 按 from 计数模式：**orgq-req 不在**同步类豁免名单（成员级
  流量须受限流约束）；**orgq-resp 自阶段四A P3 起豁免**——应答由请求方
  主动拉起，洪泛面由 req 侧限流守住（p2p-dm §19 豁免清单同口径）。

### 20.6 `orgkey-deliver`（O4，密钥定向投递）（**已退役（C7）**，留档）

> **已退役（C7，2026-09）**：信封与收发链路已从实现删除（encrypted 轴退役，
> [community-affairs](../../architecture/community-affairs) §5）；`orgkey:` 密钥表、
> pending 重投与收端暂存键一并移除。本节保留为历史协议档案。

```json
{
  "orgId": "org_...", "collection": "finance:ledger@v1.0.0", "epoch": 3,
  "wrappedKey": "<base64>", "nonce": "<base64，24B 随机>",
  "senderRootId": "<64hex>", "recipientRootId": "<64hex>",
  "ts": 1720000000000, "sig": "<base64>"
}
```

- **包裹**（2026-08-10 架构裁决，替代原"NaCl crypto_box"表述）：X25519
  静态 DH（Ed25519→X25519 标准转换，`mul_clamped` + 低阶点/恒零共享拒绝）
  得共享密钥，经**域分隔 HKDF**（绑定 `org|collection|sender|recipient`
  上下文；无 PFS 属明示取舍）派生 AES-256-GCM 密钥加密 32B 集合 epoch 密钥；
  nonce 24B 随机（前 12B 作 GCM nonce）。两侧密钥均为**组织域身份**
  （`org-access:{orgId}` 域；非 root 身份——域隔离红线）；
- **双层签名**：dm 信封按 dm 规则由**根私钥**签（from==rootId 绑定，入站
  verify_envelope 前置）；body 内 `sig` = sender **组织域身份** Ed25519 私钥对
  固定键序紧凑 JSON 载荷：
  `{"collection":...,"epoch":...,"nonce":...,"orgId":...,"recipientRootId":...,"ts":...,"wrappedKey":...}`
  （含 `recipientRootId` 防转投）；`senderRootId` 须与信封 `from` 一致；
- **接收侧（内核自动，无插件参与）**：`senderRootId` ∈ 当前 acl `owners` →
  以成员表 accessKey 验签 → 解 box → 落 `orgkey:{orgId}:{name}@v{version}:{epoch}`
  （personal 域，经 pdsync 扩散到自设备）；sender 非 owner / 验签失败 /
  本地已有 ≥ epoch 密钥 → 静默丢弃；
- **grant**：owner 侧对新读者逐 epoch（1..current）各发一条——新读者可解密历史；
  **revoke**：acl epoch+1、生成新密钥、向剩余 readers 逐一投递；历史数据不追溯
  重加密（设计文档 §5）；
- **离线补投**：投递失败（收件人离线/无 accessKey）落持久化 pending 键
  `orgkey-pending:{orgId}:{collection}:{recipientRootId}:{epoch}`（连字符前缀：
  本地键迁出 `orgkey:` 同步命名空间，2026-09 裁决），对端上线（hello 到达）
  时扫描重投；本 kind 入 dm 限流豁免（同步类同档）；
- **收端暂存**（F3 残余裁决，2026-09）：投递到达但「同步未到」（本地 acl
  缺失/陈旧致 owners 校验失败，或 sender accessKey 未同步）→ 收端暂存原始
  body 到本地键 `orgkey-deliver-stash:{orgId}:{collection}:{senderRootId}:{epoch}`
  （同键 ts 新者覆盖）；acl 或 org:meta（成员表 accessKey 段）合入后重放
  校验链（跳过信封新鲜度窗口），够格解包落库并清暂存。签名错误/已有
  ≥ epoch/recipient 不符等真拒绝与幂等丢弃**不暂存**——暂存不绕过密码学
  把关。零协议变化、零新增信封（纯本地机制）；
- **跨成员公钥分发**：成员的 org-access 公钥经成员表 `accessKey` 字段发布
  （§20.8.1 成员身份字段、仅本人可改：`{publicKey: base64, bindSig: base64}`，
  bindSig = 域身份私钥对 `org-access:{orgId}:{publicKeyB64}` 的自签；快照合入
  拒绝他人改写本人 accessKey）。

### 20.7 `org:acl` 授权名单记录与合并规则（**已退役（C7）**，留档）

> **已退役（C7，2026-09）**：`org:acl:` 键域随 encrypted 轴退役移出
> org:structure@v1（`builtin.rs`/`versioned.rs` 注释同口径），授权名单记录、
> owner 签名合并、创世自签与重置接管机制均已从实现删除
> （[community-affairs](../../architecture/community-affairs) §5）。本节保留为历史协议档案。

```json
{
  "owners": ["<64hex rootId>", "..."],
  "readers": ["<64hex rootId>", "..."],
  "epoch": 3,
  "updatedAt": 1720000000000,
  "resetBy": null,
  "sig": "<base64>"
}
```

- 单记录、`whole` 合并（`updatedAt` 大者胜，且 `|updatedAt − now| ≤ 10 min`
  时间窗——防远未来时间戳锁死），但每次合入必须验：`sig` = 变更方
  组织身份密钥（成员表 accessKey）对
  `{"epoch":...,"orgId":...,"collection":...,"owners":[...],"readers":[...],"resetBy":...,"updatedAt":...}`
  （固定键序）的签名，且签名者 ∈ **变更前**本地名单的 `owners`（创世除外）；
  验签失败 → 拒绝合入、保留本地现状；
- **创世**：集合声明时由声明者写入首个 acl（`owners = [declaredBy]`，自签）；
  合入侧创世分支验「签名者 == 该集合声明的 declaredBy」（声明记录内核强制
  declaredBy——防复制组成员抢注未初始化集合的 acl）；
- **epoch 单调**：变更的 epoch 不得小于本地当前 epoch，唯一例外是重置接管
  （显式 resetBy）；
- **重置接管**（owner 全部离开/失联 → 锁死恢复）：spark 管理员可写入新 acl，
  载荷带 `"resetBy": "<管理员 rootId>"` 并以管理员组织身份签名——epoch 取
  **本地已知最大 epoch+1**（不复用旧 epoch 号：旧读者持旧 epoch 密钥，复用
  会与投递幂等规则冲突造成双向分裂）、名单全新、无历史密钥（**只能重启、
  读不到历史**，设计文档 §5）；接管记录全员可见，构成审计事件；
- acl 本身是 `all-members` 系统数据（经 org:structure 集合键域
  `org:acl:{orgId}:` 全员同步——owner 为普通成员时 acl 同样可达数据账号与
  读者）：全员可见 = 有意取舍 + 审计兜底（红线 6）；
- **encrypted 删除收 readers**：orgq 写路径中 `value: null`（删除）要求
  `from ∈ 当前 acl readers`（普通写入维持 AEAD 读取方把关）；受理删除落
  `orgq:audit:{orgId}:{collection}:{seq}` 审计记录（from/key/ts，可溯源）；
- **orgkey 版本化写**：orgkey 表写入经版本化句柄（pmeta 记账），随 pdsync
  category 扩散自设备；orgsync-data 白名单**拒收** `orgkey:` 键（整批拒收）——
  密钥永不进组织流量。

### 20.8 与旧链路的灰度关系

- org:meta / ct:org 等存量组织数据迁移为内建 `all-members` 集合
  （键域映射见 §20.2.3，**键不搬家**；`org:inv` 邀请记录例外，F7 退出
  orgsync 回归 personal 域，§20.2.3）；org-pull / org-share 旧链路
  ~~**入站保留、出站已停发**~~——**已整体退役（C8/P4，入站面统一清除后
  从实现删除，留档）**；历史口径：阶段四A P3（2026-09）先停发出站
  （主动发起全部删除——keepalive 对账、org-share 推送、手动 sync-now、
  join 主通道，由 orgsync 反熵承接；legacy join 回退开关路径除外，见
  [org-join](org-join) §6——该回退路径随 P4 一并删除）；
- **能力探测（P3 起已删除，留档）**：原口径为按连接层 peerId（设备粒度）
  标记——收到验签通过的 orgsync-hello/need/data 即置位，只增不减、进程
  重启清零；出站 org-share 快照推送与 org-pull 反推对已置位端停用。
  P3 出站停发后探测失去消费方，随出站一并删除；
- 插件 `doc:plugin:` 旧通道（§11 pluginDocs 随快照）由 declareCollection 取代，
  迁移映射见 [插件数据 API](plugin-data-api)；迁移幂等（已声明/已迁入跳过，
  sync-disabled 不迁）；~~旧通道停用按收件人能力~~——P3 起能力探测已删；
  ~~pull-org 响应的 pluginDocs **恒按旧端口径携带**（不裁剪），P4 入站清除时
  随 legacy 平面一并退役~~——**已退役（C8/P4）**：pull-org 应答面已随入站
  统一清除删除，pluginDocs 旧通道不复存在；
- ~~双线并存期间以 orgsync 的 vv 裁决为准~~（并存期已随 C8/P4 结束，留档）——
  同一记录两路到达时 pmeta 时间戳/向量裁决天然幂等。

#### 20.8.1 成员表端点线形（O2b 端点化）

`OrganizationMember.nodeInfo` 由单端点对象升级为**按 deviceUid 聚合的端点集**，
wire 兼容规则：

- **单端点恒为旧单对象线形** `{peerId, addresses, deviceUid?}`——含不含
  `deviceUid` 都序列化为单对象（旧端无 `deny_unknown_fields`，忽略未知键
  无损解析；新端识别 uid）；**数组形态仅用于真多端点**（len > 1）：
  `[{deviceUid?, peerId?, addresses}, ...]`；
- **聚合键 = deviceUid**：同 uid 新 peerId 到达时旧 peerId 端点墓碑化替换；
  uid 缺失（旧声明）按 peerId 兜底合并；含 uid 的声明顺带吸收同 peerId 的
  无 uid 旧端点（升级路径不留重复）；
- nodeInfoClaim 签名载荷维持 peerId 维度不变（deviceUid 不入签名——声明者
  仅能伪造自身 uid，属自伤，信任取舍在此明示）。

### 20.9 常量速查

| 参数 | 值 |
| --- | --- |
| hello 触发防抖 | 1 s（同个人域 watcher） |
| dlogAck 重发水位 | 5 s / 15 s（同 pdsync §5.6） |
| orgq limit 缺省 / 上限 | 500 / 2000 |
| orgq 响应分批 | 同 dm 信封体积约束 |
| orgq 在途上限 / TTL（每组织） | 256 / 30 s |
| orgq 在线等待超时 | 8 s（回退缓存语义） |
| orgq 钩子执行超时 | 2 s（fail-closed） |
| orgq 缓存条数上限（每集合） | 5000（最旧淘汰） |
| ~~orgkey box~~ | **已退役（C7）**——X25519（Ed25519 转换，拒低阶/恒零）+ 域分隔 HKDF + AES-256-GCM，nonce 24B 随机（§20.6 留档） |
| ~~集合值加密~~ | **已退役（C7）**——AES-256-GCM，nonce 12B 随机，AAD = orgId:collection:key（§20.2.2 留档） |
| ~~acl/密钥投递签名链~~ | **已退役（C7）**——原口径：组织域身份 Ed25519（固定键序载荷），随 acl/orgkey-deliver 一并删除 |

orgq 通道本地键（不进同步流量，§20.2 表外补充）：
`orgq:cache:{orgId}:{collection}:`（成员缓存）、`orgq:queue:{orgId}:{collection}:`
（离线写队列）、`orgq:da:online:{orgId}:{rootId}`（在线数据账号目录）、
`orgq:pending:{orgId}:{requestId}`（在途关联）、`orgq:resp:{requestId}`（写回执）。
