# org-join
> 来源：organization/service.ts/bootstrap.ts。

## 6. 加入流程（invite → 连接 → claim → 拉取）

1. 管理员 `addMember` 预录被邀请人 rootId（可暂无 nodeInfo），随后尽力向其已知地址推送快照；
   成员离线不视为失败（service.ts:216-309、537-571）
2. 管理员 `createOrgInvite`：payload.inviter = 本机 rootId + 当前 peerId/地址（service.ts:315-339）
3. 被邀请人 `acceptOrgInvite(code)`（service.ts:345-374；**阶段四A P2 起改
   orgsync 收敛等待**，协议守护已会签——见 [p2-org-join-claim-cosign](p2-org-join-claim-cosign)）：
   - 解码校验邀请码（§2.3）；拒绝自己发给自己的邀请码
   - 连接邀请人（`connectPeer` 失败按 TS 文案中断）
   - **P2 新编排**：本地无该组织记录时自举 stub 记录（邀请载荷的
     orgId/orgName/inviter；members = [inviter(Admin), 本人(Member，含本机
     端点)]；`updatedAt = 0` 保证与真实记录并发合并时全字段秩低——stub
     及其成员条目的 **pmeta.ts 同压 0**（零信息占位记录在任何裁决面皆输：
     F1 记录秩、pdsync ts 裁决、条目级合并秩；vv 保留，传播/合并正常））；
     立即向
     邀请人发 orgsync-hello（本机 vv 为空 ⟹ 邀请人回推全量 data，见
     [org-orgsync](org-orgsync) §20.3/§20.4），随后**有界轮询**本地
     `org:meta:<invite.orgId>`「真实到达」（`updatedAt > 0` ⟹ 已与邀请人
     版本合并，排除 stub 自命中）；到达后**成员自写条目**
     （`org:member:{orgId}:{self}`，端点全员扩散——nodeInfoClaim 通道由此
     退役，见 [org-claim](org-claim) 末注）
   - 轮询超时/非成员统一报"请确认管理员已先将你的 RootID 录入组织成员"
     （`check_join` 落库确认不变：记录存在且自己为成员才算加入成功）
   - legacy pull 编排（claim 捎带 + pull-list/pull-org）保留为开关回退
     （`set_join_via_orgsync(false)`），P3 出站停发时删除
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

## 7. 成员移除通知（`org-member-removed` dm，阶段四A P2 新增，协议守护已会签——见 [p2-org-join-claim-cosign](p2-org-join-claim-cosign)）

- 触发：admin `removeMember` 落库（whole 双写 + 成员条目墓碑）后，向被移除
  者的全部已知端点发 `org-member-removed` dm 信封；逐端点退避重试，全失败
  入 org 域 pending 队列（`org:dm:pending:`，F4 既有设施）离线补投
- body 线形：`{"orgId": "<orgId>", "targetPeerIds": ["<peerId>", ...]}`——
  `targetPeerIds` 是**发送侧补投自用的寻址快照**（被移除者出成员表后
  flush 无法从成员表反查 rootId，靠它匹配连接事件），收端不消费
- 收端校验：信封验签/定向（外层通用闸）+ 拉黑回 `blocked` + `orgId` 缺失/
  非字符串回 `invalid-body`；本地仍持记录时发送方须为装配视图中的
  **admin**（伪造通知不擦，回 `rejected`）；本地已无记录幂等通过
- 收端动作：本地擦除该组织（`org:meta` whole + 全部 `org:member:` 条目
  （值与 pmeta）+ orgq 现场）+ `OrgRemoved` 事件（data `{"orgId"}`）
- 兜底：通知丢失/无寻址时，成员条目墓碑 + whole 双写经 orgsync 收敛；
  legacy org-pull `removed` 分支（P3 前存活）同口径擦除
