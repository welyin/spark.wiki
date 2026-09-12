# p2p-org-sync

> ⚠️ 已退役：org-share 平面已随 C8/P4 整体删除（见 code core/src/kernel/org_sync/mod.rs），本文为历史协议档案。

## 9. 直连协议 `/spark/org-share/1.0.0`（org-share-sync.ts / org-pull-sync.ts）

同一协议承载三类请求（按 `type` 分派，org-share-sync.ts:281-290）。

### 9.1 org-share（推送组织快照）

- 请求：`{"type":"org-share","payload":<§3.5 的 org-share payload>}`
- 成功响应：`{"ok":true,"syncId":...,"orgId":...,"receiverRootId":...}`
- 失败响应：`{"ok":false,"reason":<string>}`（含 'empty or invalid json' / 'invalid type' / 'not accepted' / 异常文本）
- 响应侧读超时 4000ms；接收语义（targetRootId 匹配、成员包含校验、合并落库）见 [org-sync](org-sync) §8
- 请求侧 `tryDirectOrgShare`（org-share-sync.ts:320-382）：逐个拨号目标地址（buildDialTargets），
  读响应超时 4000ms；`ok && syncId 匹配` 即视为送达（等价于收到 ack），随后写 org-sync-state（§11）

### 9.2 org-pull-list（列出对请求方可见的组织）

- 请求（org-pull-sync.ts:26-33）：
  ```json
  {"type":"org-pull-list","payload":{"requesterRootId":"<64hex>","requesterPeerId":"<可省>","nodeInfoClaim":<可省>}}
  ```
- 响应：`{"ok":bool,"type":"org-pull-list-response","organizations":[{"orgId":string,"sync":<versions>}],"reason"?:string}`
  - 缺 requesterRootId → `ok:false, reason:"missing-requester-root"`
  - 仅列出通过成员校验的组织（见 [org-sync](org-sync) §9.2），`sync` 为该组织 `record.sync.versions`
- **nodeInfoClaim 处理顺序**（org-pull-sync.ts:162-198）：先判定 requesterRootId 是否为本地任一组织成员，
  是才处理 claim（claim 可能 bump 版本），处理后**重新读取全部组织记录**再生成响应列表。
  **阶段四A P2 起 claim 应用面退役**（见 [org-claim](../org/org-claim) 末注）：收端不再验签落库/
  bump 版本，payload 的 claim 字段仅继续供自设备请求验明（`is_authenticated_self_request`，
  读验签不落库）；请求侧默认不再捎带（legacy join 回退开关路径除外）

### 9.3 org-pull-org（拉取单个组织）

- 请求：`{"type":"org-pull-org","payload":{"requesterRootId":...,"requesterPeerId"?:...,"orgId":...}}`
- 响应：`{"ok":bool,"type":"org-pull-org-response","orgId":...,"status"?:'member'|'removed',"organization"?:<快照>,"pluginDocs"?:[...],"reason"?:string}`
  - 组织不存在 → `ok:true, status:'removed', reason:'org-not-found'`
  - 成员校验失败 → `ok:true, status:'removed', reason:'not-member'|'peer-mismatch'`（**与真删除不可区分**，见 [org-sync](org-sync) §9.4）
  - 成功 → `status:'member'` + `normalizeIncomingSnapshot(record)` 重建的快照 + pluginDocs
- 请求侧读响应超时 4000ms，逐个地址尝试直到拿到可解析响应（org-pull-sync.ts:243-272）


## 11. org-sync-state 记账（org-share-sync.ts:31-34、63-86）

- 存储键 `p2p:org-sync-state:<peerId>:<orgId>`（constants.ts:146），值 JSON：
  `{ "versions": {summaryVersion,membersVersion,memberDetailsVersion,transactionsVersion}, "lastSyncedAt": ms }`
- 写入时机：
  1. org-share 直连送达确认后（org-share-sync.ts:439）
  2. org-share pubsub 收到 ack 后（org-share-sync.ts:464）
  3. org-pull 成功拉取某组织后（org-pull-sync.ts:279-296，经 onSyncState 回调）
- 到期清理：lastSyncedAt 超 90 天删除（data-management/constants.ts:17、cleanup.ts:80-92）
- ⚠️ **形状污染（已知不一致，详见 §18.2）**：路径 1/2 写入的 `versions` 实际是
  `{versions, sections, lastSyncedAt}` 外壳对象，路径 3 写入的才是规范 versions；两种形状共存于同一键前缀下
