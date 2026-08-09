# 组织模块规格（organization）

> 来源：反向提取自 `desktop/src/main/organization/`（invite / node-info-claim / service / sync /
> transaction-store / types）与 `desktop/src/main/p2p/`（org-share-sync / org-pull-sync /
> org-recovery / org-share-snapshot / plugin-org-sync / p2p-node）、`desktop/src/main/bootstrap.ts`。
> 网络层消息格式（信封签名、直连协议帧、node-announce、邻居池）见 [p2p-messages.md](p2p-messages)；
> rootId/公钥派生见 [identity.md](identity)。
> §20 起为账号角色模型的**新协议（设计定稿，实现中）**，设计论证见 [组织数据同步](../design/org-data-sync)。

## 1. 身份锚点

- `rootId = sha256hex(原始 32 字节 Ed25519 根公钥)`（64 字符小写 hex，identity/root-id.ts:292）
- 根公钥在协议载荷中的编码：**base64（原始 32 字节，非 PEM）**
- 组织内所有 rootId 字段统一 `trim().toLowerCase()` 并须匹配 `^[0-9a-f]{64}$`

## 2. 邀请码（organization/invite.ts）

### 2.1 payload 字段（invite.ts:9-20）

```json
{
  "type": "spark-org-invite",
  "version": 1,
  "orgId": "org_<16hex>",
  "orgName": "<组织名，可空串>",
  "inviter": { "rootId": "<64hex 小写>", "peerId": "<可省>", "addresses": ["<multiaddr>", ...] },
  "createdAt": 1720000000000
}
```

### 2.2 编码（invite.ts:29-41）

- `base64url(JSON.stringify(payload) 的 UTF-8)`：`+`→`-`、`/`→`_`、**去掉 `=` padding**；紧凑 JSON 无空格
- 解码时 `-`→`+`、`_`→`/`，按 `(4 - len%4) % 4` 补 `=` 后 base64 解码
- **不签名、不含密钥**——邀请码不是 capability，仅作引导线索（invite.ts:1-7）

### 2.3 解析校验（invite.ts:44-89）

按序校验，任一不符抛出中文错误：

1. base64url 可解码且为合法 JSON
2. `type === 'spark-org-invite' && version === 1`
3. `orgId` 为非空字符串（trim 后使用）
4. `inviter.rootId` 匹配 `^[0-9a-f]{64}$`（先 trim 再 lowercase 后校验）
5. `inviter.addresses` 过滤非字符串/空串；`peerId` 非空才保留；**peerId 与 addresses 至少其一**
6. 有效期：`createdAt` 为 number 且 `createdAt > 0` 且 `Date.now() - createdAt ≤ 24h`
   （`ORG_INVITE_MAX_AGE_MS = 24*60*60*1000`，invite.ts:27）。
   ⚠️ 只查"过去 24h"，**未来的 createdAt 不设上限**（无 `Math.abs`）
- 归一化返回：`orgName` 缺省为 `''`，rootId 小写，addresses 过滤后数组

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
  全空视为未提供（可后续经 nodeInfoClaim 回填，service.ts:46-77）
- UI 展示排序：admin 优先，其余按 joinedAt 升序（sortMembers，service.ts:79-86）

### 3.3 事务记录（transaction-store.ts，与记录分离存储）

- 键 `org:tx:<orgId>:<createdAt>:<txId>`；`txId = randomBytes(8).toString('hex')`（16 hex）
- 记录：`{ txId, orgId, type: 'create'|'member-add'|'member-update'|'member-remove'|'delete',
  createdAt, actorRootId, targetRootId?, summary, payload? }`
- ⚠️ **事务目前不跨节点传播**：org-share 快照构建时 transactions 实参为 `[]`（sync.ts:59 缺省），
  接收侧 merge 也完全不写 org:tx: 键（sync.ts:93-164）；org:tx: 是纯本地审计日志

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

## 5. nodeInfoClaim（organization/node-info-claim.ts）

### 5.1 格式（node-info-claim.ts:16-24）

```json
{
  "type": "spark-node-info-claim",
  "version": 1,
  "rootId": "<64hex>",
  "publicKey": "<base64，原始 32 字节根公钥>",
  "nodeInfo": { "peerId": "<可省>", "addresses": ["<multiaddr>", ...] },
  "timestamp": 1720000000000,
  "signature": "<base64>"
}
```

### 5.2 签名（node-info-claim.ts:27-39、bootstrap.ts:28-48）

- **待签名载荷**（`buildNodeInfoClaimPayload`）= 固定键序紧凑 JSON：
  ```
  {"type":...,"version":...,"rootId":...,"publicKey":...,
   "nodeInfo":{"peerId":<peerId ?? null>,"addresses":<数组>},"timestamp":...}
  ```
  注意 `nodeInfo.peerId` 缺省时序列化为 **`null`**（`?? null`）；而线上 claim 对象本身
  （`JSON.stringify({...unsigned, signature})`）若 peerId 为 undefined 则**整个键被丢弃**——
  两种序列化不同，验签时统一经 buildNodeInfoClaimPayload 归一，故互认无碍
- 密钥：**root 身份 Ed25519 私钥**（`rootIdentityManager.signWithRootIdentity`，root-id.ts:747-757，
  tweetnacl detached）
- 输入字节 = 载荷字符串 UTF-8；输出 = 64 字节签名的 **base64**

### 5.3 校验规则 verifyNodeInfoClaim（node-info-claim.ts:62-104）

纯函数，按序：

1. 结构校验（type/version/字段类型；addresses 必须是数组；**不要求 peerId 存在**）
2. 新鲜度：`|now - timestamp| ≤ 10 min`（`NODE_INFO_CLAIM_MAX_AGE_MS = 10*60*1000`，:14；
   未来 10 分钟内也接受）
3. rootId 匹配 `^[0-9a-f]{64}$`
4. **身份绑定**：`sha256hex(base64decode(publicKey)) === rootId`（不符报 `public-key-root-mismatch`）
5. Ed25519 验签：payload（§5.2 重建）+ signature(base64) + publicKey(base64)，
   tweetnacl detached verify（root-id.ts:183-195）；公钥须 32 字节、签名须 64 字节

### 5.4 应用条件 applyNodeInfoClaim（service.ts:381-458）

在 §5.3 全部通过后，还须：

1. 若上下文带连接层 `remotePeerId` 且 claim 声明了 `nodeInfo.peerId`，两者必须相等（防代填他人地址，:393-400）
2. claimedNodeInfo 归一化后非空（peerId 或 addresses 至少其一）
3. 遍历本地全部组织记录：**本机当前用户是该组织 admin** 且 **claim.rootId 是该组织成员** 才落库；
   非管理员组织静默跳过（:411-418）
4. 与现有 nodeInfo 完全一致（peerId 相等且 addresses 的 JSON 序列化相等）则跳过，不 bump 版本（:420-425）
5. 落库：更新成员 nodeInfo、bump updatedAt、追加 `member-update` 事务（actor = claim 者本人）、
   重建 sync 版本；随后尽力向其余已知成员推送更新后快照（:427-456）
6. 入口侧还有一道前置闸：org-pull-list 只在 requesterRootId 是本地某组织**已知成员**时才处理
   其捎带的 claim（org-pull-sync.ts:165-184），未认证请求不触发验签与落库扫描

## 6. 加入流程（invite → 连接 → claim → 拉取）

1. 管理员 `addMember` 预录被邀请人 rootId（可暂无 nodeInfo），随后尽力向其已知地址推送快照；
   成员离线不视为失败（service.ts:216-309、537-571）
2. 管理员 `createOrgInvite`：payload.inviter = 本机 rootId + 当前 peerId/地址（service.ts:315-339）
3. 被邀请人 `acceptOrgInvite(code)`（service.ts:345-374）：
   - 解码校验邀请码（§2.3）；拒绝自己发给自己的邀请码
   - 构造自签 nodeInfoClaim（bootstrap.ts:28-48：rootId + 根公钥 + 本机 peerId/地址 + 当前时间戳）
   - `connectAndPull(inviter.nodeInfo, { nodeInfoClaim })` → 连接邀请人并执行 org-pull 对账（§9），
     claim 随 org-pull-list 请求捎带
   - 拉取完成后查本地 `org:meta:<invite.orgId>`：记录存在且自己为成员才算加入成功，
     否则报"请确认管理员已先将你的 RootID 录入组织成员"
4. **组织邀请走 DM 系统消息确认流程**（信封 kind 见 [p2p-messages](p2p-messages) §19.2）：
   - 邀请人 `org_send_invite`（admin 校验 + §2 邀请码编码）落出站记录
     `org:inv:out:{orgId}:{peerRootId}` 后经 dm 投递 `org-invite` 信封（body 携
     inviteId/inviteCode/orgId/orgName/orgDescription?/orgAvatar?/inviterNickname/
     inviterAvatar?）；寻址三级回退：显式参数 → 预录成员 nodeInfo → 朋友记录
   - 被邀请人侧入站幂等落 `org:inv:in:{orgId}:{peerRootId}`（终态不重置），并在
     personal 空间系统会话 `sys:notice` 追加链接卡片消息（url
     `spark-org-invite://{inviteId}`，按消息 id 去重）→ 未读+1 + `ChatReceived` /
     `OrgInviteReceived` 事件；点卡片弹确认抽屉走 `org_respond_invite`（accept 先用
     记录内 inviteCode 走 §6 凭码加入编排，失败保持 pending 不回发），随后回发
     `org-invite-reply`（邀请人寻址从 inviteCode 内 nodeInfo 提取，不受 24h 有效期约束）
   - 邀请人收 `org-invite-reply`：出站记录存在且 pending → 置终态 →
     `OrgInviteUpdated` 事件（data 为完整 `OrgInviteRecord`）
   - `OrgInviteRecord`：`{id, orgId, orgName, orgAvatar?, peerRootId, peerNickname,
     direction(outgoing|incoming), status(pending|accepted|declined), inviteCode?(仅
     入站保存), createdAt, updatedAt}`；状态机 pending→accepted|declined **终态不可逆**，
     同 (orgId, peer) 只留一条原地更新；记录是双方本机数据，不随组织快照同步；
     展示字段均为对端自报，成员资格校验在 accept 拉取侧完成

## 7. org-share 推送流程（org-share-sync.ts:384-484）

发送 `syncOrganizationToMember(nodeInfo, targetRootId, organization)`：

1. `syncId = randomBytes(12).toString('hex')`（24 hex，:391）
2. 若已知目标 peerId 且存在历史 sync-state：stale 检查（⚠️ 因 §p2p-messages 18.2 的污染，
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

## 8. org-sync-state 记账

见 [p2p-messages.md](p2p-messages) §11。org.md 侧补充：K 副本概览（§12）是该记录的唯一消费者；
admin 补副本推送（§12.4）与"是否跳过推送"判定（§7.2）也读它。

## 9. org-pull 拉取/对账流程（org-pull-sync.ts:298-467）

`reconcileFromPeer(nodeInfo, { nodeInfoClaim? })`：

1. 连接目标 → 发 `org-pull-list`（payload 带本机 rootId、本机 peerId、可选 nodeInfoClaim）
2. 对端响应可见组织列表 `{orgId, sync}`（成员校验通过才列出，见 §9.2）
3. 取"本地相关组织 ∪ 对端可见组织"逐个对账：
   - 本地有、对端列表没有 → 发 `org-pull-org` 确认：`status:'member'` 则合并落库并记 sync-state；
     `status:'removed'` 则**删除本地记录**；无有效响应且本地更新 → 反推 org-share
   - 双方都有 → 双向 stale 比较：本地严格更新（且对端不更新）→ 反推；完全等价 → 跳过；
     其余（对端更新或双方分叉）→ 发 `org-pull-org` 拉取合并
   - `status:'removed'` 的删除同样适用于此分支
4. 成功拉取后写 sync-state（规范 versions 形状，org-pull-sync.ts:288）
5. 返回计数 `{ checked, synced, removed, pushAttempted, pushed, pulled, skipped }`（synced === pulled）

### 9.2 响应侧成员校验 memberAuthStatus（org-pull-sync.ts:98-116）

- requesterRootId 不在 members → `{ ok:false, reason:'not-member' }`
- 成员记录**有** `nodeInfo.peerId` 时：`requesterPeerId`（请求声明值，缺省回退连接层 remotePeer）
  必须与之相等，否则 `peer-mismatch`
- ⚠️ requesterPeerId 是请求方自报值，无密码学绑定；真正的防伪是 claim 链路（§5.4）
- org-pull-org 对校验失败统一回 `ok:true, status:'removed'`——与"组织真被删除"**不可区分**，
  拉取方据此删除本地记录（peerId 漂移且 claim 未先行回填时会自我剔除；
  缓解：list 请求先处理 claim 再重读记录，org-pull-sync.ts:167-184）

## 10. org-recovery 流程

- token 算法与协议帧见 [p2p-messages.md](p2p-messages) §8
- 恢复视图 `getRecoveryView`（service.ts:158-197）：当前用户为成员的每个组织一条
  `{ orgId, recoverySecret, memberNodeInfos }`（仅含 addresses 非空的成员 nodeInfo）
- 存量组织缺 recoverySecret 时由 **admin 惰性补齐**（随机 64 hex，bump updatedAt 后落库，
  经反熵扩散；非成员角色本轮跳过等待 gossip，service.ts:173-186）
- 触发与拨号口径见 [p2p-messages.md](p2p-messages) §8.4；命中候选只拨号不写成员表

## 11. pluginDocs 随组织同步（p2p/plugin-org-sync.ts）

- 条目：`{ domain, collection, id, payload, meta: { vv, ts, nodeId? }, schema? }`（:7-14）
- 收集：扫 `doc:plugin:` 前缀键（键形 `doc:<domain=plugin:*>:<collection>:<id>`，:16-29），
  仅取 `payload.orgId === 目标 orgId` 且未标记同步禁用
  （`payload.__sync === false`，或 `__sync.disabled === true`，或 mode/strategy ∈ {local, none, disabled}，:31-48），
  meta 从本地 meta 键读取（须有 vv 与 ts），schema 从集合策略注册表读取
- 应用：逐条 `applyRemoteUpdate`（:126-147）
- 挂载点：org-share payload.pluginDocs（org-share-sync.ts:430）、org-pull-org 响应 pluginDocs（org-pull-sync.ts:239）

## 12. K 副本统计口径（org-share-sync.ts:107-176）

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

share 路径写入的 sync-state 其 `versions` 是外壳对象（[p2p-messages.md](p2p-messages) §18.2），
此时 `isOrganizationSyncStale(state.versions, currentVersions)` 中 local 四字段全 undefined，
比较恒 false → `coversCurrent` 恒 true → 该成员**永久计入** everSynced（绕过 30 天窗口）。
pull 路径写入的规范 versions 不受影响。

### 12.4 管理员补副本（p2p-node.ts:507-568）

keepalive 每 tick：遍历本机为 **admin** 的组织，`syncedPeers < K(=3)` 时，
向 `!isSelf && !everSynced` 且有 nodeInfo 的成员推送 org-share，**每组织每 tick 最多 2 个**。

## 13. orgSecret（组织私有 DHT 派生密钥）

> 本节起各节（orgSecret / gateways 网关 / 组织根密钥对与 orgAddress）**已实现**（见 [development_plan](development_plan)）；原「先行规格（实施计划 Phase 2–4，尚无线上实现）」标注作废。

- **生成**：组织创建时 `generate_org_secret()` = 32 随机字节 hex（64 hex 小写），
  仿 `generate_recovery_secret()`（code/core/src/org/types.rs）
- **存放**：组织记录 extra 动态键（键名 `orgSecret`），与 `recoverySecret` 同一 extra 模式（§3.1）；
  **不展示给用户**（UI 不渲染该 extra 键）
- **同步**：仅随组织同步链路（管理员推送/claim 落库后的快照广播、org-pull 拉取）在成员间流动——
  extra 非保留键经 `summary.metadata` 承载（§4.1）
- **用途**：派生组织级私有 DHT key `sha256hex(orgSecret + ":members")`
  （[p2p-messages.md](p2p-messages) §15），仅此
- **与 recoverySecret 的语义区别**：recoverySecret 派生的 token 进入半公开协议面（org-recovery
  查询，§10——任何持 token 者可向任意节点询问成员线索）；orgSecret 不进入任何面向非成员的
  协议面，仅在成员间同步链路内流动，用于计算私有 DHT key——非持密者无法计算 key、
  无法枚举组织成员（[p2p-messages.md](p2p-messages) §15）

## 14. gateways 字段（组织网关）

- `OrganizationRecord` 新增 `gateways: string[]`——rootId 列表（64 hex 小写，须为本组织成员），
  属**保留键**（不进 `summary.metadata`，§4.1）
- 管理员指定 **2–3 个**（`set_org_gateways`，code/core/src/org/service.rs），写入记录后走既有
  快照同步广播（§7/§9）扩散
- 职责：组织级私有 DHT 的 provider（[p2p-messages.md](p2p-messages) §15）、公开组织的地址记录
  发布（[p2p-messages.md](p2p-messages) §16）、未来的组织邮箱（本期不做——组织网关暂存转发
  离线消息已列入消息专项待办，见 code/app/TODO.md 消息章节）
- 网关角色是记录字段而非成员 role；role 仍仅 `admin` / `member`（§3.2）

## 15. 组织根密钥对与 orgAddress

- 组织创建时生成**组织根 Ed25519 密钥对**——与 root 身份、libp2p 节点密钥、pubsub 信封临时
  密钥均独立（第四条签名链，§19.1）；`orgId` 保持 `org_<16hex>` 不变，与 orgAddress 无派生关系
- **orgAddress = 公钥指纹（自认证地址）**：
  ```
  digest    = sha256(orgPublicKey 原始 32 字节)                        // 32 字节
  checksum  = sha256("spark:org-address:" 的 UTF-8 ‖ digest) 的前 2 字节
  orgAddress = base32(digest ‖ checksum)   // RFC 4648 字母表，小写，去 padding；34 字节 → 55 字符
  ```
  校验：base32 可解码为 34 字节 → checksum 段重算匹配 → digest 段即公钥指纹，
  与 `sha256(orgPublicKey)` 闭环比对（§16.3 第 4 步）
- `orgPublicKey` 在协议载荷中的编码同根公钥惯例：**base64（原始 32 字节，非 PEM）**（§1）
- **私钥存放**：由创建者内核本地保管——存组织记录 extra 的**加密字段**（键名与加密口径由实现期
  定案），不展示、**不进快照 metadata、不同步出本机**（§4.1 的例外）；本期单管理员持有，
  多管理员/多签共管是设计文档未决问题，不做

## 16. 组织地址记录（自认证）

### 16.1 线形

```json
{
  "orgAddress": "<§15，55 字符 base32>",
  "orgId": "org_<16hex>",
  "orgPublicKey": "<base64，原始 32 字节组织根公钥>",
  "displayName": "<可省，展示名>",
  "gateways": ["<64hex rootId>", "..."],
  "seq": 1,
  "publishedAt": 1720000000000,
  "ttl": 86400000,
  "signature": "<base64>"
}
```

- `seq`：同一根密钥下单调递增的发布序号；`publishedAt` 为毫秒
- `ttl`：毫秒，`0 < ttl ≤ 7 天`，发布方默认 24h；DHT 层记录 TTL 8h 独立，
  由网关周期重发续期（[p2p-messages.md](p2p-messages) §16）；本地缓存尊重 ttl，过期即失效

### 16.2 签名

- **待签名载荷** = 固定键序紧凑 JSON（不含 `signature`）：
  `{"orgAddress":...,"orgId":...,"orgPublicKey":...,"displayName":<缺省为 null>,"gateways":[...],"seq":...,"publishedAt":...,"ttl":...}`
  - `displayName` 缺省时载荷中序列化为 **`null`**（`?? null` 口径，同 §5.2 的 nodeInfoClaim）；
    线上记录对象缺 `displayName` 时**丢键**——验签统一经载荷构造函数归一
- 密钥：**组织根 Ed25519 私钥**（§15）；输入字节 = 载荷字符串 UTF-8；
  输出 = 64 字节签名的 **base64**

### 16.3 校验链（五步）

按序全部通过才接受，任一失败静默丢弃：

1. **结构**：字段类型/形状匹配；`gateways` 每项匹配 `^[0-9a-f]{64}$`
2. **ttl 窗口**：`ttl` 为正且不超 7 天上限；`now ≤ publishedAt + ttl`（未过期）且
   `publishedAt ≤ now + 10 min`（未来容忍与 claim/announce 同口径，§19.7）
3. **orgId 格式**：匹配 `^org_[0-9a-f]{16}$`
4. **自认证闭环**：`orgPublicKey` base64 解码恰 32 字节，且 `sha256(orgPublicKey)` ==
   orgAddress 内嵌 digest（§15 校验口径）——地址本身证明"记录主体持有对应私钥"
5. **Ed25519 验签**：§16.2 重建载荷 + `signature` + `orgPublicKey`，detached verify
   （公钥须 32 字节、签名须 64 字节）

### 16.4 发布与解析

- 承载（DHT key、gossip 信封、冲突裁决）见 [p2p-messages.md](p2p-messages) §16
- `resolve_org_address(orgAddress)`：本地缓存 → gossip 副本 → DHT；
  `search_known_orgs(keyword)`：本地缓存按 displayName/本地备注子串匹配，纯本地查询

## 17. 节点名片（手动恢复连接）

### 17.1 线形与编码

```json
{
  "type": "spark-node-card",
  "version": 1,
  "peerId": "<libp2p peerId 字符串>",
  "addresses": ["<multiaddr>", "..."],
  "timestamp": 1720000000000,
  "recoveryToken": "<可省，64 hex>",
  "signature": "<base64>"
}
```

- **名片串** = `base64url(JSON.stringify(card) 的 UTF-8)`：编码口径复用邀请码（§2.2：
  `+`→`-`、`/`→`_`、去 `=` padding，紧凑 JSON 无空格；code/core/src/org/invite.rs 的
  `URL_SAFE_NO_PAD` 模式）
- `recoveryToken` 可省，面向"帮组织恢复"场景：复用 org-recovery 的 token 公式
  `sha256hex(orgId:recoverySecret:timeBucket)`（当前桶，§10 / [p2p-messages.md](p2p-messages) §8.1）

### 17.2 签名

- **待签名载荷** = 固定键序紧凑 JSON（不含 `signature`）：
  `{"type":...,"version":...,"peerId":...,"addresses":[...],"timestamp":...,"recoveryToken":<缺省为 null>}`
  （`?? null` 口径同 §16.2；线上对象缺 `recoveryToken` 时丢键）
- 密钥：本机 **libp2p Ed25519 私钥**（同 node-announce，[p2p-messages.md](p2p-messages) §5.2）；
  输入字节 = 载荷字符串 UTF-8；输出 = 64 字节签名的 **base64**

### 17.3 校验链与导入口径

按序：

1. **结构**：base64url 可解码、JSON 合法、`type == "spark-node-card" && version == 1`、字段形状匹配
2. **新鲜度**：`|now - timestamp| ≤ 10 min`（`Math.abs` 口径，同 §5.3）
3. **验签**：从 `peerId` 提取内嵌 Ed25519 公钥（[p2p-messages.md](p2p-messages) §5.2 口径）
   detached verify；`recoveryToken` 若存在只校验形状 `^[0-9a-f]{64}$`——
   不校验有效性（接收方未必持有对应 recoverySecret）
4. **导入**：地址过滤空串后截 20 条（`MAX_ADDRESSES_PER_PEER` 口径），**一律按未验证提示**
   `remember(..., verified=false)` 入邻居池并发起连接；后续组织校验照旧走 pull/claim
   链路（§9），信任边界不变

## 18. 常量速查

| 参数 | 值 | 位置 |
|---|---|---|
| 邀请码有效期 | 24 h（未来时间不封顶） | invite.ts:27 |
| nodeInfoClaim 新鲜窗口 | ±10 min | node-info-claim.ts:14 |
| K（副本目标，含本机） | 3 | p2p/constants.ts:152 |
| 副本新鲜窗口 | 30 天 | p2p/constants.ts:161 |
| recovery timeBucket | 10 min | p2p/constants.ts:110 |
| recovery TTL / want / 触发 tick / 冷却 / 应答限流 | 2 / 8 / 3 / 10 min / 30 s | p2p/constants.ts:115-135 |
| org-share 订阅等待 / ack 等待 / 重试节奏 | 5000 ms / 1500 ms / [0,400,1000,2000,3500] ms | org-share-sync.ts:415,444,461 |
| syncId / txId / orgId / recoverySecret | 12B→24hex / 8B→16hex / 8B→"org_"+16hex / 32B→64hex | org-share-sync.ts:391、transaction-store.ts、service.ts:88-90,124 |
| org-sync-state / peer 活跃度保留期 | 90 天 / 90 天 | data-management/constants.ts:11-17 |
| keepalive 周期 | 60 s | bootstrap.ts:21 |
| orgSecret | 32B→64hex，创建时生成，extra 动态键不展示 | code/core/src/org/types.rs、§13 |
| gateways | rootId 列表，管理员指定 2–3 个，保留键 | §14 |
| orgAddress | base32(sha256(orgPublicKey)‖checksum2)，55 字符 | §15 |
| 组织地址记录 ttl / seq | 默认 24 h，上限 7 天 / 单调递增 | §16.1 |
| 节点名片新鲜窗口 / 编码 | ±10 min / base64url 无 padding | §17 |

## 19. 已知不一致与坑（Rust 对齐必读）

1. **多条签名链并存，输入构造各不相同**：
   - pubsub 信封：临时 ed25519 密钥（PEM 公钥自证），签名输入 = 信封去 signature 的 JSON，键序=插入序
     （[p2p-messages.md](p2p-messages) §3.3）
   - nodeInfoClaim：root 密钥，载荷固定键序且 `nodeInfo.peerId ?? null`（§5.2）；
     线上对象缺 peerId 时**丢键**，载荷里却是 `null`——重建载荷时必须走 `?? null` 归一
   - node-announce：libp2p 节点密钥，载荷固定键序（[p2p-messages.md](p2p-messages) §5.2）
   - 组织地址记录：**组织根密钥**（第四条链），载荷固定键序且 `displayName ?? null`（§16.2）；
     节点名片复用 node-announce 的 libp2p 密钥链，`recoveryToken ?? null`（§17.2）
2. **org-share 推送 vs org-pull 响应的 organization 线形不同**（原始记录 vs 重建快照，§4.5）；
   且原始记录路径会把四版本塌缩为 updatedAt（transactionsVersion 丢失，§4.4）
3. **org-sync-state 两种形状共存** + share 路径 stale 检查恒不 stale（首次成功后再不推送）
   + coversCurrent 恒 true（§12.3、[p2p-messages.md](p2p-messages) §18.2）。这是现状行为；
   Rust 重写需明确决策：逐 bug 对齐还是修复（修复会改变网络行为，需全链路评估）
4. **org-pull-org 的 'removed' 与'无权限'不可区分**：peer-mismatch 也会导致拉取方删除本地组织记录（§9.2）
5. **claim 只在三个条件下落库**：校验通过 + 本机是该组织 admin + 声明者是该组织成员（§5.4）；
   非 admin 节点收到 claim 静默丢弃——新成员地址只能经 admin 落库后随快照扩散
6. **事务记录不同步**：org:tx: 纯本地，快照 transactions 恒为 []，merge 不写事务键（§3.3）
7. **时间戳校验口径不统一**：claim/announce 用 `Math.abs`（未来 10 min 内可接受）；
   邀请码只查过去 24h，未来 createdAt 不设上限
8. **memberAuthStatus 的 peerId 绑定是自报值**（§9.2），不构成认证；认证依赖 claim 的签名链
9. 邀请码无签名：orgId/orgName 可被邀请人随意篡改，但成员资格校验始终在拉取侧
  （invite.ts:1-7 的设计说明）；accept 后按 invite.orgId 查本地记录判成功与否（service.ts:365-373）
10. **reconcile 反推的 targetRootId 恒为发起方自己**（org-pull-sync.ts:372/396 传入
    currentRootId）：接收侧定向校验（§7 第 2 条 targetRootId 必须等于接收方当前 rootId）
    使跨身份反推恒被静默丢弃，仅同身份多设备成立。**Rust 有意修复**：反推前先按对端
    peerId 在本地组织成员表反查目标 rootId，查不到才回退 TS 原值（同身份多设备路径
    不受影响；反查错误的最坏结果与 TS 相同——被拒，收敛仍由对端拉取兜底）
11. **removeMember / applyIncomingOrgShare 不触发 org-share 推送**（service.ts:460-498、
    org-share-sync.ts:178-252 均无 syncContext 调用）：移除经 org-pull `removed` 状态
    传播，接收方等待下次对账。推送仅发生在 addMember 与 claim 落库后（均为尽力而为，
    失败不阻断落库——TS 的"先推后落"顺序对结果无影响，Rust 拉平为落库后异步推送）

## 20. orgsync：组织数据同步协议（账号角色模型）

> 状态：**设计定稿，实现中**（分期与验收见 [组织数据同步](../design/org-data-sync) §8）。
> 上线后与 §4–§12 的 org-share/org-pull 旧链路并存一个版本，按能力探测灰度（§20.8）。

### 20.1 总览

三族信封，全部走 dm 直连——信封线形、root 身份签名、新鲜度窗口、按 from 限流
均沿用 [p2p-messages.md](p2p-messages) dm 信封规则；`from`/`to` = 成员 rootId：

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
- 插件 API 的 scope 只有 `sync`/`local` 两值（[插件数据 API](../design/plugin-data-api) §2）；
  线上记录的 `space` 字段是**内核按插件运行空间解析后的结果**（`personal`/`org`），
  插件不感知——personal 集合的记录不出现在组织协议面，本节仅 org 侧；
- 校验规则：`encrypted` 必须搭配 `accounts: "data-accounts"`（与 all-members 语义冲突，
  声明即拒绝）；其余轴取值见 §20.2 表与 [组织数据同步](../design/org-data-sync) §3。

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
  迁移映射见 [插件数据 API](../design/plugin-data-api)；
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
