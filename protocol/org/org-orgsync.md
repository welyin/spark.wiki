# org-orgsync
> 状态：设计定稿，实现中。基于账号角色模型的新同步协议。

## 20. orgsync：组织数据同步协议（账号角色模型）

> 状态：**设计定稿，实现中**（分期与验收见 [组织数据同步](org-data-sync) §8）。
> 上线后与 §4–§12 的 org-share/org-pull 旧链路并存一个版本，按能力探测灰度（§20.8）。

### 20.1 总览

三族信封，全部走 dm 直连——信封线形、root 身份签名、新鲜度窗口、按 from 限流
均沿用 [p2p-dm](p2p-dm) dm 信封规则；`from`/`to` = 成员 rootId：

| kind | 方向 | 用途 |
| --- | --- | --- |
| `orgsync-hello` / `orgsync-need` / `orgsync-data` | 复制组成员互发 | 反熵同步（语义对齐 pdsync §5，维度从 category 换成 (orgId, collection)） |
| `orgq-req` / `orgq-resp` | 成员 ↔ 数据账号 | 按需查询 / 写入受理（O3） |
| `orgkey-deliver` | 名单 owner → reader | encrypted 集合密钥定向投递（O4） |

**授权校验**（取代 pdsync 的 `from == 自己 rootId` 规则）：

1. 公共前置：`from` ∈ 本地 `org:meta:{orgId}` 成员表，且信封验签/新鲜度通过；
2. orgsync 同步类：另要求 `from` ∈ 该集合**复制组**——`accounts: all-members`
   集合 = 全体成员；`accounts: data-accounts` 集合 = 当前数据账号集（含缺省推导的
   全体管理员）；不符静默丢弃；
3. orgq：`orgq-req` 只接受组织成员；`orgq-resp` 只接受数据账号且须为对应 req 的应答；
4. orgkey-deliver：只接受当前 acl `owners` 成员（§20.7）。

### 20.2 存储键与记录线形

| 键 | 值 | 同步范围 |
| --- | --- | --- |
| `org:coll:{orgId}:{name}@v{version}` | 集合声明记录（§20.2.1），代际内不可变 | `all-members` 系统数据，全员同步（声明先行） |
| `orgd:{orgId}:{name}@v{version}:{key}` | 数据记录 + `pmeta:` 同款 DocMeta | 按声明的 accounts 复制组 |
| `dlog:org:{orgId}:{name}@v{version}:entry:{seq:016}` 等 | 删除日志（语义同 pdsync §5.6） | 作用域 (orgId, name@version)，复制组内 |
| `org:acl:{orgId}:{name}@v{version}` | 授权名单（§20.7），仅 encrypted 集合 | `all-members` 系统数据（全员可见的审计面） |
| `orgkey:{orgId}:{name}@v{version}:{epoch}` | 解包后的集合密钥（32B） | **personal 域**，仅经 pdsync 自设备同步，永不进组织流量 |

#### 20.2.1 集合声明记录

```json
{
  "name": "finance:ledger",
  "version": "1.0.0",
  "space": "org",
  "accounts": "data-accounts",
  "devices": "all",
  "confidentiality": "encrypted",
  "merge": "lww-record",
  "declaredBy": "<64hex rootId>",
  "ts": 1720000000000
}
```

- **代际内不可变更**：同 name 同 version 的声明创建后冻结；升级 = 同名新 version
  的独立声明（插件数据 API §6）；合入时若本地已有同 name@version 声明且内容不同 →
  保留先见者，记冲突日志；
- **线上集合标识 = `{name}@v{version}`**：声明记录键、数据键、各信封的
  `collection` 字段一律携带代际后缀（不同代际的复制组/删除日志/授权名单完全隔离）；
  `version` 为字符串标签（字符集 `[0-9A-Za-z.-]`，禁 `:`/`@`；建议 semver，
  框架不解析语义，代际新旧按声明 `ts` 排序）；
- 插件 API 的 scope 只有 `sync`/`local` 两值（[插件数据 API](plugin-data-api) §2）；
  线上记录的 `space` 字段是**内核按插件运行空间解析后的结果**（`personal`/`org`），
  插件不感知——personal 集合的记录不出现在组织协议面，本节仅 org 侧；
- 校验规则：`encrypted` 必须搭配 `accounts: "data-accounts"`（与 all-members 语义冲突，
  声明即拒绝）；其余轴取值见 §20.2 表与 [组织数据同步](org-data-sync) §3。

#### 20.2.2 encrypted 记录值线形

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
    "finance:ledger": { "vv": { "<nodeIdA>": 12 }, "dlogAck": 7 },
    "org:structure":  { "vv": { "<nodeIdA>": 40 }, "dlogAck": 3 }
  },
  "roles": ["data", "gateway"],
  "deviceClass": "pc"
}
```

- `collections`：本机持有的该组织各集合**折叠 vv**（逐 nodeId 取 max，同 pdsync §5.1）
  + 每集合 `dlogAck`（已收讫对端该集合删除日志最大序号，作用域 (orgId, collection)）；
- `roles`：本机账号当前履职状态（`data` = 数据账号在线可服务、`gateway` = 网关活跃
  自荐）；用于数据账号在线发现、orgq 路由与 K 记账；
- `deviceClass`：`pc` / `mobile`（按 `DeviceRecord.os` 判定），K 记账只计 `pc`；
- 对端逐集合比对 vv：落后回 `orgsync-need`，领先推 `orgsync-data`，相等不动——
  与 pdsync §5.2 完全同构。

### 20.4 `orgsync-need` / `orgsync-data`

```json
// need
{ "orgId": "org_...", "collection": "finance:ledger",
  "knownVv": { "<nodeIdA>": 9 }, "dlogAck": 7 }

// data
{ "orgId": "org_...", "collection": "finance:ledger",
  "records": [
    { "key": "orgd:org_...:finance:ledger:2026-08", "value": {...},
      "meta": { "vv": {...}, "ts": 1, "nodeId": "...", "tombstone": false } },
    { "key": "orgd:org_...:finance:ledger:2026-07", "value": null,
      "meta": { "vv": {...}, "ts": 2, "nodeId": "...", "tombstone": true }, "dseq": 8 }
  ],
  "batchSeq": 1, "batchTotal": 3 }
```

- 增量采集、分批、墓碑 + dseq、ACK 重发（5s/15s 水位）、严格 GC（等待集合 = 该集合
  复制组）全部复用 pdsync §5.3/§5.6 语义，仅作用域换成 (orgId, collection)；
- encrypted 集合：`value` 即 §20.2.2 密文对象，**复制组内互推全量密文、无名单过滤**
  （复制组成员都是数据账号；名单过滤只发生在 orgq 响应侧，§20.5）；
- 接收方逐条按 vv 裁决合入（幂等，同个人域 apply 规则）。

### 20.5 `orgq-req` / `orgq-resp`（O3，按需查询与写入受理）

```json
// req：查询
{ "op": "query", "orgId": "org_...", "collection": "finance:ledger",
  "prefix": "2026-", "limit": 500, "cursor": "<可省，上一页末 key>" }

// req：写入
{ "op": "write", "orgId": "org_...", "collection": "finance:ledger",
  "records": [ { "key": "...", "value": {...} },
               { "key": "...", "value": null } ] }

// resp（查询应答）
{ "orgId": "org_...", "collection": "finance:ledger", "records": [...],
  "complete": true, "servedAt": 1720000000000 }

// resp（写入回执）
{ "orgId": "org_...", "collection": "finance:ledger",
  "accepted": 2, "rejected": 0, "denied": false }
```

- `limit` 缺省 500、上限 2000；`cursor` 分页（字典序续扫）；`records` 线形同 §20.4
  （查询应答带 meta，写入请求不带 meta——pmeta 由受理方落库时生成）；
- **过滤分流**（数据账号侧）：
  - `filtered`：查询经插件 `canRead(member, collection, key?)` 钩子；写入经
    `canWrite` 钩子；要求数据账号设备运行该插件（后台运行时）；
  - `encrypted`：查询由**内核按当前 acl `readers` 过滤**——非读者回 `denied: true`
    空集（key/时间戳等元数据是明文，非读者连元数据都不给）；写入**不做名单校验**
    （AEAD 完整性在读取方把关，垃圾面有界：成员签名可溯源 + 限流）；数据账号
    无需安装业务插件；
- 受理写入落库后按复制组规则扩散（§20.3/§20.4）；删除（`value: null`）记删除日志；
- 限流沿用 dm 按 from 计数模式；全部数据账号离线时成员侧本地排队（设计文档 §5
  离线语义）。

### 20.6 `orgkey-deliver`（O4，密钥定向投递）

```json
{
  "orgId": "org_...", "collection": "finance:ledger", "epoch": 3,
  "wrappedKey": "<base64>", "nonce": "<base64，24B 随机>",
  "senderRootId": "<64hex>", "recipientRootId": "<64hex>",
  "ts": 1720000000000, "sig": "<base64>"
}
```

- **包裹**：`wrappedKey = crypto_box(collectionEpochKey(32B), nonce,
  recipientOrgPubX25519, ownerOrgPrivX25519)`；Ed25519→X25519 标准转换
  （tweetnacl 口径），两侧密钥均为**组织域身份**（非 root 身份——域隔离红线）；
- **签名**：sender 组织身份 Ed25519 私钥，固定键序紧凑 JSON 载荷：
  `{"collection":...,"epoch":...,"nonce":...,"orgId":...,"recipientRootId":...,"ts":...,"wrappedKey":...}`
  （含 `recipientRootId` 防转投）；
- **接收侧（内核自动，无插件参与）**：`senderRootId` ∈ 当前 acl `owners` → 验签 →
  解 box → 落 `orgkey:{orgId}:{collection}:{epoch}`（personal 域，经 pdsync 扩散到
  自设备）；sender 非 owner / 验签失败 / 本地已有 ≥ epoch 密钥 → 静默丢弃；
- **grant**：owner 侧对新读者逐 epoch（1..current）各发一条——新读者可解密历史；
  **revoke**：acl epoch+1、生成新密钥、向剩余 readers 逐一投递；历史数据不追溯
  重加密（设计文档 §5）；
- 对端离线时走 dm 离线暂存链路（网关密文暂存），上线即达。

### 20.7 `org:acl` 授权名单记录与合并规则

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

- 单记录、`whole` 合并（`updatedAt` 大者胜），但每次合入必须验：`sig` = 变更方
  组织身份密钥对 `{"epoch":...,"orgId":...,"collection":...,"owners":[...],"readers":[...],"resetBy":...,"updatedAt":...}`
  （固定键序）的签名，且签名者 ∈ **变更前**本地名单的 `owners`（创世除外）；
  验签失败 → 拒绝合入、保留本地现状；
- **创世**：集合声明时由声明者写入首个 acl（`owners = [declaredBy]`，自签）；
- **重置接管**（owner 全部离开/失联 → 锁死恢复）：spark 管理员可写入新 acl，
  载荷带 `"resetBy": "<管理员 rootId>"` 并以管理员组织身份签名——`epoch` 重置为 1、
  名单全新、无历史密钥（**只能重启、读不到历史**，设计文档 §5）；接管记录全员可见，
  构成审计事件；
- acl 本身是 `all-members` 系统数据：全员可见 = 有意取舍 + 审计兜底（红线 6）。

### 20.8 与旧链路的灰度关系

- org:meta / ct:org / org:inv 等存量组织数据迁移为内建 `all-members` 集合，
  经 orgsync 同步；org-pull / org-share 旧链路**入站保留、出站按能力探测回退**
  （同 pdsync §7.1 口径：对端回应 orgsync 即只走新链路）；
- 插件 `doc:plugin:` 旧通道（§11 pluginDocs 随快照）由 declareCollection 取代，
  迁移映射见 [插件数据 API](plugin-data-api)；
- 双线并存期间以 orgsync 的 vv 裁决为准——同一记录两路到达时 pmeta 时间戳/向量
  裁决天然幂等。

### 20.9 常量速查

| 参数 | 值 |
| --- | --- |
| hello 触发防抖 | 1 s（同个人域 watcher） |
| dlogAck 重发水位 | 5 s / 15 s（同 pdsync §5.6） |
| orgq limit 缺省 / 上限 | 500 / 2000 |
| orgq 响应分批 | 同 dm 信封体积约束 |
| orgkey box | NaCl crypto_box（Ed25519→X25519），nonce 24B 随机 |
| 集合值加密 | AES-256-GCM，nonce 12B 随机，AAD = orgId:collection:key |
| acl/声明/密钥投递签名链 | 组织域身份 Ed25519（固定键序载荷） |
