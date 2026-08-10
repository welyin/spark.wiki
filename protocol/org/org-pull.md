# org-pull
> 来源：org-pull-sync.ts。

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
