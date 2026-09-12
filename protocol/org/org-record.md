# org-record
> 来源：organization/types.ts/service.ts/transaction-store.ts。
>
> ⚠️ 决策变更（2026-09-10）：组织与共同体已合并为统一概念（成员分个人/组织两类，加入类型由创世策略声明；副本按全副本设备计数）。本篇涉及"叶组织/共同体域"二分的规则以 [docs/product/community/model.md](../../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53。

## 1. 身份锚点

- `rootId = sha256hex(原始 32 字节 Ed25519 根公钥)`（64 字符小写 hex，identity/root-id.ts:292）
- 根公钥在协议载荷中的编码：**base64（原始 32 字节，非 PEM）**
- 组织内所有 rootId 字段统一 `trim().toLowerCase()` 并须匹配 `^[0-9a-f]{64}$`


## 3. 组织记录（org:meta:<orgId>）

### 3.1 OrganizationRecord 字段（organization/types.ts:38-55）

```
orgId:            string   // `org_${randomBytes(8).toString('hex')}` → "org_" + 16 hex（service.ts:88-90）
name:             string   // trim + 连续空白归一为单空格（service.ts:13-19）
description:      string
createdAt / updatedAt: ms
createdBy:        string   // rootId
recoverySecret?:  string   // randomBytes(32).toString('hex') → 64 hex（service.ts:124）
members:          OrganizationMember[]
sync?:            OrganizationSyncState
gateways?:        string[] // rootId 列表（64 hex），管理员指定 2–3 个组织网关（§14，本期新增）
```

其余动态键经 extra 承载并随快照 metadata 流动（§4.1）：`orgSecret`（§13）、
组织根私钥加密字段（§15，**例外：不进快照**）等。

OrganizationMember（types.ts:19-25）：

```
{ rootId, role: 'admin'|'member', joinedAt: ms, addedBy: rootId,
  nodeInfo?: { peerId?: string, addresses: string[] } }
```

> **C0 共同体扩展（协议先行，尚无实现）**：`OrganizationRecord` 追加可选
> `domainType: 'leaf'|'community'`（缺省 leaf，创建后不可变）；`OrganizationMember`
> 追加可选 `kind: 'person'|'org'`（缺省 person）与 `orgBinding`。字节级定义、
> 加入验证硬规则与兼容策略见 [community/org-genesis](../community/org-genesis) §3。
> ⚠️ 2026-09-10 决策：`domainType` 二分将改由创世策略的「成员类型门槛」声明
> 取代（仅个人/仅组织/两者，默认维持现状、存量零迁移）；本注记涉及字段待 A53 改写。

> **O2b 端点化（2026-08-10）**：nodeInfo 升级为按 deviceUid 聚合的端点集——
> 单端点恒为上述单对象线形（可含 `deviceUid` 键，旧端忽略），多端点序列化为
> 数组。聚合/墓碑化/兼容规则见 [org-orgsync](org-orgsync) §20.8.1。

OrganizationSyncState（types.ts:27-36）：

```
{ versions: { summaryVersion, membersVersion, memberDetailsVersion, transactionsVersion },
  sections: Array<'summary'|'members'|'member-details'|'transactions'>,
  lastSyncedAt: ms }
```

存储：LevelDB 键 `org:meta:<orgId>`（`ORG_META_PREFIX`，organization/constants.ts:1），值 = 记录 JSON。

### 3.2 角色与约束（service.ts）

- 角色仅 `admin` / `member`；创建者自动为唯一 admin（service.ts:125-132）
- 移除 admin 时若 admin 总数 ≤ 1 拒绝（必须保留至少一名 admin，service.ts:472-477）
- 添加成员：`rootId` 规范化后查重；重复添加视为"更新 nodeInfo"（未提供 nodeInfo 时保留原值，
  service.ts:223-266）；新成员 role 固定 `member`（service.ts:268-274）
- nodeInfo 归一化：peerId trim 后 < 8 字符拒绝；peerId 与 addresses 至少其一；
  全空视为未提供（可后续回填——P2 起经成员自写 `org:member:` 条目 orgsync 扩散，
  见 [org-claim](org-claim) 末注；P2 前为 nodeInfoClaim 通道，service.ts:46-77）
- UI 展示排序：admin 优先，其余按 joinedAt 升序（sortMembers，service.ts:79-86）

### 3.3 事务记录（transaction-store.ts，与记录分离存储）

- 键 `org:tx:<orgId>:<createdAt>:<txId>`；`txId = randomBytes(8).toString('hex')`（16 hex）
- 记录：`{ txId, orgId, type: 'create'|'member-add'|'member-update'|'member-remove'|'delete',
  createdAt, actorRootId, targetRootId?, summary, payload? }`
- ⚠️ **事务目前不跨节点传播**：org-share 快照构建时 transactions 实参为 `[]`（sync.ts:59 缺省），
  接收侧 merge 也完全不写 org:tx: 键（sync.ts:93-164）；org:tx: 是纯本地审计日志
