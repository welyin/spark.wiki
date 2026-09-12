# 阶段四E 跨组织网关邮箱 — 评审记录

> 评审日期：2026-09-04 ｜ 评审角色：代码评审
> 被评审改动：org-mail 直连协议落地（新线级协议 §21）——信封/加密/签名
> 纯逻辑 + 网关代收存储 + 直连两 op + 内核编排 + 向量与集成测试。
> 设计依据：[org-gateway-mailbox](../architecture/p2p/org-gateway-mailbox.md) ｜
> 字节级权威：`p2p-org-mail §21`（已迁 code 仓库 docs/protocol/foundation/p2p/） ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/）

## 1. 评审范围

- 新文件：`org/mailbox.rs`（323 行，信封/验签/box）、
  `org/mailbox_store.rs`（393 行，代收存储）、`p2p/node/org_mail.rs`
  （49 行，入站）、`kernel/org_mail_ops.rs`（323 行，编排）、
  `tests/org_mail_vectors.rs`（8 例）+ `tests/org_mail.rs`（2 例）+
  `examples/gen_org_mail_vectors.rs` + `spec/vectors/org-mail.json`。
- 修改：behaviour/constants/host、node/{api,event_loop,mod,org_direct,
  swarm_events}、kernel/{mod,host/mod,org_sync/mod,org_sync/tick,p2p_ops}、
  org/mod.rs、tests/common/p2p.rs。

## 2. 检查项与结果

### 2.1 与规格 §21 逐字段一致

- 域串 `org-mail:{orgId}`、domainId = 32B 公钥 b64 标准表含 padding、
  信封字段与嵌套键序（to=orgAddress→domainId、from=domainId→
  orgAddress 可省丢键）、签名载荷固定键序（顶层 ct/from/id/nonce/to/
  ts/ttl + 缺省丢键两义杜绝）——逐条核对一致。✅
- §21.3：Ed25519→X25519 + mul_clamped 静态 DH、全零共享拒绝（H1a）、
  `boxKey = sha256(shared ‖ domain_info)` 域串逐字节一致、boxKey 全零
  双保险、AAD `{to.orgAddress}:{to.domainId}:{id}` 双侧同构、nonce 12B
  校验（解密侧长度+b64 校验齐全）。✅
- from.orgAddress 缺省语义：serde skip_serializing_if + 签名载荷丢键——
  线形与载荷同口径。✅
- 挑战：`orgmail-fetch\x00{nonce}\x00{gatewayPeerId}\x00{challengeTs}`
  载荷逐字一致；nonce 16B b64、TTL 60s、用后即焚（先取后删，任何后续
  路径不放回）；challengeTs 经签名载荷间接绑定（不吻合即验签失败）。
  自承偏差（限流先于幂等）与 §21.5 实施层注记一致。✅

### 2.2 网关代收

- deliver 管线顺序与规格一致（形状→ts 窗→签名→wrong-org→限流→幂等→
  配额→落库）；wrong-org 判定 = 地址记录验签 + gateways 含本机 + 本地
  持有且为成员，三重齐全。✅
- 配额边界（组织 1000 条/10MB、收件人 100）计数在写入前（≥即拒，上限
  含本数）；惰性清扫随读写时点；幂等同 id ok:true 不重复落库；取信即删
  = 收集+删除同 batch，失败不返回。✅
- 错误码路径（wrong-org/rate-limited/quota/invalid-*）均有向量或用例。✅

### 2.3 授权

- 投递侧不查成员资格的理由成立：网关无法验证对方组织成员表；内容真伪
  由收件人解密+验签把关（AEAD 兜底），垃圾面有界（配额+限流）。✅
- 拉取防冒名：网关签发 nonce（防预计算）+ 域身份签名（持有证明）+
  域名匹配——冒名需持有域身份私钥。✅
- 观察项（建议 1）：`orgmail:chal:` 记录写了 recipientDomainId 但取信
  侧未比对（签名已绑定收件人域身份，不可利用——防御纵深缺一层）；
  `to.domainId` 与 `to.orgAddress` 的 orgId 无绑定校验（垃圾可错投他
  组织邮箱占配额，有界）——设计层备注即可。

### 2.4 集成测试证据链

- 三节点 loopback 真走网络栈（真节点、真连接、request-response 过
  libp2p）；deliver→落箱→两轮挑战→取信即删→unbox 明文闭环 +
  nonce 重放必败 + wrong-org 拒收——证据链完整。✅

### 2.5 tick/hello 拉取节奏与风暴面

- **发现并已修（必须修 1）**：`org_mail_fetch_async` 原以**内联 await**
  挂在 tick 尾（S3 之后、阶段预算之外）——拉取链 = 组织×网关×端点×
  两轮×15s 超时，无界拖长 tick，把 PushOrg/SelfHelloNow（事件语义、
  不合并）压在串行 worker 队尾（F6 纪律回归）。→ 已修为 spawn 分离
  （与 start_p2p 的 `spawn_org_mail_fetch` 同形态；并发跨 tick 重叠有界，
  注释写明理由）。
- start_p2p 上线拉一次 + tick 节奏触发点与设计 §2.6 一致。✅

### 2.6 规范与注释

- 新文件均 ≤500 行且头注齐备（职责 + 协议章节号 + 边界）；
  `org/mailbox.rs` 的不复用 box_epoch_key 理由（域串/nonce 尺寸/AAD
  不同）写明。✅
- golden vectors 由 `gen_org_mail_vectors.rs` 自产（含自检），spec 注记
  无 TS 对侧生成器——流程一致。✅

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **tick 尾内联 await 邮箱拉取**（F6 纪律回归：无界出站网络链拖长
   tick、挤压事件语义请求）——改为 spawn 分离
   （`kernel/org_sync/tick.rs`）。

### 建议（不阻塞）

1. 挑战 nonce 记录的 recipientDomainId 字段写了未读（防御纵深缺一层，
   签名绑定使其不可利用）；`to.domainId`↔地址记录 orgId 无绑定校验
   （错投垃圾占他组织配额，有界）——设计文档备注即可。
2. fetch 的多端点循环在同一网关成功取信后 1s 限流会挡同网关其余端点的
   空轮询——无害（已取到即跳过），效率微损。
3. 真机/联调项（多网关、TTL 边界实跑）按设计分级不变。

## 4. 验证

- 定点：`org_mail`（2 例）+ `org_mail_vectors`（8 例）绿。
- 全量 `CARGO_BUILD_JOBS=2 cargo test`：**1234 passed / 0 failed**
  （与开发自报一致；评审修复为并发形态修正，未增减用例数）。

## 5. 结论

**修复后通过**（一处必须修 = tick 内联拉取的 F6 纪律回归，已修为
spawn 分离并复跑全绿）。协议面与 §21 逐字段一致；代收管线、授权模型、
集成证据链核实成立；规格实施层注记（限流先于幂等、DHT 解析挂账）与
代码一致。
