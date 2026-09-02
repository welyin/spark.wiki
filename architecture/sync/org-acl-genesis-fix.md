# 成员侧声明 declaredBy 与 acl 创世锚冲突修复设计（F2）

> 状态：**已实施**（2026-09 立项并落地，1173 测试全绿；F3 残余两项裁决
> 见 §7，亦已实施）。
>
> 来源：O2 联调验收 [testing/org-o2-acceptance](../../testing/org-o2-acceptance) §3 F2——
> 实测：成员本地声明（declaredBy=自己）后，owner 的创世 acl 在成员侧恒
> `acl-genesis-signer-not-declared-by` 被拒 → orgkey-deliver 验签不过 →
> encrypted 集合的普通成员读者拿不到密钥。场景以「临时晋升 B 进复制组拉取
> 声明再降级」绕过。

## 1. 问题精确描述

### 1.1 三方关系现状（文件:行号）

- **声明传播**：`org:coll:` 声明记录随**所属集合自身**流量传播
  （`sync/orgsync/collect.rs:45–54` 折叠、:168–197 增量 sys_keys），而 hello
  按「收件人 ∈ 该集合复制组」逐集合裁剪
  （`kernel/org_sync/orgsync_hello.rs:103–107`）——**data-accounts 集合的
  声明普通成员永远收不到**。这与 [org-data-sync §3](org-data-sync) 的既定
  设计相违（「org scope 的集合声明本身作为 `all-members` 系统数据全员
  同步（声明先行）」）——实现漂移；
- **declaredBy 归属**：kernel 侧强制钉死为调用方 rootId
  （`kernel/data_ops.rs:68–72`、`plugin/host_env.rs:731–739`，F10 防伪造）；
  成员的插件在本地跑 → 本地声明 declaredBy=成员自己；`declare()` 幂等
  规则（`plugindata/mod.rs:527–543`）同策略返回 existing → 本地自封的
  declaredBy **永久固化**，即便真声明者的记录后到达也不让位；
- **创世 acl 信任锚**：`apply_acl_record_verified`
  （`kernel/inbound_dm/orgsync.rs:589–603`）要求创世签名方 == 收端本地
  声明的 declaredBy（:600 `declared_by.as_deref() != Some(from)` →
  `acl-genesis-signer-not-declared-by`）。成员本地 declaredBy=自己 ≠
  owner → 恒拒；acl 不到 → orgkey-deliver 的 owners 校验
  （`kernel/inbound_dm/orgkey.rs:93–115`）过不了 → 密钥拿不到。

### 1.2 正确关系（本方案恢复的语义）

1. **声明是全员可见的组织元数据**（同 acl 的审计面定位，org-data-sync
   §7 红线 6）——传播范围与数据面（accounts 轴）解耦；
2. **declaredBy 全局唯一收敛**——全组织收敛到同一份声明记录，
   declaredBy = 收敛胜者（唯一声明者身份），而非「各端各认」；
3. **创世锚钉在收敛后的声明上**——签名方 == 本地收敛声明的 declaredBy。
   锚规则本身不变，变的是「声明必须先收敛」这个前提的实现。

## 2. 修复设计

### 2.1 P1：声明记录全员同步（并入 org:structure@v1 键域）

org:structure 已承载 `org:acl:`（R3，builtin.rs:86–89），声明同性质并入：

- `sync/orgsync/builtin.rs`：org:structure 的 `data_prefixes` 增加
  `org:coll:{orgId}:` 前缀——声明随 all-members 集合的折叠/增量/墓碑
  自动覆盖全员，hello 裁剪不再影响声明可达性；
- `sync/orgsync/collect.rs`：移除声明记录随所属集合流量的 per-collection
  携带（sys_keys 中 decl 项），避免双通道重复折叠（acl 项维持现状——
  acl 已在 org:structure，collect.rs:47/:172 的 acl 项实为冗余携带，
  一并清理或保留幂等均可，实施时取清理）；
- `kernel/inbound_dm/orgsync.rs` B3 白名单（:391–410）：org:structure
  集合流量放行 `org:coll:{orgId}:` 键（现状只放行本集合精确 decl 前缀）。

效果：任何成员（含纯 orgq 查询端）经 org:structure 反熵即收讫全部
声明——声明先行对成员侧同样成立。

### 2.2 P2：声明的确定性收敛（替代「保留先见者」）

现状规格（org-orgsync §20.2.1）：内容不同的同 name@version 声明
「保留先见者」——依赖到达顺序，不收敛（B 先本地声明即永久固化）。

改为**确定性收敛**（规格修订，需协议守护确认）：

- **策略一致、declaredBy/declaredAt 不同**（同集合被多端重复声明的
  正常情形）：按 `(declaredAt, declaredBy)` 字典序**小者**胜——全序
  与方向/到达顺序无关，各端收敛到同一记录；后到的败方记录**原位
  替换**本地声明（值+pmeta 以胜者远端 meta 落库，不 bump 本机分量，
  无回声）；
- **策略冲突**（scope/accounts/merge 等真实分歧）：维持「保留先见者 +
  冲突日志」不变——策略分歧是部署错误，不自动调和；
- 本地 `declare()` 幂等路径（plugindata/mod.rs:527–543）不变：existing
  可能是收敛后的他人声明，照常返回——插件无感知；
- declaredAt 由声明者自报、可被回拨：败者替换只发生在**同策略**前提
  下，攻击者回拨时钟能抢到的是「declaredBy 归属」，而 declaredBy 受
  F10 钉死只能是自己——即「把自己变成锚」。该风险与「第一个真实声明者
  即锚」的现状同构（抢先声明今天就能做到），不新增威胁面；如需进一步
  收紧可改按 `declaredBy` 字典序（时钟无关），列为评审决策点。

### 2.3 P3：创世锚不变 + 到达顺序自愈

- 创世规则不动：签名方 == 本地收敛声明的 declaredBy；本地无声明 →
  拒绝（现状口径）；
- **顺序自愈**：acl 与声明同走 org:structure 集合，但批内/批间无顺序
  保证——acl 先于声明到达时创世校验失败、整批拒收；因 vv 仍领先，
  对端下一轮 hello→need→data 会重推，声明到位后再到即收（幂等）。
  无需新增暂存队列；
- 与 F3（orgkey-deliver 抢跑 acl，验收记录 §3 F3）的关系：F3 是
  「acl 已到但 deliver 先跑」的反向时序；其 pending 重投接线**已落地**
  （2026-09，hello 触发重投，测试全绿），残余形态（收端因 acl/accessKey
  未同步而静默丢弃、发端无 pending 可重投）的裁决见本文 §7。

### 2.4 协议与兼容性

- **线形零变化**：信封/记录形状不动；变化 = org:structure 键域扩大 +
  声明合入规则 + 白名单放行；
- **规格修订**（需协议守护确认并落笔）：
  - §20.2.3 内建集合表：org:structure 键域增加 `org:coll:{orgId}:`；
  - §20.2.1：声明冲突规则「保留先见者」→ 本文 §2.2 的确定性收敛；
  - §20.3 发送面裁剪：注明声明不经集合裁剪（随 org:structure 全员）；
- **新旧混跑（主要风险）**：旧端 org:structure 白名单不含
  `org:coll:`（除本集合 decl 精确前缀），收到携带声明的 org:structure
  批次**整批拒收**（B3），且折叠口径不同 → 持续 diff 重推。因 O1–O4
  均未发版（无公网存量节点），采**构建级统一切换**（flag day）；
  若未来需灰度，加 hello 能力位做发送面裁剪（声明只发给支持端）——
  列为可后续项，本次不做。

## 3. 改动文件清单（预估）

| 文件 | 改动 | 分级 |
| --- | --- | --- |
| `code/core/src/sync/orgsync/builtin.rs` | org:structure data_prefixes 增 `org:coll:{orgId}:` | **必须** |
| `code/core/src/sync/orgsync/collect.rs` | 移除 per-collection 声明携带（及冗余 acl 项清理） | **必须** |
| `code/core/src/kernel/inbound_dm/orgsync.rs` | B3 白名单放行 org:structure 流量的 org:coll: 键；声明合入走确定性收敛（§2.2，声明键分流，不复用整值 LWW） | **必须** |
| `code/core/src/plugindata/mod.rs` | 如需：声明败方原位替换的 helper（值+pmeta 替换、无本地 bump）；`declare()` 幂等路径不变 | **必须** |
| `wiki/protocol/org/org-orgsync.md` | §20.2.1/§20.2.3/§20.3 三处修订（§2.4） | **本次一并**（协议守护） |
| `code/core/tests/kernel_orgsync_inbound/` | 声明全员可达 + 收敛规则 + 创世 acl 接受用例 | **必须** |
| `kernel/inbound_dm/orgkey.rs` / host 层 | F3 pending 重投接线（resend 原语已备） | 建议同批（既有挂账） |

## 4. 测试方案

- **F2 靶心回归**（联调绕过序列的正面化）：成员 B 本地声明
  （declaredBy=B）→ 收到 owner A 的声明（declaredAt 更早）→ 断言 B 本地
  声明被确定性替换为 declaredBy=A → A 的创世 acl 在 B 侧**接受** →
  orgkey-deliver 验签通过、密钥落库；
- **声明全员可达**：data-accounts 集合声明经 org:structure 到达非复制组
  成员（hello 裁剪不影响）；声明先于数据到达的失败-重推自愈（acl/数据
  抢跑声明 → 整批拒 → 下轮收敛）；
- **收敛规则**：三端乱序到达两份同策略声明 → 全部收敛到
  (declaredAt, declaredBy) 小者；策略冲突 → 保留先见者 + 冲突日志
  （不调和）；败方替换不 bump 本机分量（无回声——替换后再交换判 Equal）；
- **幂等**：declare() 在收敛后声明上重声明 → 返回 existing（declaredBy
  为他人的记录），不报错、不改库；
- **回归**：kernel_orgsync_inbound 全绿；声明先行的既有用例（数据账号
  侧声明到达）按新通道（org:structure）修正断言；
- **联调**：`scenario_org_orgq.py` 去掉「临时晋升 B」规避编排，成员侧
  真实插件声明路径直连验证。

## 5. 风险

- 新旧混跑整批拒收（§2.4）——flag day 接受前提 = 未发版；若发版计划
  提前，须先补能力位灰度；
- 声明键域搬家改变 org:structure 折叠 vv 口径——纯实现内口径，两端同
  版本一致即可（与混跑风险同源）；
- 确定性收敛引入「声明可被后到者替换」的窗口：替换期内成员侧
  declaredBy 可能短暂等于本地自封值，该窗口内到达的创世 acl 被拒、
  靠重推自愈——窗口由收敛规则闭合，无永久态；
- 败方替换写库必须经 raw/远端语义落库，严禁 bump 本机 vv（否则回声
  风暴——对齐 sync-storm-fix §5 的结构不变量，评审检查点）。

## 6. 分级

**本次必须做**：

1. P1 声明全员同步（builtin 键域 + collect 清理 + B3 放行）；
2. P2 确定性收敛规则 + 败方原位替换；
3. 靶心回归与三端收敛测试（§4）；
4. 规格三处修订（§2.4，协议守护落笔）。

**本次建议同批**：

5. ~~F3 orgkey pending 重投 host 接线~~ **已落地（2026-09）**；其残余形态
   与 pending 键纳管不一致两项裁决见 §7（均「本次做」）。

**可后续做**：

6. hello 能力位灰度（仅当发版计划要求新旧混跑）；
7. declaredBy 锚改时钟无关序（declaredBy 字典序）的评审决策（§2.2 末）；
8. 声明到达前 acl/数据的显式暂存队列（当前靠重推自愈，够用）。

## 7. F3 残余两项裁决（2026-09，重投接线落地后）

> F3 的 hello 触发重投接线已落地（`host/dm_handler/replies.rs::
> spawn_orgkey_pending_resend` + `kernel/data_access.rs::
> plan_pending_orgkey_resend`，测试全绿）。落地后暴露两个残余问题，
> 裁决如下。

### 7.1 裁决一：收端「同步未到」丢弃 → 收端暂存 + 到达重评估（本次做）

**问题**：pending 只在发端的 skip 分支（收件人无 accessKey/无 node_info，
`data_access.rs:488/:510`）落。另一种实测形态——投递**已到达**收端，但
收端 acl 尚未经 org:structure 到达，`handle_orgkey_deliver` 的 owners 校验
（`kernel/inbound_dm/orgkey.rs:93–115`，本地 acl 缺省为空 → 任何 sender
都非 owner）静默丢弃；sender accessKey 未同步（:129–131）同理。此形态
发端侧无 pending，hello 重投救不回，成员永久拿不到该 epoch 密钥（要等
下一次 grant/revoke 才偶然自愈）。

**裁决：本次修，采收端暂存方案**。理由：

- 收端暂存是**本地机制**——零协议变化、零新增信封，与「密钥只增不减、
  重投幂等」的既有语义相容；
- 对照方案「发端 always-pending + 收端确认」需要新增 ack 信封/状态机，
  协议面与流量成本显著更高，且确认语义与 dm 尽力投递模型叠加复杂——
  **否决**（如未来暂存方案暴露刷量面再复议）。

**设计**：

- 暂存条件收窄到两个「同步未到」点位：owners 校验失败（:107，含 acl
  缺失/陈旧）与 sender accessKey 缺失（:129）。签名错误（:148）、已有
  ≥ epoch（:161）、recipient 不符等**真拒绝/幂等丢弃一律不暂存**——
  暂存绝不绕过密码学把关；
- 暂存键（本地键，不进同步流量，命名随 §7.2 裁决口径）：
  `orgkey-deliver-stash:{orgId}:{collection}:{senderRootId}:{epoch}` =
  原始 body JSON；同键覆盖保留 ts 新者（去重 + 封顶自然成立：键维度即
  (sender, epoch) 粒度）；
- **重评估触发**：orgsync-data 合入 acl 记录（`inbound_dm/orgsync.rs` 的
  acl 分支）或 org:meta（成员表 accessKey 段）后，扫描该 org 暂存逐条
  重放 `handle_orgkey_deliver` 的校验链（重放跳过信封新鲜度窗口——dm
  层时效在首次入站已验；body 签名校验与时间无关，不受重放影响）；
  重评估仍不够格 → 保留暂存等下次触发；够格 → 走正常 unbox 落库并
  删除暂存；
- 暂存的是**未验证的密文包裹**，重评估时才验签/验 owners——暂存本身
  不授予任何权限，恶意成员灌垃圾的面有界（须为成员、键维度去重、
  重评估不过即清）。

**改动点（文件级）**：

- `code/core/src/kernel/inbound_dm/orgkey.rs`：两个暂存点位 + 重评估
  入口（`reevaluate_orgkey_stash(storage, org_id)`）；
- `code/core/src/kernel/inbound_dm/orgsync.rs`：acl/org:meta 合入成功后
  挂重评估触发（orgsync_out 之外无新通道）；
- `code/core/src/sync/orgsync/access.rs`：暂存键 helper（对齐 pending
  三函数形态）。

**测试要求**：acl 晚到场景——deliver 先到被暂存 → acl 经 orgsync 到达 →
重评估解包落库、暂存清除；accessKey 晚到同构用例；签名错误/旧 epoch
不暂存；重评估仍不够格保留暂存；暂存不污染同步流量（无 pmeta/无出站）。

### 7.2 裁决二：`orgkey:pending:` 键迁出同步命名空间（本次做）

**问题**：pending 写路径经版本化句柄（Kernel 侧 `OrgkeyDeliverCtx.storage`
= VersionedStorage）→ `orgkey:pending:*` 命中 pdsync `orgkey` category
前缀（`sync/pdsync.rs:72`，`"orgkey:"` 前缀含 pending 段）→ 产生 pmeta、
进自设备 pdsync 折叠/流量，与 `access.rs:277`「本键是本地键（不进同步
流量）」注释相悖；而 host 侧重投用**裸存储**（`KernelDmHandler.storage:
SledStorage`，dm_handler.rs:68）删除 → 留下孤儿 pmeta（键已删、pmeta
非墓碑残留，自设备侧已同步出去的 pending 记录永无墓碑回收）。写读两侧
句柄不一致是结构气味，不是单点 bug。

**裁决：本次修，采键名迁出**——`orgkey:pending:` → `orgkey-pending:`
（连字符前缀，天然不匹配 `orgkey:` category；现成先例 = `mkt:ann-count`
连字符键排除出 `mkt:ann:`，pdsync.rs:91–92）。理由：

- 结构性收口：「`orgkey:` 前缀 = 同步密钥表」成为命名空间级不变量，
  任何句柄（版本化/裸）写 pending 都不可能误入同步流量——不依赖
  调用方记得走 raw（对齐 sync-storm-fix §5.3「在底层而非每个调用方」）；
- 对照方案一「调用点改走裸存储」：依赖每处调用方纪律，未来新调用点
  可再犯——否决为唯一手段（可作为迁移期过渡）；对照方案二
  「managed() 特判排除 `orgkey:pending:`」：只挡未来 pmeta，孤儿
  pmeta 与「本地键混居同步命名空间」的气味依旧——否决。

**改动点（文件级）**：

- `code/core/src/sync/orgsync/access.rs`：`ORGKEY_PENDING_PREFIX` 改
  `orgkey-pending:`（:278），注释维持「本地键」口径并补一句命名空间
  不变量；
- 调用方零改动（`orgkey_pending_put/remove/for_org` 三函数签名不变，
  data_access.rs / replies.rs 经 helper 间接引用）；
- §7.1 的暂存键同口径落在 `orgkey-deliver-stash:`（非 `orgkey:` 段）。

**兼容性/迁移**：pending 是瞬态键——升级瞬间存量的旧前缀 pending 最多
失效一次（该轮离线补投丢失，下一次 grant/revoke/新 hello 周期重建）；
旧前缀孤儿 pmeta 惰性残留、值不再变化，折叠双侧收敛后即 Equal 稳定态，
无流量放大。不做主动迁移；如需彻底清理可随数据治理 L1 口径后续扫
（可后续项）。

**测试要求**：pending put/scan/remove 往返；**断言版本化句柄写 pending
不产生 pmeta、`category_for_key("orgkey-pending:…")` 为 None**（防回归
守卫）；重投删除后无孤儿 pmeta；存量旧前缀键不影响新逻辑（各管各）。
