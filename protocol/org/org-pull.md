# org-pull
> 来源：org-pull-sync.ts。

> **出站已停发（阶段四A P3，2026-09，协议守护已会签——见
> [p3-legacy-outbound-retirement-cosign](p3-legacy-outbound-retirement-cosign)）**：`org-pull-list`/
> `org-pull-org` 的**主动发起**（keepalive 对账、手动 sync-now、join 主通道）
> 全部退役——组织对账/扩散由 orgsync 反熵承接（[org-orgsync](org-orgsync)），
> sync-now 改触发 orgsync-hello，join 走 stub 自举 + 收敛等待
> （[org-join](org-join) §6）。~~**入站响应面保留**（旧端/legacy join 回退
> 开关路径仍可能呼入，本文 §9.2 校验规则不变），P4 统一清除~~——
> **已退役（C8/P4）**：入站响应面已随 legacy org-share/org-pull 平面
> 统一清除从实现删除（org/pull.rs 等已删），本文整体转为历史协议档案。
> 回滚 = 版本回退（未发版 flag-day，无混跑窗口）。

## 9. org-pull 拉取/对账流程（org-pull-sync.ts:298-467）

> 以下为**已停发出站**的历史线形（原保留在案供 P4 前回溯与旧端互读；
> C8/P4 起入站面亦已删除，本节为历史协议档案）。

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
- ⚠️ requesterPeerId 是请求方自报值，无密码学绑定；防伪曾依赖 claim 链路
  （§5.4）——**阶段四A P2 起 claim 退役**（见 [org-claim](org-claim) 末注）：
  pull-list/pull-org 不再捎带 claim，收端不再落库回填；自设备请求验明
  （`is_authenticated_self_request`）仍读 claim 验签（legacy join 回退开关
  路径会继续携带）
- org-pull-org 对校验失败统一回 `ok:true, status:'removed'`——与"组织真被删除"**不可区分**，
  拉取方据此删除本地记录（peerId 漂移且对端端点未先行收敛时会自我剔除；
  P2 起端点收敛走成员自写条目 + orgsync，本缓解语义不变）
