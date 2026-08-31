# 插件数据 API（declareCollection 权威说明）

> 本文档是插件保存数据接口的**唯一权威说明**。设计论证见
> [个人数据同步·分期与插件 API](../sync/personal-data-sync-phases) §4 与
> [组织数据同步](../sync/org-data-sync)；
> 字节级协议见 [orgsync（org §20）](../../protocol/org/org-orgsync)；SDK 总表见
> [插件体系](plugin_system)「统一 SDK」。
>
> **实施状态（2026-08-10）**：personal scope 已全链落地——`spark.data.*`
> （declareCollection/save/delete/get/query/dropVersion/saveBlob/readBlob/
> onChange）在 **QuickJS 后台运行时**（host capability `data.*`）与 **iframe
> 视图桥**（SDK → dispatcher → Tauri `plugin_data` 命令 → 内核 `data_ops`）
> 双通路可用；blob 按需拉取（热切/调和/lazy）与 GC 已生效。组织空间的
> accounts/confidentiality 轴、读路径的跨端透明路由（orgq 查询通道）随
> orgsync O2–O3 启用；iframe 侧 `data.onChange` 已可用（远端合入推送），
> 本地写变更不触发通知（本地路径即时可见）。

## 1. 模型：策略是声明，不是调用参数

插件保存数据只有两步：**声明一次集合，之后只读写数据**。

```ts
// 初始化时声明一次（不可变更）
// 组织空间插件的最小声明：sync/accounts 均为缺省，personal/org 由内核按空间处理
declareCollection({
  name: "finance:ledger",
  confidentiality: "encrypted",
  merge: "lww-record",
  version: "1.0.0",
});

// 之后所有读写不携带任何同步参数
save("finance:ledger", "2026-08", record);
del("finance:ledger", "2026-07");
const hash = saveBlob(bytes);
readBlob(hash);
```

同步参数不进 `save` 的原因：同一份数据的两个写入点传了不同策略，收敛即损坏——
策略必须跟着数据集走，不能跟着调用点走。版本化、墓碑、删除日志、加解密、
同步触发全部由内核完成，**对插件不可见**。

## 2. `declareCollection` 参数表

| 参数 | 取值 | 缺省 | 说明 |
| --- | --- | --- | --- |
| `name` | `"{plugin}:{collection}"` | 必填 | 全局唯一；插件前缀必须与调用方插件 id 一致 |
| `scope` | `sync` / `local` | `sync` | 只表达**同步/不同步**；同步到"自设备间（personal）还是组织内（org）"由内核按插件运行空间自动处理，插件不感知 |
| `accounts` | `all-members` / `data-accounts` | **`data-accounts`** | **org 专有**：驻留到哪些账号（org-data-sync §3）。默认最小扩散面；`all-members` 全员驻留须显式声明（组织元数据由内核显式声明此值） |
| `devices` | `all` / `pc-backup` / `pc-only` / `mobile-only` | `all` | 通用：持有账号内部驻留到哪类设备 |
| `confidentiality` | `filtered` / `encrypted` | `filtered` | **org 专有**：明文过滤 / 密文仓库（org-data-sync §5） |
| `merge` | `lww-record` / `append-only` / `whole` | `lww-record` | 合并规则，三档封顶不开放自定义 |
| `version` | 字符串（建议 semver 形如 `"1.0.0"`；字符集 `[0-9A-Za-z.-]`，禁 `:`/`@`） | `"1"` | **集合代际标签**：同名不同 version = 独立命名空间（`name@v{version}`），策略可不同；框架**不解析版本号语义**，代际新旧按声明时间排序（§6） |

**声明校验（任一违反即拒绝注册）：**

1. `accounts`/`confidentiality` 仅在组织空间实例可用（personal 空间隐含自有账号、
   完全信任，无需这两个轴）；
2. `encrypted` 必须搭配 `accounts: "data-accounts"`（全员驻留与限制可见冲突）；
3. `scope: "local"` 忽略 accounts/devices/confidentiality（不驻留他端，无意义）；
   > **local 的精确语义 = 数据不离开本机**；声明记录（`pdecl:`）本身仍经
   > pdsync 在自设备间同步（2026-08-31 裁决：同账号设备互可见「装了哪些
   > 插件/声明了哪些集合」**不是秘密**——对端本就只能运行同账号插件，
   > 声明可见同时是「声明先行」语义的必要部分）。介意此元数据可见的
   > 敏感场景不应依赖 local 隐藏存在性，而应不安装该插件。
4. 同 `name` 同 `version` 但策略不同 → `ImmutableDeclaration`（代际内不可变更）；
   同 `name` 新 `version` 字符串 → 合法，创建独立命名空间（§6）。

**组合示例：**

| 场景 | 声明 |
| --- | --- |
| 个人 AI 会话 | 个人空间插件，全缺省（sync + devices:all） |
| 个人私密日记（不上手机） | 个人空间插件 + `devices: "pc-only"` |
| 组织结构/通讯录（内核内建） | `accounts: "all-members"`（内核显式声明） |
| 组织共享相册 | `accounts: "all-members"` + `devices: "pc-backup"`（记录全员，blob 只驻留 PC） |
| 组织业务数据（项目/文档） | 全缺省（sync + data-accounts + filtered） |
| 薪酬/法务（连管理员也不可见） | `confidentiality: "encrypted"`（accounts 缺省即 data-accounts） |

**驻留 ≠ 访问**：devices 只约束持久驻留；未驻留的设备经查询通道临时取
（优先本账号其他设备，其次数据账号），本地缓存可淘汰。`data-accounts` 集合
对普通成员整体可查询不驻留。

## 3. 数据读写

| 接口 | 语义 |
| --- | --- |
| `save(collection, key, value)` | 写记录；自动版本化/加解密/触发同步；同 key 覆盖 |
| `del(collection, key)` | 删除；自动墓碑 + 删除日志，传播到复制组 |
| `get(collection, key)` | 读单条；未驻留时透明走查询通道（见下） |
| `query(collection, { prefix?, limit?, cursor? })` | 前缀扫描分页，limit 缺省 500 上限 2000 |
| `onChange(fn)` | 远端合入本插件集合时回调 `{pluginId, name, keys}`；本地写不触发（本地路径即时可见） |

**读路径透明路由**（插件无感）：

- 本地已驻留 → 直接读；
- 本账号其他设备持有（devices 轴未驻留本机）→ 经 pdsync-attachment 式按需拉取；
- `data-accounts` 集合且本账号非数据账号 → 经 orgq 查询通道向在线数据账号取
  （filtered 过 `canRead` 钩子，encrypted 过 readers 名单过滤后本地解密）；
- 全部持有者离线 → 返回缓存（标注陈旧）或 `UnavailableOffline` 错误。

## 4. 大文件（内建 blob）

- `saveBlob(bytes) → hash`：内容哈希寻址；记录中以 `{hash, name, size, mime}` 引用；
- `readBlob(hash)`：本地缺失时从任一在线持有设备拉取并校验哈希；无持有设备在线
  返回"暂不可用"，记录本身不丢；
- 全局唯一策略：PC eager 全量、手机 lazy 占位；驻留跟随集合 devices 轴；
- 插件不可自定义大文件策略。

## 5. 权限（org scope）

### 5.1 filtered：钩子

```ts
onReadFilter("finance:ledger", (member, key) => member.role === "finance");
onWriteFilter("finance:ledger", (member, key, value) => validate(value));
```

- 钩子在**数据账号侧**执行（成员侧 UI 隐藏只是体验，不是安全边界）；
- 要求数据账号设备运行该插件（后台运行时）；未运行时该集合只存不服务；
- 钩子逻辑可任意复杂，spark 不内置权限模型。

### 5.2 encrypted：授权名单

```ts
grantAccess("finance:ledger", [memberA, memberB]);  // 内核自动派发密钥
revokeAccess("finance:ledger", [memberB]);          // 内核自动轮换 epoch
listAccess("finance:ledger");  // → { owners, readers, epoch }
```

- 插件按自己的权限模型评估"谁该有访问权"，把结果**物化为名单**；内核不理解
  评估逻辑，只认名单数据；
- 名单管理权属于 **owner**（插件声明时指定的业务负责人），不属于 spark 管理员；
  spark 管理员的唯一兜底是锁死后的重置接管（只能重启、读不到历史）；
- 名单及其变更历史全员可见（有意取舍 + 审计兜底）；
- 密钥生命周期（生成/轮换/派发/自设备扩散）全由内核完成，插件不接触密钥。

## 6. 声明的生命周期与版本迁移

- **声明先行**：集合声明作为系统记录先于数据同步（对端合入数据前必已知策略）；
- **代际内不可变更**：同 `name` 同 `version` 的策略一旦声明即冻结；
- **升级 = 同名新代际**：改策略时以**新版本号字符串**重新声明（建议 semver
  递增，但框架不解析语义、按声明时间定新旧），框架按 `name@v{version}`
  管理独立命名空间（存储键/同步复制组/授权名单均按代际隔离）：
  - 读写默认作用于该插件已声明的**最新代际**（声明时间最新者）；
  - 迁移期插件可显式读取旧代际（`get/query` 带 `{ version }` 选项），自行搬运
    数据到新代际；框架**不做自动数据迁移**（业务语义只有插件懂）；
  - 迁移完成调 `dropVersion(name, v)` 通知框架清理旧代际命名空间
    （同步到复制组后删除）；旧代际数据在清理前仍可被历史持有端同步，
    不会静默丢失；
- **撤回**：插件卸载时集合声明与数据的清理策略随插件生命周期设计定。

## 7. 与现有 `sdk.docs` 的迁移映射

现有 `defineCollection + syncStrategy` 到声明式 API 的对应：

| 旧（sdk.docs） | 新（declareCollection） |
| --- | --- |
| `syncStrategy: "personal"`（spaceId='personal'） | 个人空间实例全缺省（`scope: "sync"`，内核按空间处理为自设备间） |
| 带 orgId 自动同步 | 组织空间实例全缺省（`scope: "sync"`）；需全员驻留时显式 `accounts: "all-members"` |
| `__sync === false` / mode ∈ {local, none, disabled} | `scope: "local"` |
| `doc:plugin:` 键 + pluginDocs 随快照 | `orgd:{orgId}:{name}@v{version}:` + orgsync 复制组 |

旧通道在新 API 上线后按能力探测灰度下线（[orgsync §20.8](../../protocol/org/org-orgsync#heading-20-8)）；存量插件迁移期
两通道并存，vv 裁决幂等。

## 8. 权限要求与错误语义

- SDK 权限：读写自身域数据需 `storage:read` / `storage:write`（基础权限，
  见 [插件体系](plugin_system) 权限表）；`grantAccess`/`revokeAccess` 无额外权限项，
  由内核按名单 owner 签名校验；
- 常见错误：`CollectionNotDeclared`（未声明先读写）、`DeclarationConflict`
  （轴取值冲突）、`ImmutableDeclaration`（重复声明不同策略）、`AccessDenied`
  （钩子/名单拒绝，含非 owner 调 access API）、`KeyUnavailable`（encrypted
  集合本账号无当前 epoch 密钥——非读者的写/读拒绝）、`UnavailableOffline`
  （无持有者在线且无缓存）。
- access API（grant/revoke/list）权限：`storage:write`；内核强制集合名插件
  前缀归属（插件 A 不可操作插件 B 的集合名单）、orgId 按声明/实例空间绑定
  注入（不接受插件自报）、调用方须为该组织成员。

## 9. 完整示例：财务插件

```ts
// 组织空间插件；scope 缺省 sync（同步到组织内由内核按空间处理，插件不感知）
// 全员可见的流水目录（元数据）
declareCollection({ name: "finance:ledger-index",
  accounts: "all-members", merge: "lww-record" });

// 薪酬明细：只有财务组能看，连 spark 管理员也不可见
// accounts 缺省即 data-accounts
declareCollection({ name: "finance:payroll",
  confidentiality: "encrypted", merge: "lww-record" });
// 声明时指定 owner = 财务负责人 rootId；之后名单自治
grantAccess("finance:payroll", [finLead, hrLead]);

// 日常读写：与权限机制完全无关
save("finance:payroll", `2026-08:${memberId}`, payslip);
```
