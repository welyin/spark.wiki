# org-sync
> 来源：organization/sync.ts/org-share-sync.ts/plugin-org-sync.ts。
>
> ⚠️ 决策变更（2026-09-10）：组织与共同体已合并为统一概念（成员分个人/组织两类，加入类型由创世策略声明；副本按全副本设备计数）。本篇涉及"叶组织/共同体域"二分的规则以 [docs/product/community/model.md](../../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53。

## 4. 组织同步快照与版本（organization/sync.ts）

### 4.1 OrganizationSyncSnapshot（sync.ts:12-24）

```
{ orgId,
  summary: { orgId, name, description, createdAt, createdBy, updatedAt,
             memberCount, adminCount,
             gateways?, orgAddress?, isPublic?, avatar?,   // 保留键显式字段（§14/§15/§16/组织 logo）
             metadata?: Record<string,unknown> },
  members: [{ rootId, role, joinedAt, addedBy, nodeInfo?: { peerId?, addresses },
              nickname, avatar, signature, gender, region,  // 组织身份字段（F2 起，仅本人可改）
              usePersonalIdentity? }],
  transactions: OrganizationTransactionRecord[],
  sync: OrganizationSyncVersions }       // 仅 versions，无 sections/lastSyncedAt
```

`summary.metadata` = 记录中**非保留键**的剩余字段（保留键：orgId/name/description/
createdAt/createdBy/updatedAt/members/sync/gateways/orgAddress/isPublic/avatar/
basePluginDomain，
sync.ts:26-48）——`recoverySecret`、`orgSecret`
借此随快照流动；组织根私钥加密字段虽非保留键，但**必须被排除在快照构建之外**（§15）。

身份字段上线线形（M1 起，Rust 侧已扩展，TS 侧追赶中——TS 旧实现 None=丢键，无法
传播清除）：

- members 身份字符串字段（nickname/avatar/signature/gender/region）：构建时**未设置
  一律上线为空串 `""`**（显式墓碑，让「清除」可传播）；旧对端不携带时键缺失
- members `usePersonalIdentity`：`Option<bool>` 原样上线（`false` 显式发送，
  true→false 的关闭可传播）；旧对端不携带时键缺失
- summary `avatar`（组织 logo）：`OrganizationRecord.avatar` 为 `String`（空串=无，
  serde 空串丢键）；快照推送侧**恒 Some**（含 `""`，「清除」可传播）；写入侧
  （create/`update_org_info`）过 `validate_avatar`（data-URL ≤200KB）

### 4.2 版本构造与比较

- `buildOrganizationSyncVersions(record, transactionsVersion = record.updatedAt)`（sync.ts:50-57）：
  四个版本字段**全部等于 `record.updatedAt`**，仅 transactionsVersion 可独立（实际取最近事务 createdAt）
- `isOrganizationSyncStale(local, incoming)`（sync.ts:166-177）：local 缺失 → true；
  否则 incoming 的**任一**字段严格大于 local 对应字段 → true。两个方向可同时为 true（分叉）

### 4.3 合并规则 mergeOrganizationSyncSnapshot（sync.ts:93-164）

- 成员按 rootId 合并：incoming 覆盖 existing 的同名字段，但 `nodeInfo` 为 undefined 时保留 existing 值
- 成员身份字符串字段（M1 墓碑语义）：incoming `""` → **清除本地值**、非空 → 覆盖、
  键缺失（旧对端未携带）→ 保留 existing
- 成员 `avatar` 在墓碑语义上再加**入站校验**：非空 incoming 须过
  `validate_avatar`（`data:image/` 前缀、序列化 ≤200KB），非法值忽略（保留 existing）
  ——快照由组织成员 serve，属内部威胁面，与本地写路径同口径
- 成员 `usePersonalIdentity`：键存在（**含 `false`**）→ 采用；键缺失 → 保留 existing
- summary `avatar`（组织 logo）：显式携带为准（含 `""` → 清除）、键缺失（旧对端
  未携带）→ 保留 existing；**合并侧不做入站校验**（校验收敛在写入侧，
  已知缺口：恶意成员可经快照塞入任意字符串，待收口）
- 动态字段（metadata）：`{...existingDynamic, ...incomingDynamic}` 合并后删除全部保留键
- 固定字段以 incoming 快照为准；`updatedAt = max(existing, incoming)`
- `sync = { versions: snapshot.sync, sections: ['summary','members','member-details','transactions'],
  lastSyncedAt: Date.now() }`

> 兼容结论：Rust 线形已扩展（墓碑 `""` 与 `usePersonalIdentity: false` 显式上线），
> TS 侧追赶前，旧对端发来的快照身份键缺失 → 按「保留 existing」处理，不会被旧值
> 复活问题影响；新端发给旧端时旧端把 `""` 当普通空串值处理，同样不会复活已清除值。

### 4.4 normalizeIncomingSnapshot（p2p/org-share-snapshot.ts:4-23）

接收侧统一入口，兼容两种线形：

- 有 `summary` 且有 `sync` 且 `members` 为数组 → 原样视为快照（pull 响应路径）
- 否则按原始 OrganizationRecord 处理：`buildOrganizationSyncSnapshot(record, record.transactions ?? [])`——
  ⚠️ **版本被重建**：四字段全部塌缩为 `record.updatedAt`，发送方记录里的 transactionsVersion 丢失

### 4.5 线形不一致（重要）

- org-share **推送**上线的是**原始 OrganizationRecord**（带 `sync:{versions,sections,lastSyncedAt}`，
  org-share-sync.ts:393：`organization.sync ? organization : buildOrganizationSyncSnapshot(...)`，
  而 service 层所有记录都带 sync → 恒走原样分支）
- org-pull-org **响应**发的是 §4.4 重建的**快照**（org-pull-sync.ts:232）
- 两条路径最终都经 normalizeIncomingSnapshot + merge 落库，语义等价但**字节形状不同**；
  Rust 实现两者都必须接受


## 7. org-share 推送流程（org-share-sync.ts:384-484）

> **出站已停发（阶段四A P3，2026-09，协议守护已会签——见
> [p3-legacy-outbound-retirement-cosign](p3-legacy-outbound-retirement-cosign)）**：org-share 推送
> （含能力探测回退与 pubsub 兜底）全部删除——组织更新传播由 orgsync
> 反熵承接（写入事件即时 hello + tick 周期 hello，见 [org-orgsync](org-orgsync)）。
> ~~**入站接收保留**（旧端推送仍合入，P4 统一清除）~~——**已退役（C8/P4）**：
> 入站接收面已随 legacy org-share/org-pull 平面统一清除从实现删除。
> 以下为历史线形留档。

发送 `syncOrganizationToMember(nodeInfo, targetRootId, organization)`：

1. `syncId = randomBytes(12).toString('hex')`（24 hex，:391）
2. 若已知目标 peerId 且存在历史 sync-state：stale 检查（⚠️ 因 [p2p-known-issues](p2p-known-issues) §18.2 的污染，
   该检查恒判不 stale，即**存在历史记录后推送恒被跳过**——现状如此，Rust 复刻时需决策是否带 bug 对齐）
3. `connectPeer` → 等待目标订阅 `spark-sync`（最长 5000ms，200ms 轮询，org-share-session.ts:44-68）
4. **直连优先**：`/spark/org-share/1.0.0` 逐地址尝试，响应 `ok && syncId 匹配` 即送达，
   写 sync-state 后返回（:320-382、435-442）
5. **pubsub 兜底**：向 `spark-sync` 广播 org-share 信封，重试节奏 `[0, 400, 1000, 2000, 3500]`ms 共 5 次，
   每次发布后等 ack 1500ms（:444-481）；收到匹配 syncId 的 org-share-ack 即送达
   （ack 可先于等待到达，有竞态缓存，org-share-session.ts:11-38）
6. 全部失败抛 `Organization sync ack timeout`

接收 `applyIncomingOrgShare`（:178-252，pubsub 与直连共用）：

1. payload 须有 `targetRootId` 与 `organization.orgId`
2. **本机当前 rootId 必须等于 targetRootId**（定向投递，不符静默丢弃）
3. 本机 rootId 必须在 organization.members（或 summary.members）中
4. `normalizeIncomingSnapshot` → `mergeOrganizationSyncSnapshot(existing, snapshot)` 落库 `org:meta:<orgId>`
5. 应用 pluginDocs（§11）
6. 回 ack：直连路径写响应帧；pubsub 路径广播 org-share-ack（domain='system'）


## 11. pluginDocs 随组织同步（p2p/plugin-org-sync.ts）

- 条目：`{ domain, collection, id, payload, meta: { vv, ts, nodeId? }, schema? }`（:7-14）
- 收集：扫 `doc:plugin:` 前缀键（键形 `doc:<domain=plugin:*>:<collection>:<id>`，:16-29），
  仅取 `payload.orgId === 目标 orgId` 且未标记同步禁用
  （`payload.__sync === false`，或 `__sync.disabled === true`，或 mode/strategy ∈ {local, none, disabled}，:31-48），
  meta 从本地 meta 键读取（须有 vv 与 ts），schema 从集合策略注册表读取
- 应用：逐条 `applyRemoteUpdate`（:126-147）
- 挂载点：org-share payload.pluginDocs（org-share-sync.ts:430）、org-pull-org 响应 pluginDocs（org-pull-sync.ts:239）


## 12. K 副本统计口径（org-share-sync.ts:107-176）

> ⚠️ 2026-09-10 决策：副本责任落在**设备层**——K 按全副本设备计数、成员资格是持有前提；本节"按成员 peerId 计副本"的口径（§12.2）为旧模型留档，新口径的规格化待 A53 改写（另见 [组织数据同步](../../architecture/sync/org-data-sync) §4）。

### 12.1 参数

- 副本目标 **K = 3**（`ORG_REPLICA_TARGET`，constants.ts:152；含本机）
- 新鲜窗口 **30 天**（`ORG_REPLICA_FRESH_WINDOW_MS = 30*24*60*60*1000`，constants.ts:161）

### 12.2 逐成员判定（getOrgSyncOverview）

对组织每个成员（按记录 members 顺序，rootId 非法跳过）：

- `state = org-sync-state[member.nodeInfo.peerId, orgId]`（成员无 peerId 则 state=null）
- `recentlySynced = state && (now - state.lastSyncedAt ≤ 30天)`
- `coversCurrent = state && currentVersions && !isOrganizationSyncStale(state.versions, currentVersions)`
  - currentVersions = `record.sync.versions`，缺失时以 `buildOrganizationSyncVersions(record)`（= updatedAt）兜底
  - 语义：sync-state 记录的版本仍覆盖当前组织版本（静默组织的健康副本不因 TTL 误判过期）
- **`everSynced = isSelf || recentlySynced || coversCurrent`**（本机恒为 true）
- **`syncedPeers` = everSynced 为 true 的成员数**；`totalMembers` = 有效成员数；
  返回 `lastSyncedAt = state?.lastSyncedAt ?? null`

判定逻辑是"30 天窗口内同步过"**或**"版本仍覆盖"二选一（constants.ts:154-161 的设计注释：
不能只用版本比较——每次编辑会瞬间翻转；也不能只用 TTL——静默组织不会刷新 sync-state）。

### 12.3 形状污染对统计的影响

share 路径写入的 sync-state 其 `versions` 是外壳对象（[p2p-known-issues](p2p-known-issues) §18.2），
此时 `isOrganizationSyncStale(state.versions, currentVersions)` 中 local 四字段全 undefined，
比较恒 false → `coversCurrent` 恒 true → 该成员**永久计入** everSynced（绕过 30 天窗口）。
pull 路径写入的规范 versions 不受影响。

### 12.4 管理员补副本（p2p-node.ts:507-568，M6 改事件驱动）

原为 keepalive 每 tick 触发（连接策略 M6 收尾后改为**组织写入事件点**触发，见
[connection-policy-implementation](p2p/connection-policy-implementation) §9.6）：本机为
**admin** 的组织在写入推送路径检查副本，`syncedPeers < K(=3)` 时，向 `!isSelf &&
!everSynced` 且有 nodeInfo 的成员推送 org-share，**每组织每次最多 2 个**；带每 org
5min 节流防写入风暴。tick 内不再周期补副本。


## 8. org-sync-state 记账

见 [p2p-org-sync](p2p-org-sync) §11。org-sync 侧补充：K 副本概览（§12）是该记录的唯一消费者；
admin 补副本推送（§12.4）与"是否跳过推送"判定（§7.2）也读它。
