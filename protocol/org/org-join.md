# org-join
> 来源：organization/service.ts/bootstrap.ts。
>
> ⚠️ 决策变更（2026-09-10）：组织与共同体已合并为统一概念（成员分个人/组织两类，加入类型由创世策略声明；副本按全副本设备计数）。本篇涉及"叶组织/共同体域"二分的规则以 [docs/product/community/model.md](../../code/docs/product/community/model.md) 修订为准，全量改写见架构任务 A53。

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
4. **组织邀请走 DM 系统消息确认流程**（信封 kind 见 `p2p-dm`（已迁 code 仓库 docs/protocol/foundation/p2p/） §19.2）：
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

## 8. 免预录凭证入册（A17，membership §4.5）：`org-join-request` 加入声明

加入申请经 **org-mail**（`p2p-org-mail`（已迁 code 仓库 docs/protocol/foundation/p2p/） §21，既有邀请流通道复用）投递到目标组织**任一成员**的信箱（收件人域身份带外获得，§21.1；零管理员在线——验证人的预先签名 + 组织准入策略声明替代管理员当场合签）；org-mail 明文载荷类型 `org-join-request`（append-only：新载荷类型，旧端不解析即忽略，不破坏既有类型）。

### 8.1 加入声明线形（即 org-mail 明文载荷本体）

```json
{
  "joinV": 1,
  "type": "org-join-request",
  "orgId": "org_<目标组织>",
  "applicant": { "identity": "<64hex rootId>", "publicKey": "<b64 32B 根公钥>" },
  "accessKey": { "publicKey": "<b64>", "bindSig": "<b64>", "rootPubkey": "<b64>" },
  "credential": { "…": "credential §2 线形" },
  "nodeInfo": { "deviceUid": "…", "peerId": "…", "addresses": [] },
  "declaredAt": 1720000000000,
  "sig": "<b64 64B>"
}
```

| 字段 | 约束 |
| --- | --- |
| `joinV` / `type` | 恒 1 / 恒 `org-join-request` |
| `orgId` | 目标组织（双形态） |
| `applicant` | 申请人根身份；`identity == sha256hex(publicKey)`（总约自包含绑定） |
| `accessKey` | 申请人自发布的 `org-access:{orgId}` 域身份（A16 线形）——合入侧验绑两步同 `verify_access_key_binding`（`sha256hex(rootPubkey) == applicant.identity` 锚定 + 绑定签名验签）；入册条目直接携带，org_user_id 免二次发布 |
| `credential` | 免预录路径必携；预录-认领路径缺省 `null` |
| `nodeInfo` | 可省（缺省 `null`）：申请人自报端点，供受理节点回传名册/后续寻址 |
| `declaredAt` | 声明时刻（Unix 毫秒），±10 min 新鲜度门槛（总约） |
| `sig` | 申请人根私钥对 `canonical(剔除 sig 的全部字段)` 的签名——证明控制 applicant 身份（防冒名认领/冒名入册） |

### 8.2 合入侧双路径验证（`adjudicate_join_request`，fail-closed）

结构校验 → 声明签名 → 新鲜度 → accessKey 验绑，随后按名册状态分派——**预录-认领与免预录两条路径合入同一验证函数**：

1. **预录-认领**：名册已有 applicant 条目（管理员预录）→ 直接受理（认领授权来自预录本身；附带的 credential 不消费）；
2. **免预录**：无预录条目 → `credential` 必携且 `holder == applicant`（kind person，identity/publicKey 逐字匹配——⚠️ holder 限 person 是旧二分口径；2026-09-10 决策后成员类型门槛由创世策略声明，组织申请人路径待 A53 改写）→ 现行（`effectiveAt ≤ now`）准入策略（policy §9）存在且某条规则匹配（`credType == credential.credType` 且 `issuerTrust == credential.subjectDomain`）→ credential §6 第 1–5 步验证链（结构 → credId 复算 → 验签 → 签发者在 issuerTrust 域信任声明内（按 issuedAt 时刻信任集，既往不咎）→ 注销检查（头承诺 + 全量链复算））。信任声明 / 注销快照本地缺失即失败（fail-closed，与 read-gate 同口径）。

受理后入册（`accept_join_request`）：认领 = 预录条目补 accessKey（写一次）/nodeInfo（端点集 upsert）；免预录 = 新增成员条目（role member、addedBy = applicant 自录、成员种类硬规则同 addMember——⚠️ 该硬规则的"域类型 × kind"二分已于 2026-09-10 决策废止，改为校验创世策略声明的成员类型门槛，待 A53 改写——、事务审计携带 credId），whole + per-member 条目双写（org:meta 原子段原语，F8）。任何一步失败拒收不落库。处理节点须为目标组织**成员**（其名册写入须经 orgsync「from ∈ 成员表 ∩ 复制组」前置才能扩散）；入册结果经 orgsync 全员收敛，多节点并发处理同一申请按既有合并规则收敛（幂等）。
