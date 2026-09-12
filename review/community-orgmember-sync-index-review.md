# 共同体模型 C3/C4/C10（orgmember + 复制面 + indexer）— 评审记录

> 评审日期：2026-09-05 ｜ 评审角色：代码评审（只读）
> 被评审改动：共同体模型变更集的「组织作为成员 + 复制面 + indexer」区域——
> C3（`org/types/member.rs`、org-genesis 实现/签名包验证/DAG 成环检查）、
> C4（`core/sync/affairsync` + `core/p2p` 元数据面）、C10（`core/src/index/`、
> `spark-affair-meta`）；另核验 C7 交接约束（crypto_box 机械层 / org-mail /
> M3 epoch 复用面）。
> 规格：[org-genesis](../protocol/community/org-genesis)、
> [org-signature](../protocol/community/org-signature)、
> `affair-sync`（已迁 code 仓库 docs/protocol/community/）、
> `affair-metadata`（已迁 code 仓库 docs/protocol/community/） ｜
> 设计：[community-affairs](../architecture/community-affairs) §4/§6/§9 ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/）

## 1. 评审范围

- C3：`core/src/org/types/member.rs`（MemberKind/OrgBinding）、
  `core/src/org/genesis.rs`（创世记录/orgId/policyHash 链/域身份派生/
  member-kind 矩阵/纯逻辑 DFS 成环检查）、`core/src/org/sigset.rs`
  （五步验证链 + legacy 降级标注）、`core/src/org/service/community.rs`
  （validate_org_join 存储接线）。
- C4：`core/src/sync/affairsync/`（follow/envelope/collect/apply/drain/
  dir/inbound/keys 八文件）、`core/src/p2p` 元数据面（gossip 入站校验、
  `/spark/affairmeta/1.0.0`、dm 限流豁免）。
- C10：`core/src/index/`（announce/staging/local_index/match/health/log/
  query）、kernel 门面 `core/src/kernel/index_ops.rs`。
- C7 交接：`core/src/sync/orgsync/access.rs`、`core/src/epoch/mod.rs`（M3）、
  `core/src/org/mailbox.rs`（org-mail）。

## 2. 规格一致性（逐条对照）

### 2.1 C3（org-genesis / org-signature）

- 创世记录线形 11 字段与 §1 逐一对齐（genesisV 恒 1、sig 恒末位、
  签名载荷 = canonical 剔除 sig，`genesis.rs:119-125`）；policyHash₀ =
  创世哈希 = orgId 哈希段（`:129-138`），测试 `genesis_id_self_certifying`
  断言三段相等。✅
- 分量签名载荷固定 8 键（sigSetV/orgId/subject/policyHash/memberSetHash/
  anchorRoot/anchorTs/signedAt，`sigset.rs:90-101`）与 §2.1 逐键一致；
  名册承诺只含 identity/role 两键、按 identity 字典序（`:105-112`）与
  §3 一致。✅
- 五步链按序全过才接受（`verify_detailed`，`:136-143`）；legacy 降级标注
  `degraded: "legacy-orgId"` 逐字稳定（`:24`），trait 口径下降级证明同样
  通过、信任裁决归消费方（`:317-323`）与 §5.1 一致。✅
- m-of-n 不可执行策略（m>n 或 n>在册 admin 数）拒收（`:304-311`）与 §4
  一致。✅
- 成环检查口径 = 目标域可达祖先集（含自身）含待加入组织（`genesis.rs:
  308-332`）；`community.rs` 图取公开 `orgBinding.orgId` 反查、未公开绑定
  不进图（`:56-79`）与 §3.3 一致；addMember 路径强制 kind=person
  （`members.rs:151-153`）落实「叶域只接受个人」。✅
- **互绑（C1）实现侧缺校验**，见 §3 发现 2。

### 2.2 C4（affair-sync）

- 三信封 body 线形与 §3 逐字段一致；golden vectors 逐字节
  （`community_affair_sync_vectors` 4 用例全绿）。✅
- key 白名单红线：创世键或 `affair:op:{affairId}:` 前缀，违例整批拒收
  （`apply.rs:90-94`），与 §3.3 一致；簿记键前缀 `affairsync:` 与 affair
  数据键分域（`keys.rs` 头注）。✅
- 入站应用分链：创世 `verify_genesis` 全链（载荷一致性幂等去重/冲突拒收），
  操作 `verify_op` + opHash 复算 + §11 主持人门槛 + 因果见证未知暂存
  （`apply.rs:240-274`），与 §4 一致；落库 = 本体 + pmeta（远端原样）+
  逐条存证锚定（domain `affair:{affairId}`，ops/genesis 两 collection）+
  头维护，与 §4 一致。✅
- diff 四态裁决、未关注静默丢弃、heads 不参与裁决（`inbound.rs`，规格 §7
  注记已登记该口径）。✅
- **本地起源暂存 drain 缺陷**，见 §3 发现 1；**信封 p2p 调度未挂**，见 §3
  发现 10。

### 2.3 C10（affair-metadata）

- 公告线形解析校验与 §3/§5 对齐（metaV=1、title 1..=120、summary ≤1024、
  tags ≤16×≤32 UTF-16、contents ≤8、单条 ≤4KB、`bad-meta-announce` 稳定
  reason，`announce.rs:87-184`）；region 缺席时从 tags 派生（`:130-135`，
  注释说清为什么——否则合法公告漏命中 region 过滤）。✅
- 暂存区裁决 `(metaSeq, updatedAt)` 字典序 + verified 不被 unverified
  覆盖，复用 affair::arbitrate_meta 纯函数（`staging.rs:56-97`）；体积
  卫生 100k、最旧未验证先淘汰、verified 不淘汰（`:119-145`）。裁决矩阵
  向量（metaArbitrate 组）消费测试全绿。✅
- 验证分层三态（verified / unverified 留存 / 矛盾丢弃告警，`query.rs:
  239-261`；host 回调对 ConflictDropped 发 Warning 事件，`kernel/host/
  mod.rs:400-408`）与 §4 一致。✅
- 查询信封：kind 扩展位、query 1–64、limit 缺省/非正→20、硬上限 50 在
  match 层截断、tags ≤16×≤32 UTF-16、请求帧 ≤4KB、逐请求方限流 5s
  （`constants.rs:82`）、错误 reason 稳定（indexer-disabled/bad-query/
  rate-limited）——逐一落实。loopback 与 p2p 应答共用 parse_search/
  run_search（`index_ops.rs:66-77`、`host/mod.rs:426-442`），与 §8
  「本地直查」一致。✅
- **响应帧 4KB 未执行**，见 §3 发现 3；**淘汰不带索引**，见 §3 发现 4。

## 3. 发现问题与处置

### 必须修

1. **本地起源暂存条目在 drain 时被静默删除**（正确性，fail-closed 方向
   反了）——`sync/affairsync/drain.rs:128` `resolve_meta` 首行
   `staged_value.get("meta")?` 把「meta 键缺失」经 `?` 直接短路为 None，
   函数注释承诺的「本地起源现生成 meta（走 local_node_id 兜底）」分支
   **不可达**。后果链：`apply_one_local` 对 Pending 条目录
   `{"entry": …}`（无 meta，`apply.rs:429`）→ 因果补齐后 drain 判
   Accept（`drain.rs:70-71`）→ resolve_meta 返 None → `drop_staged`
   删除暂存（`drain.rs:72-76`）且 summary 无计数——**有效本地操作恰在
   可入集时刻被丢**。远端暂存不受影响（stage 时必携 meta）。修复：
   `get("meta")` 改为不短路的 match，缺失/解析失败时落 local_node_id
   兜底分支。测试缺口同因：现有 drain 用例（`tests.rs:218`）只走远端
   暂存路径，兜底分支零覆盖——补一个「本地 op 指向未知 prev → 暂存 →
   prev 到达 → drain 接受」用例即可同时钉住修复。

### 应当修

2. **创世互绑（C1）无校验函数**：`verify_genesis_signature`
   （`genesis.rs:141-146`）只验签，不校验 `orgAddress == §15 公式对
   rootPublicKey 的派生值`；签名链第 2 步自认证闭环（`sigset.rs:208-218`）
   因而不对地址绑定背书——组织可签发 orgAddress 与根公钥不匹配的创世
   记录且全链通过。org:genesis:/org:policy: 键目前全仓无写入方、出生
   路径未接线（create.rs 仍产 legacy orgId）属 C3 未完事项，但互绑复算
   应随纯逻辑层一并落地（向量侧 orgGenesis 组已含互绑复算登记，实现侧
   缺函数）。
3. **响应帧 4KB 上限未执行**（affair-metadata §8「请求帧/响应帧体积 ≤
   4 KB」）：请求侧有 QUERY_MAX_BYTES 门控，响应侧
   `build_affair_meta_response`（`p2p/direct/affair_meta.rs:37`）与
   `query.rs::build_result` 均无体积检查——run_search 最多 50 条 ×
   （title≤120 + summary≤1024 UTF-16 + health）可轻松超出 4KB 上帧。
   建议应答侧超限时截断结果条数（截断后仍满足确定性：任何节点同样
   截断）或回 bad-query 家族错误，并把口径回写规格。
4. **暂存区淘汰不连带索引**：`evict_to_cap`（`staging.rs:119-145`）只删
   `affmeta:seen:` 条目，对应 `affmeta:idx:` 索引条目（查询服务的唯一
   事实来源，`local_index.rs` 头注）保留——被汰公告仍可被查，索引面
   无上限，§5 体积卫生在服务端形同虚设。建议淘汰时同删索引条目（或
   规格明示两域独立、索引即全量副本不受 100k 约束——按 §1「indexer
   订阅即全量副本」的语义后者也成立，但需在规格写清）。

### 建议（不阻塞）

5. org-signature §6 登记 `rosterCommit` 组「已产出」，但
   `community.json` 无该组、亦无消费测试/生成器。memberSetHash 实际经
   orgSigSet.\* 组（分量载荷逐字节 + tamper 用例）间接钉住——建议规格行
   改注「经 orgSigSet 组间接覆盖」或补组，消除登记与实物的偏差。
6. `index::staging::mark_verified`（`staging.rs:100-114`）全仓无调用方：
   verified 状态刷新实际走 ingest_announcement 重放路径。建议删除或
   接线（若留给「日志副本补齐后复核」的未来入口，注释写明）。
7. affair-metadata §6 已登记 `spark-affair-meta` 同时承载 `type:
   'org-card'` 信封，但 gossip 入站只认 affair-meta（`gossip.rs:250`
   其余类型静默 return）。C11 未落地可接受，建议入站对 org-card 至少
   留 debug 计数，或规格补一句「未挂收录面前静默丢弃」。
8. `apply.rs:442-443` 同一注释行重复两遍（编辑残留）；规范 §2.3。
9. `org_address/record.rs:164` 枚举注释仍写「orgId 非 org_<16hex>」——
   实现自 org-genesis §2.1 起双形态（`:219` 走 is_valid_org_id），注释
   过期。
10. C4 事务复制信封的 p2p 调度未接线：dm 限流豁免已注册
    （`dm.rs:84-86`），但内核无 affairsync-\* 入站分发、无出站反熵触发
    （follower_hints 仅测试引用），当前反熵链路由 `core/tests/affair_
    sync.rs` 测试宿主驱动。规格 affair-sync 头部声明的落地范围
    （core/sync/affairsync + core/p2p 元数据面）与实现相符，建议规格或
    TODO 明示「信封调度归后续波次」，避免读规格的人误以为复制面已可
    在真网运转。

## 4. C7 交接约束核验

- **crypto_box 机械层完整保留**：`sync/orgsync/access.rs` 保留
  Ed25519↔X25519 两转换原语 + DH 一致性测试（sk/pk 两侧转换后共享密钥
  相等、非法点返 None 不 panic）。orgkey 密钥表/orgkey-deliver/org:acl/
  readers 过滤全仓零残留（生产代码）。✅
- **M3 epoch 复用面未受影响**：`epoch/mod.rs:31` re-export 两原语，
  ikey 包裹三处调用（`:644/:804/:906`）+ epoch_vectors/kernel_epoch 测试
  套件未动。✅
- **org-mail 未受影响**：`mailbox.rs:156-159` 经 access 原语做域身份 DH；
  `org_mail.rs`（deliver/fetch roundtrip + 跨组织拒收）本轮回归绿。✅

## 5. 测试覆盖与验证

- 本轮实跑：`community_affair_vectors`（8，含 metaArbitrate/metaBasisVerify
  消费）、`community_orgmember_vectors`（3，cycleCheck/memberKindEnforce/
  legacyDegraded）、`affair_sync`（2，双节点 loopback + gossip 公告
  loopback）、`community_affair_sync_vectors`（4，三信封逐字节 + 白名单）、
  `org_mail`（2）、lib 相关模块单测（sync::affairsync / index:: /
  org::genesis / org::sigset / orgsync::access，57 用例）——**全绿，0 failed**。
- 向量登记核对：`community.json` 含 org-genesis §7 五组、org-signature §6
  四组（rosterCommit 除外，见发现 5）、affair-metadata §8 三组、
  affair-sync §9 affairSync 组。
- **遗漏覆盖清单**：
  1. 本地起源暂存条目 drain（resolve_meta 兜底分支）——零覆盖，正是
     发现 1 的盲区；
  2. affairsync 信封的 p2p 出入站调度与出站反熵触发——无 e2e（仅存
     测试宿主级 loopback）；
  3. indexer 应答错误路径（rate-limited/indexer-disabled/bad-query）有
     帧级测试，无 p2p 全链用例；
  4. 创世出生路径（org:genesis: 写入、domainType 与创世一致性校验）
     无实现亦无测试（C3 未完事项）；
  5. org-card 收录面无测试（C11 前置，随 C11 补）。

## 6. 结论

**有条件通过**：发现 1（本地暂存 drain 静默丢数据）为阻断项，修复 +
 补用例后通过；发现 2–4（互绑校验、响应帧 4KB、淘汰连带索引）应当修，
  可排入下一批次不阻塞本区合入；建议 5–10 不阻塞。

C3 纯逻辑与规格逐条吻合（线形/哈希/签名链/降级标注/成环口径），分层
纪律干净（org/affairsync/index 全部 now_ms 注入、不碰网络）；C4 安全
边界正确（白名单整批拒收 + 逐条验签链 + 关注门槛，攻陷关注者无法注入）；
C10 确定性口径扎实（乱序输入同输出用例 + loopback/p2p 同函数）。C7 交接
三项（机械层/M3/org-mail）核验通过。
