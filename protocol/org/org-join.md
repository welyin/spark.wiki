# org-join
> 来源：organization/service.ts/bootstrap.ts。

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
4. **组织邀请走 DM 系统消息确认流程**（信封 kind 见 [p2p-dm](p2p-dm) §19.2）：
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
