# 共同体事务容器（affair）C1/C6 — 评审记录

> 评审日期：2026-09-05 ｜ 评审角色：代码评审
> 被评审改动：共同体模型变更集之「事务容器」区域——`core/src/affair/`（全部 14 文件）、
> `core/src/kernel/affair_ops.rs`、向量消费测试 `core/tests/community_affair_vectors.rs` /
> `community_ladder_vectors.rs`、`code/spec/vectors/community.json` 中 affair 相关 case 组
> （affairGenesis / opChain / ruleMechanisms / snapshot / staticCheck / resolutionReplay /
> metaBasisVerify / metaArbitrate / ladderDerive）、生成器
> `core/examples/gen_community_affair_vectors.rs` / `gen_community_ladder_vectors.rs`。
> 规格对照：wiki/protocol/community/affair.md（含 §13 账龄与阶梯推导口径）与
> affair-metadata.md；背景：总体方案 wiki/architecture/community-affairs.md §3/§6/§7。
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 评审方法：.codebuddy/agents/代码评审.md。

## 1. 总体结论

**有条件通过**。容器主体（创世自认证、opHash 链、DAG 簿记、静态检查、三形态求值、
决议两态、阶梯推导、效力钩子）与 affair.md 逐条对齐，分层纪律干净（纯逻辑层零网络/
零存储句柄/时间全注入），安全面 fail-closed 到位，向量纪律（C0 JS 参考实现互证 +
±1ms 边界钉法）执行良好。**两处阻塞**集中在决议公示期与规则静态检查的边角，修复面
小、不推翻任何结构设计。

## 2. 逐项核对（按评审视角）

### 2.1 规格一致性（线形/哈希/签名逐条对照）

- **创世（§2）**：`affairV` 恒 1、type 正则、title trim 后 1–120 / summary ≤1024 /
  tags ≤16×32（UTF-16 口径，genesis.rs:30-46,136-161）、initialVoters 缺省 = 仅发起人
  且去重（genesis.rs:166-179）、refs 自指在 affairId 复算后补查（genesis.rs:204-207，
  处理顺序正确——自指判定必须先有 affairId）、sig = canonical(剔除 sig) 验签。
  affairId = sha256hex(normalizeObject(剔除 sig))（genesis.rs:116-118），向量钉住
  逐字节。✅
- **操作（§3）**：opV 恒 1、首条 prevOpHash = affairId、opHash 含 sig 全文
  （op.rs:151-154）、sortKey = opHash 字典序（op.rs:157-161）、freshness ±10min
  （op.rs:19,307-309）、入站顺序 结构 → affairId 匹配 → 新鲜度 → actor 绑定 → 验签 →
  指向已知（op.rs:298-315，与 §3.2 逐项一致）。✅
- **opType 枚举（§4）**：九种内核类型 + 未知整条拒收（op.rs:62-75，fail-closed）；
  vote/objection 指向未知暂存待补（op.rs:407-412）。✅
- **规则文档（§5）**：engine b1、三形态关闭条件、pubPeriod 缺省/下限 24h、
  单点禁令（multisig m<2 拒绝，rules.rs:324-327）、m≤n≤signers、不可判定形式
  fail-closed——全部落地。⚠️ 两处口径未回写协议与一处 fail-open，见 §3 阻塞 2 / 建议 1。
- **决议（§6.1/§6.2）**：payload 线形、countedOps §8 升序复算、rulesHash 复算、
  两态 + 阈值异议打回——复算机械全部正确。⚠️ pubPeriod 自声明无校验，见 §3 阻塞 1。
- **快照（§9）**：rosterHash = 排序去重后 `{identity}` 数组 canonical
  （snapshot.rs:81-95）；memberSetHash 口径含 role 约束。✅
- **引用（§10）**：四枚举 + 自指禁令，创世/refs 操作两路一致。✅
- **主持人操作（§11）**：moderate 仅 fold、meta-revise 固定 delayed-veto、
  非主持人拒入有效集（op.rs:401-406 + affairsync/apply.rs:259-267 双侧一致）、
  修订链按（生效时刻, opHash）确定序（meta.rs:191-199）。✅
- **元数据面（affair-metadata §4/§5）**：三态验证、（metaSeq, updatedAt）裁决 +
  verified 守卫，与规格逐条吻合；向量矩阵 7 用例覆盖。✅
- **§13 账龄/阶梯**：账龄 = 最早锚定活跃、采纳 = delayed-veto 生效的 meta-revise/
  rule-change（vote/multisig 不计）、贡献者在级起点 = 第 N 次采纳生效时刻、投票者四条件、
  90 天衰减降回、初始投票者冷启动保留、org 表态不进名册、单事务作用域——逐条对照
  ladder.rs:148-381 全部吻合，ladderDerive 9 case 钉住。✅
- **效力钩子（§13 末节 / org-genesis §6）**：三线判定 + 严格早于（相等即 NotPrior，
  effect.rs:232）、未锚定 fail-closed（GrantNotAnchored / ResolutionNotAnchored）、
  撤销同键覆盖、scope 键注入安全编码（单射性有测试，effect.rs:261-277）。✅

### 2.2 正确性（边界 / fail-closed / 时间语义）

- ±1ms 边界：freshness 窗口（向量测试 community_affair_vectors.rs:94-98）、
  公示期满/差 1ms（:346-357）、delayed-veto 窗口（decide.rs:325-338）、
  wall-clock 容忍带三点（close.rs:179-193）——边界全部有钉。✅
- u128 分数比较防溢出（rules.rs:32-39）；voterDays 天→毫秒溢出 fail-closed
  （ladder.rs:106-108）。✅
- 时间权威：一切时间推导只吃注入的锚定时刻，未锚定操作跳过（ladder.rs:189-191），
  门面层决议未锚定如实返回 "unanchored" 不用 declaredAt 冒充
  （affair_ops.rs:166-168）——§7.2 纪律贯彻到位。✅
- ⚠️ 三处正确性缺口见 §3（阻塞 1/2、建议 1/2）。

### 2.3 分层纪律

- `affair/` 全模块：无网络、无存储句柄、无系统时钟直读（时间一律 `now_ms` /
  `anchored_ms` 参数），符合规范 §3.1 纯逻辑层铁则。keys.rs 只做键构造。✅
- `kernel/affair_ops.rs` 为门面编排：校验/推导下沉 affair 纯逻辑，复制/落库/存证
  下沉 affairsync 公共入口（affair_ops.rs:44-53 注释与实现一致），O(链高) 锚定扫描
  已显式标注为命令层最小实现（affair_ops.rs:402-404）。✅
- affair: 与 org:tx: / org: 分域红线：键前缀常量 + 守卫测试（keys.rs:54-56）、
  效力声明独立键域 `org:effectgrant:`（effect.rs:25）。✅

### 2.4 安全（验签 / 重放 / 注入面）

- 验签：创世/操作/多签分量逐一 Ed25519 验签，公钥-身份绑定（sha256hex(pk)）为
  验签前置（actor.rs:97-99）；多签分量经 parse_actor 复用绑定校验
  （decide.rs:182-190）；跨事务搬迁拒收（op.rs:304-306）。✅
- 重放：opHash 去重（op.rs:398-400 + affairsync 持久层查重）；决议/采纳求值只吃
  已接受集合，与到达顺序无关。⚠️ pending 暂存无界，见 §3 提示 1。
- 注入面：effect scope 百分号转义单射（含 `%` 必转义证明），orgId/affairId 形状
  校验先于键拼接（effect.rs:56-70）——存储键注入面无裸口。✅
- 单点禁令/失联解锁硬编码不可关（rules.rs:324-327 + decide.rs:244-257），
  与总体方案 §3.2「内核硬编码不可变校验」对齐。✅

### 2.5 测试与向量质量

- 消费测试真钉行为：篡改创世 rules → affairId 变（community_affair_vectors.rs:61-68）、
  乱序 drain、DAG 头集合、fail-closed 未知 opType、非主持人拒入 + rogue 修订不进链
  （:442-451）、ladderDerive 乱序等价（community_ladder_vectors.rs:112-119）。
- 生成器纪律：C1 生成器跑前对 C0 期 JS 参考实现四组逐字节复核、不等即非零退出
  （gen_community_affair_vectors.rs:88-186,514-519）——两侧独立实现互证执行到位。✅
- ⚠️ 覆盖缺口见 §4 遗漏清单（多签求值零测试、threshold 复算零向量、pubPeriod
  负例缺失等）。

## 3. 发现问题与处置

### 阻塞（必须修）

1. **决议 payload 的 `pubPeriod` 自声明、无下界校验、复算不覆盖——公示期可被
   声明方即时化绕过**。`parse_resolution_payload` 接受任意 i64（resolution.rs:75-79），
   声明 `pubPeriod.delayMs = 0`（或负数）的 resolution 操作结构与验签全过、正常入日志；
   `affair_read_resolution` 用 payload 自声明值求生效态（kernel/affair_ops.rs:166-178），
   锚定即刻呈 "effective"；`replay_resolution` 复算 rulesHash/condition/countedOps
   三项，唯独不复算 pubPeriod 与判定所用规则版本的一致性（resolution.rs:152-171）。
   与 §6.2「公示期 = pubPeriod.delayMs（≥24h）」直接冲突——任一可签名操作的节点
   都能产出「零公示期决议」。建议：① parse 拒绝 `< MIN_PUB_PERIOD_MS`；②
   replay 增加 `payload.pubPeriod` 与判定所用 rules 版本 `pubPeriod.delayMs` 一致性
   复算（不符 → 新增 ReplayOutcome）；③ 门面读路径优先取 rules 版本公示期。
2. **规则静态检查对畸形 `pubPeriod` 形状 fail-open**。rules.rs:422-435 中
   `pubPeriod` 非对象（如字符串）、`delayMs`/`vetoThreshold.count` 类型错误时静默
   回退缺省值（24h / 1），而不是拒绝——写坏形状的规则文档按缺省生效，§5.6「参数
   范围合法」的检查被形状吞掉。建议：字段存在但形状/类型非法 → `Malformed` 拒绝
   （缺省只应用于字段整体缺席，且需区分「缺席」与「 present 但坏」）。

### 建议（应当修，不阻塞合并）

1. **`ladderParams` 未纳入 §5.6 静态检查，创世可携带越界阶梯参数**。`check_participation`
   （rules.rs:353-390）不查 `ladderParams`；`LadderParams::from_participation` 的
   越界拒绝（ladder.rs:95-99 等）只在 `affair_ladder_status` 读路径触发——创世携带
   `voterDays: 0` 通过 verify_genesis（genesis.rs:216），随后阶梯门面每次报错。
   fail-closed 时机不一致（校验期该拒的推迟到读期）。建议：static_check_rules 调
   from_participation 把关（创世与 rule-change patch 应用后同口径）。
2. **threshold 关闭条件的计入口径（仅 content、按人去重、每人取 opHash 最小者，
   close.rs:113-140）未回写协议**。§5.2 threshold 线形只有 base/num/den，「满足条件的
   有效操作」匹配面规格未定义；实现选择只登记在 mod.rs 头注。后果：协议与实现
   不同步（规范 §六要求实现落地后规格回写），且 vote 类操作永远无法被 threshold
   计数（插件「N 票关闭」只能绕道 op-count）。建议：affair.md §5.2 回写计入口径
   （或在 §12 登记），把现状合法化。
3. **freshness ±10min 与历史复制入站冲突，规格未裁决**。affair.md §3.1 的新鲜度
   门槛被 affairsync 复制面无条件执行（sync/affairsync/apply.rs:255，接收时刻对
   declaredAt），无「历史/复制豁免」口径——新关注者补齐 >10min 前的历史操作理论上
   全部拒收（C4 面症状，语义源头在本区 §3.1）。建议：协议守护裁决复制入站是否豁免
   新鲜度（或改挂锚定/存储时间），affair.md §3.1 补一句口径。
4. **`evaluate_multisig` 零测试覆盖**。decide.rs:161-197 的验签/身份绑定/非 signer
   拒绝/重复身份去重链路无任何单测，向量 `ruleMechanisms` 组也只钉 canonical 字节
   与 parse（gen_community_affair_vectors.rs:132-167）——三形态中唯独多签求值行为
   无钉。建议：补单测（伪造 approval、非 signer 身份、签名错载荷）并视情况入向量。
5. **threshold 关闭条件复算无 golden vector**。`resolutionReplay` 组只有 op-count 与
   wall-clock 两变体；threshold 的按人去重计入是 §8 纪律的关键路径，缺向量钉。
   建议：resolutionReplay 增 threshold 变体（含重复身份操作只计一次的负例）。

### 提示（nit，可改可不改）

1. **OpLog 内存暂存无界**（op.rs:347,411）：未知 prevOpHash 的操作永久驻留 Vec，
   恶意刷未知引用可撑内存；affairsync 持久暂存同理。建议加容量上限或淘汰策略
   （规格未约定，属实现自由裁量）。
2. **`affair_submit_op` 错误丢弃拒收原因**（kernel/affair_ops.rs:100-103）：
   只报 `affair op rejected: {affairId}`，OpReject 的稳定 reason 未透出；规范 §2.3
   视用户可见错误文案为产品文案，建议带 reason（插件侧可诊断 fresh/验签/暂存）。
3. **meta-revise `title: null` 解析接受但应用静默 no-op**（meta.rs:52-63 接受
   Clear，meta.rs:118-120 忽略）：三态下「清除标题」语义不成立，建议解析期拒
   null title（fail-closed）而非应用期吞掉。
4. **`initialVoters: []`（显式空数组）→ 零初始投票者**（genesis.rs:166-179）：
   规格只定义「缺省 = 仅发起人」，显式空集语义未定义；创世事务可以没有任何投票者，
   建议规格明确或拒绝空数组。
5. **wall-clock ±10min 容忍带未回写 affair.md**（close.rs:29-37）：规格字面「锚定
   不早于 notBefore 即满足」，实现要求越过 notBefore + 10min、带内判未满足——方向
   保守（更晚关闭，fail-closed），但属协议授权的「近似时间」裁量，建议 §7.2 登记
   一句，免得第二实现按字面判定产生分歧。
6. **`ladderDerive` 向量自产自销**（gen_community_ladder_vectors.rs）：生成器与
   消费测试共享 `derive_ladder` 实现，无第二独立实现互证（affair 生成器至少对 C0
   组做了 JS 侧互证）；向量钉住的是当前实现行为，若实现对 §13 有误读会连误读一起
   钉死。本轮已人工对照 §13 逐条（§2.1 末条），维持现状可接受，登记备查。
7. **字符数上界按 UTF-16 code unit 计**（genesis.rs:29-32 等）：规格字面「字符」，
   实现按 JS String.length 对齐（头注有声明）；含 BMP 外字符时两口径差 1，建议
   规格 §2.1 写明 UTF-16 口径。

## 4. 遗漏覆盖清单（汇总）

| 缺口 | 位置 | 关联发现 |
|---|---|---|
| resolution pubPeriod 下界/复算负例 | resolutionReplay 组无 | 阻塞 1 |
| 畸形 pubPeriod 形状拒绝用例 | staticCheck 组无 | 阻塞 2 |
| ladderParams 越界进创世静态检查 | 无任何用例 | 建议 1 |
| `evaluate_multisig` 求值行为（伪造/非 signer/错载荷 approval） | decide.rs tests / 向量均无 | 建议 4 |
| threshold 关闭条件复算（含按人去重负例） | resolutionReplay 组无 | 建议 5 |
| 门面集成（follow/submit/read_resolution/ladder_status 端到端） | 仅 affairsync roundtrip 与 org_effects 有 kernel 级测试 | 提示 2 邻域 |

## 5. 验证

- `cargo test --test community_affair_vectors --test community_ladder_vectors`：
  **10 passed / 0 failed**（affair 组 8 + ladderDerive 2，含乱序等价与 badParams）。
- `cargo test --lib affair`：**46 passed / 0 failed**（affair 模块 14 文件单测 +
  affairsync 簿记 + kernel::affair_ops::tests::org_effects_three_line_gate 三线判定
  全链路）。
- 生成器复核纪律抽查：C1 生成器 cross-check C0 四组失败即非零退出
  （gen_community_affair_vectors.rs:514-519），本次未重跑生成器（只读评审，
  不重写向量文件）。

## 6. 结论

**有条件通过**：阻塞 1（决议公示期自声明）与阻塞 2（静态检查 fail-open）修复后
即可合并，均为局部修补、不动结构。建议项中 #2/#3 需协议守护会签（规格回写/裁决），
#1/#4/#5 属补测试与补向量，可与阻塞修复同批完成。分层纪律、安全面与 §13 阶梯
口径本轮逐条核对无偏差；C0 双实现互证与 ±1ms 边界钉法值得保持（✅ 做得好）。
