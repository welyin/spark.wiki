# org-known-issues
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
     （`p2p-netstack`（已迁 code 仓库 docs/protocol/foundation/p2p/） §3.3）
   - nodeInfoClaim：root 密钥，载荷固定键序且 `nodeInfo.peerId ?? null`（§5.2）；
     线上对象缺 peerId 时**丢键**，载荷里却是 `null`——重建载荷时必须走 `?? null` 归一
   - node-announce：libp2p 节点密钥，载荷固定键序（`p2p-node-announce`（已迁 code 仓库 docs/protocol/foundation/p2p/） §5.2）
   - 组织地址记录：**组织根密钥**（第四条链），载荷固定键序且 `displayName ?? null`（§16.2）；
     节点名片复用 node-announce 的 libp2p 密钥链，`recoveryToken ?? null`（§17.2）
2. **org-share 推送 vs org-pull 响应的 organization 线形不同**（原始记录 vs 重建快照，§4.5）；
   且原始记录路径会把四版本塌缩为 updatedAt（transactionsVersion 丢失，§4.4）
3. **org-sync-state 两种形状共存** + share 路径 stale 检查恒不 stale（首次成功后再不推送）
   + coversCurrent 恒 true（§12.3、[p2p-known-issues](p2p-known-issues) §18.2）。这是现状行为；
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
