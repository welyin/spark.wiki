# org-claim
> 来源：organization/node-info-claim.ts。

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

> **O2b 端点化（2026-08-10）**：落库键从 peerId 维度改为 deviceUid 维度——
> claim 落库时按 deviceUid 聚合进成员端点集，同 uid 陈旧 peerId 墓碑化替换；
> 签名载荷维持 peerId 维度不变（deviceUid 不入签名：声明者仅能伪造自身 uid，
> 属自伤）。聚合规则见 [org-orgsync](org-orgsync) §20.8.1。

> **已退役（阶段四A P2，2026-09，协议守护已会签——见
> [p2-org-join-claim-cosign](p2-org-join-claim-cosign)）**：nodeInfoClaim 的
> **应用面**整体退役——pull-list/pull-org 不再捎带 claim，收端不再验签落库
> （§5.4 停用）。端点扩散的取代通道 = 成员自写 `org:member:{orgId}:{self}`
> 条目（orgsync org:structure@v1 键域全员流动，见 [org-orgsync](org-orgsync)
> §20.2.3）。claim 线形与验签规则保留在案：~~legacy join 回退开关
> （`set_join_via_orgsync(false)`）与自设备 pull 请求验明
> （`is_authenticated_self_request`，读验签不落库）仍引用；P4 入站清除时
> 随 legacy 平面一并删除~~——**已删除（C8/P4）**：回退开关与自设备验明
> 路径已随 legacy 平面入站统一清除一并删除（org/claim.rs 等已删），
> 本文 claim 线形与验签规则为历史协议档案。
