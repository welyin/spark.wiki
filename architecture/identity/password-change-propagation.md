# 改密口令传播评估：「全账号换锁」的三条路径

> 状态：设计定稿（2026-08-12 用户拍板全部决策点——三件套/D′ 首期/scrypt 同档/reason 细分/graceMs 7d 追认，**无未决项，契约面冻结**；§13 E 系列 + m4-m5-mobile-plan §13 F 系列派工推进中）。第一轮评估 §1–§9（甲乙丙三案）；第二轮 §10–§12（方案 D 放弃；终态=乙+V+D′ 三件套）；契约对齐裁定见 §13.5。实施以 §13 + m45 §13 为派工口径。
> 关联：[m3-epoch-rotation-plan](m3-epoch-rotation-plan)（epoch 轮换与 ikey 包裹机械层，已定稿）、[device-revocation-and-recovery-contracts](device-revocation-and-recovery-contracts)（§2.2 物理边界、§2.3 轮换）、m4-m5-mobile-plan（M4 生物识别芯片口令纪律）、[spaces-and-plugins §6.4](../plugins/spaces-and-plugins)。

## 1. 需求与现状

**需求**（用户提出）：改密后「全账号换锁」——改密设备把新口令同步给所有设备。在线设备立即收到新口令并强制重新登录；离线设备仍可用旧口令登录本机，上线反熵后收到新口令并强制重新登录。

**现状（已核代码）**：

- `Kernel::change_password`（`kernel/identity/profile.rs:37`）仅重封**本机**身份文件，无任何跨设备口令语义。多设备口令本就漂移：配对/恢复拷贝同一份封装文件（同一口令，QR 备份通道 `backup_payload_qr`/`seal_compact_backup`），此后各设备改密互不影响。
- **「口令从不出设备」是现有纪律的隐含基石**：口令仅经用户键盘进入，运行时存于会话内存（`UnlockedIdentity.password`），移动端（M4）存于系统芯片；sled 与网络均无口令痕迹。后果是：身份文件是磁盘上**唯一**需要口令才能解开的资产——磁盘提取拿到 sled 明文数据 + 设备私钥 + 身份文件，但 seed 仍要过 scrypt 爆破（强口令可抗）。**磁盘提取 ≠ 身份暴露**，这是当前姿态。
- M3（已定稿）：改密触发 epoch+1，随机密钥经设备 DH 包裹分发——**网络面**的新鲜性已由 epoch 机制承载；口令重封是**本机面**的封装更新，两者正交（见 §7 的关键澄清）。

**先精确化安全语义**：「换锁」的实际安全收益 = ①本机重封（旧口令+旧文件副本的组合作废）②M3 epoch 轮换（数据密钥面前移）③M2 撤销（排除设备）。**口令传播本身不提供安全增量，它是「免逐台手输」的便利层**——三个方案都必须先承认这点，再谈代价。

## 2. 方案甲：口令信封（复用 M3 ikey 机械层）

### 2.1 可行性：机械层全部可复用

键族 `pwkey:{epoch}:{writerPeer}:{recipientPeer}`（新 pdsync category），值 = `box({newPassword}, recipient 设备公钥, writer 设备私钥)`。box/unbox、逐设备包裹、反熵扩散（离线补偿）、writer 集合排除吊销设备——与 ikey 同构（m3-epoch-rotation-plan §5.2/§5.5），工程量小。**纯机械意义上，答案是可以。**

### 2.2 但载荷性质改变安全论证（三条结构性代价）

**① sled 持久化口令密文 ⇒ 磁盘提取从「数据暴露」升级为「身份暴露」。**
M3 为 ikey 持久化辩护的论证（§5.2：ikey 保护的数据本体在 sled 本就明文，持久化无新增暴露）对口令**不成立**——口令保护的是 seed，而 seed 目前**不在**磁盘提取面内（身份文件需 scrypt 爆破）。口令信封与设备私钥（`p2p:identity:privateKey` 明文落 sled）同盘共存 ⇒ 提取磁盘 = 解信封得口令 = 开身份文件得 seed = **身份盗窃**（可签名、可配对新设备）。这正是契约 M5 延迟通道视为灾难级的后果。离线接收者的信封在多台发送设备 sled 中驻留窗口无界（周级）；消费即墓碑也留 LSM 压实前的取证残留。**这是安全姿态变化，不是工程质量问题**——必须与契约 §2.2「物理安全范畴」条文显式对账。

**② 伪造信封 = 远程锁死 DoS。**
同身份设备共享根私钥，信封内容无「口令知识」可自证。被吊销设备在吊销传播窗口内经不知情设备转发，可注入**合法解得开**的伪造信封（它持有自身设备私钥、知晓目标设备公钥），把目标身份文件重封为攻击者选定口令 ⇒ 用户被锁在自己的身份文件外（恢复只能靠助记词）。ikey 的同类伪造止步于「解不开即跳过」（M3 §6 已声明）；口令信封无此天然免疫。缓解（信封内嵌设备钥签名 + 应用时 writer 非吊销校验 + epoch 水位单调）收窄窗口但不消除——窗口存在的前提与 M2 撤销传播窗口同构。

**③ 「信封 + 强制重新登录」的组合需要拆开看。**
信封的载荷价值只在**自动重封**（用户不在场时窗口也收敛，如 B 是常开设备）。若流程是「信封自动重封 + 清会话 + 用户输新口令重登确认」，信封是承载性的；但若重封本身要求用户手输新口令，则信封冗余、标记即可（方案乙）。此外真零接触闭环在移动端需把**网络来源的口令写入系统芯片**（M4 Keystore），跨过「芯片口令仅来自用户键盘」纪律。**M4 域评审已否决此路径**（architect-m45，2026-08-12）：①机械不可能——M4 Keystore 密钥设 `setUserAuthenticationRequired(true)`，加密与解密一样要当场过生物识别，「收到网络口令后无感写入」在 Android 物理不存在，任何零接触实现必然退化为「删旧 blob + 待重录」（信封的零接触承诺只剩一半）；②纪律不允许——芯片口令仅来自用户键盘、生物识别只释放不注入是 M4 信任根，允许网络写入则「生物识别解锁」声明从「释放用户亲手存入的口令」退化为「释放任何经网络到达的口令」，device-trust §2 的整个表格论证要重开。

### 2.3 若坚持采甲的协议新增清单（硬化四件）

- `pwkey:` 键族 + pdsync category（包裹值本身密文，明文豁免，同 ikey）；
- 信封内嵌**设备钥签名**（writer 对 `{epoch, recipient, box}` 签名）+ 应用时 writer 非吊销校验（本地视图）+ 水位键 `p2p:pw:appliedEpoch`（单调防回放，与 `epoch:state.reason=="password_change"` 联动校验）；
- 消费即墓碑（`delete_personal` + dlog 传播），发送侧收墓碑停投；
- `P2pEvent::PasswordChanged` 事件 + 契约新增 §2.4 并**改写 §2.2 物理边界条文**（显式登记「磁盘提取 ⇒ 身份暴露」）；
- **M4 域追加条款**（architect-m45，2026-08-12）：芯片侧只允许「删旧 blob + 待重录」，禁止任何「网络口令写芯片」路径；移动端闭环以「新口令本机解锁一次 → 既有口令保鲜重存」为终态——**甲的零接触承诺对移动端不成立**，UI 文案与契约须如实写明。

## 3. 方案乙：改密标记 + 手动重封（推荐默认）

- **协议零新增**：M3 已定稿的 `epoch:state` 本就携带 `reason:"password_change"` 与 `rotatedAt/rotatedBy`，且该 category 明文豁免——**口令陈旧设备照样收得到标记**（它不依赖任何密钥）。设备观察到 epoch 前进且 reason=password_change → 置本地标记 + UI 引导。
- **流程**：B 用户用旧口令本机解锁（本机文件仍旧封装，合法）→ 登录后横幅/设置页提示「口令已于 {ts} 在他端变更」→ 用户输旧+新口令走既有 `change_password` 重封 → 标记清除。新口令用户本就知道（是他自己改的）。
- **安全姿态与今天完全一致**：口令从不出设备，磁盘提取面零变化；伪造标记的最坏后果 = 误导性提示（软策略下）——比伪造信封低两级。
- **代价**：N 台设备 × 一次手动重封；漂移窗口内各设备口令不同（今天的现状，标记让它可见）。

## 4. 方案丙（可选增强）：标记 + 近场 QR 重封

- 复用配对/备份二维码通道（`backup_payload_qr`/`seal_compact_backup` 先例）：改密后 A 生成「重封 QR」（以新口令重封的紧凑身份文件），用户持 B 扫码替换本机文件 → 完成换锁。口令全程不经网络，可信通道 = 物理在场（与配对同假设）。
- 覆盖「用户自持多设备同处一室」主流场景；远程设备（家中 PC）回落乙（用户本就知道新口令）。
- 工程量中等（QR 载荷规格 + RecoverPage 入口复用），列为增强而非首发。

## 5. 离线窗口语义：两案窗口相同，可接受

- **窗口定义**：离线设备本机身份文件保持旧口令封装，旧口令可本机解锁，直至上线反熵后完成重封（甲：自动；乙：手动）。
- **「旧口令有效」的精确语义：仅本机离线解锁，不含任何网络效力。** 与契约 §2.2「被撤销设备离线时撤销令延迟到达」「本地旧数据仍可自解」同构——本机封装口令本质是本地物理安全参数，任何远程机制都无法即时收回（消不掉对方磁盘上的文件副本）。**该窗口是物理现实，不是方案缺陷。**
- **关键澄清：窗口不区分方案**。甲/乙/丙的窗口都到「重封完成」为止；区分点只在口令传输路径。M3 epoch 轮换压缩的是**网络面**（被吊销设备解不开新数据），对口令陈旧**不提供背压**——陈旧设备未被吊销，照样收到自己的 ikey 包裹、照常同步（§7）。口令重封是本机面问题，只能由本机面的动作（自动或手动重封）关闭。
- 结论：可接受，与既有契约边界一致。

## 6. 对比与推荐

| 维度 | 甲：口令信封 | 乙：标记+手动重封 | 丙：标记+QR 重封 |
|---|---|---|---|
| 口令出设备 | **出**（密文信封，多设备 sled 驻留） | 不出 | 不出（近场通道） |
| 磁盘提取后果 | **身份暴露（姿态降级）** | 不变（seed 仍需爆破） | 不变 |
| 伪造危害 | 远程锁死 DoS（吊销窗口内） | 误导性提示 | 同乙 |
| 窗口收敛 | 自动（用户不在场也收敛） | 需用户在场一次 | 需用户在场扫码一次 |
| 与 M4 纪律 | **否决**（机械不可能 + 信任根污染，m45 M4 域评审） | 无（重封后重录生物识别，既有路径） | 无 |
| 协议/工程量 | 中（硬化四件 + 契约改写） | **小（零新增协议）** | 中（QR 载荷 + 入口） |

**推荐：乙为默认交付，丙列为后续增强，甲不建议。**（architect-m45 M4 域评审后附议，2026-08-12——两位架构师结论一致；m4-m5-mobile-plan §11 保留为甲类路径工程档案，用户拍甲时其 blob 绕行/先重封后锁定/移动端时序坑仍可直接用。）

理由三句话：①甲的唯一增量是「用户不在场也收敛窗口」，代价是把磁盘提取的后果从数据暴露升级为身份暴露——seed 暴露在本契约是灾难级（M5 延迟通道的存在理由），不为便利换它；②伪造信封在吊销传播窗口内可远程锁死设备身份文件，与 M2/M3 精心收窄的「同身份伪造止步于 DoS 可控」边界相冲；③「信封+强制手输重登」若重封仍需手输则信封冗余，若自动重封+芯片闭环则撞 M4 纪律——两头都不干净。若用户坚持零接触：甲须全采 §2.3 硬化四件，显式接受姿态降级入契约，移动端走芯片闭环而非强制手输重登。

## 7. 与既有设计的交互

- **M3**：改密=epoch 触发已定稿；甲复用 ikey 机械层可行（§2.1）；乙零新增协议（`epoch:state.reason` 承载标记）。**正交性澄清**：epoch 密钥分发走设备 DH，与口令状态无关——口令陈旧设备（未吊销）照常收包裹、照常同步；「口令换锁」与「数据密钥轮换」是本机面/网络面两件独立的事，互不替代。
- **M4（architect-m45 域）**：乙/丙下，重封后走既有「口令变更→重录生物识别」路径，零新设计；甲的零接触闭环需把网络来源口令写入 Keystore，与「芯片口令仅来自键盘」纪律冲突。
- **M5**：延迟恢复通道的 `reset_password` 生效即产生一次改密——传播语义自动复用本案结论（epoch:state.reason 已含 password_change）。
- **契约修订点**：采乙 ⇒ §2.3 补一句「改密标记经 epoch:state.reason 传播，口令不出设备」；采甲 ⇒ 新增 §2.4 + 改写 §2.2 物理边界条文。

## 8. 实施拆分（按推荐乙；甲仅在用户拍板后另行拆分）

| 步 | 内容 | 层级 | 依赖 |
|---|---|---|---|
| E1 | 内核：消费 `epoch:state` 前进且 reason=password_change → 置本地标记 `p2p:pw:stale` + emit `P2pEvent::PasswordChanged`（挂在 M3 密钥表刷新钩子旁） | core/kernel | M3 S4/S5 |
| E2 | UI：登录后横幅/设置页入口，引导至既有改密流程（`change_password` 复用，成功后清标记） | app/src（ui-dev） | E1 事件名 |
| E3 | 安全日志 `password_change_observed {epoch, ts}` | core | E1 |
| F1/F2（丙增强） | QR 重封载荷规格 + RecoverPage/移动端扫码入口 | core + app | 乙交付后单独立项 |

## 9. 决策点（留用户拍板）

> 注：用户在第二轮澄清真实目标为「账号级单一口令」后，本节的「三案选择」被 §10–§12 取代——乙成为基底组件而非终态，丙被 V 流程吸收（重封必须手输口令验证，QR 重封通道失去存在理由），甲维持不建议。

1. **三案选择**（推荐乙）。
2. 若采甲：是否显式接受「磁盘提取=身份暴露」的姿态降级（改写契约 §2.2）+ 硬化四件全采 + 移动端芯片闭环（替代强制手输重登）。
3. 乙的提示强度：软提示（横幅可忽略）vs 硬引导（标记未清每次解锁都提示）——**推荐软提示**（与契约 best-effort 家族一致；硬引导属打扰型安全，误报时伤害信任）。

---

## 10. 第二轮：方案 D 评估（改密 → 全设备失效 → 备份二维码恢复）

> 背景：用户提出 D——「改密后所有其他设备强制失效，重新登录必须用备份二维码物理在场恢复」，并认为 D 是「唯一能踢掉遗忘设备」的选项。场景：攻击者拿到被遗忘的锁着的设备 C，D 把全设备打回「需重新认证」态，攻击者没二维码则 C 永久锁死。结论先行：**D 的目标成立，但 D 的实现（QR 作为重入凭据）被 V+D′ 全面支配——D′ 用「新口令知识」替代「QR 物理在场」，安全性更强且不死锁。**

### 10.1 先修正 D 的安全叙事：QR 门槛是 UX 层的，协议层不成立

自动接受重配对只验根签名（seed 派生）。攻击者拿到 C 后：若 C 的锁屏/旧口令被过（肩窥、弱口令爆破——C 的身份文件是**旧口令**封装的，爆破它即得 seed）→ 以新 peerId 重新配对 → 自动接受 → 成为全新授权设备。**QR 从来不是协议层门槛**，除非 M5b（pair_new_device 延迟通道）落地。D 声称的「永久锁死」实际等价于「旧口令不可破解」这一既有假设，QR 只是合法用户侧的恢复通道。此点必须先对齐，否则 D 的安全收益被高估。

### 10.2 Q1：实现选型——(a) 自动批量撤销 vs (b) 软会话失效

**(a) 自动撤销所有其他设备（revokedAt sticky）**：

- epoch 轮换：M3 把轮换挂在 revoke 上，批量撤销 K 台 = K 次递增风暴，必须改批量合并为一次（改密本身的轮换之外再加）；
- ikey 包裹：revoked 设备被现有 writer 排除规则自动排除 ✓（这是 (a) 唯一干净的点）；
- 三通道粘性：revoked 是**终局敌对语义**（只增不减、无 un-revoke），被密码变更这种常规动作批量写入，语义被稀释；恢复 = 重新配对（新 peerId、M1 通知刷屏、PriorityPeer 重建），且粘性使任何误触发不可逆；
- 致命点：如 §10.1，其安全门=旧口令抗爆破而非 QR；合法用户侧则是「改一次密，全家重新配对」的灾难 UX。

**(b) 软会话失效（身份文件保留，标记需重新验证）**：需要账号级一致的「失效」状态——但配合 V（§11）后该状态**无需新增同步字段**，直接由「ack 是否覆盖最新 V」计算得出（D′）。单次轮换、无黑名单搅动、元数据面保持畅通供自愈。

**裁决：采 (b)，且以 D′ 形态实现（§11.3）；(a) 拒绝。**

### 10.3 Q2：与 M3 after_password_change 的关系

epoch 轮换**照常**（改密一次轮换，不变）。D′ 下被失效设备在重新认证前**停发新 epoch 包裹**（writer 侧按 ack 水位门控）——这与 M3「revoked 设备不写包裹」是同一信任模型（writer 侧策略 + 同身份合谋泄漏出带外，契约已接受），构成纵深：传输面不断连、元数据面照常、内容面（新 epoch 密钥）暂扣。

### 10.4 Q3：防绕过——「已重新认证」能否伪造

- D(a) 下「重新认证」= 重新配对，伪造 = seed（旧口令可爆），见 §10.1；
- D′ 下「已认证」= `pwack:{peer}` 记录。**设备钥签名不足**（设备私钥与 sled 同盘，物理提取即可伪造）；同身份合谋伪造无意义（已验证设备本就能把密钥带外交给任何设备）——真正的威胁模型是**无 P2 者**：被吊销窗口内设备、持遗忘设备者、仅持助记词的重配对者。因此 ack 必须携带**口令知识证明**：`mac = HMAC(Kack, "pwack"|peer|vTs)`，`Kack = sha256(Kverify ‖ "spark-pwack")`（域分隔），`Kverify = scrypt(P2, saltV)`。任何已验证设备（知 P2）可校验；伪造 ⇔ 知 P2 ⇔ 合法用户。**这使 D′ 严格强于 D(a)**：门 = 新口令知识，而非旧口令抗爆破。

### 10.5 Q4：与 M2 手动撤销的边界

D(a) = 自动批量撤销，与手动撤销的终局敌对语义直接冲突（狼来了 + 粘性事故不可逆）。**D′ 与 M2 正交**：撤销 = 终局敌对标记，永不自动解除；门控 = 新鲜度状态，ack 即自动解除。两套语义各自干净。

### 10.6 Q5：改密时手边无 QR 的死锁风险

协议/内核**无法**校验「存在可用备份」（QR 是物理对象）；尽力项只有本地导出标记（`p2p:backup:lastExportAt` 类）+ 确认对话框——弱保证，且标记在本机、QR 可能在任何设备导出。这是 D(a) 的致命伤：常规改密动作可能把全设备锁死（比忘密码更重）。**V+D′ 下风险蒸发**：重入凭据是脑子里的新口令，不是物理对象。

## 11. 第二轮：校验器 V（单一口令不变式）+ D′ 合成

机制（team-lead 转述用户澄清后的目标：任意设备同一密码、系统保证不分叉）：A 改密为 P2 → 发布改密标记 + 校验器 V = 用 `scrypt(P2, salt)` 加密公开常量（不含 seed/口令本体）。B 收到标记 → 用户输入 X → B 以 `scrypt(X, salt)` 试解 V：解开 ⇒ X==P2 允许本地重封；解不开 ⇒ 拒绝。口令与 seed 均不上网络。

### 11.1 Q1：V 的线形与放置

**放置：独立单记录 `pwv:self`（whole/LWW），不嵌 epoch:state。** 理由：V 的有效性域是「口令」而非「epoch」——撤销驱动的轮换不该触碰口令校验器；嵌入则 revoke 轮换须携带转发既有 V（并发下竞争、来源不清）。独立记录让并发改密天然收敛为「一个口令赢」（ts 大者胜、同 ts changedBy 字典序）——**这正是单一口令不变式本身**。

线形：

```json
{ "v": 1, "kdf": "scrypt", "salt": "<b64 16B>", "nonce": "<b64 12B>",
  "ct": "<b64>", "changedAt": 1760000000000, "changedBy": "<writerPeer>" }
```

- `ct = AES-256-GCM("spark-pwv1" 公开常量, Kverify)`，`Kverify = scrypt(P2, salt)`，参数与身份文件同档（N=32768, r=8, p=1）。
- **标记与 V 解耦**：标记沿用 `epoch:state.reason == "password_change"`（M3 已定稿，零改动）；V 是独立原语。reason 可细分出 `"password_reset"`（UX 文案区分「他端改密/他端重置」，小项，决策点 4）。
- **reset_password 同样发布 V**（单一口令不变式必须覆盖重置路径；挂在与 after_password_change 同一汇聚点）。身份创建/恢复也发布（创世基线）；**存量账号迁移：unlock 时发现 pwv 缺失则懒发布**（unlock 手持口令，可就地计算，静默愈合）。
- pdsync：新 category（前缀 `pwv:` + `pwack:`），`classify_for_push` → **Plain 明文豁免**——口令陈旧设备必须能读到 V 才能自愈（同 epoch:state 的自举面逻辑）。注意注册进 CATEGORIES，否则 category-mismatch 整批拒收（protocol-guard 已有前科）。

### 11.2 Q2：安全论证

- **离线爆破面**：V 与身份文件同类同参（scrypt 加密已知常量 = 教科书口令 oracle）。边际变化：oracle 从「设备绑定」（须先拿到身份文件）扩到「同步面持有」（每台设备存一份；传输有 noise；被撤销设备持有的 V 是历史口令的 oracle）。**产出不变**：爆开得口令，seed 仍需身份文件副本。裁决：可接受，参数与身份文件对齐（N=32768）；≥8 位口令下限是两案共同的短板（强度计列为独立增强，不在本案）。
- **伪造 V 的危害边界 = 仅 DoS，且自爆**：伪造 V′（攻击者口令 P′）下，用户真口令 X=P2 验不过 → 无法重封。**V 的正确性在首次使用时自证**，无需 writer 签名（设备钥可提取，签名无意义；root 签名同身份者皆可伪造）。防护策略：**保留最近已知良好 V**；新 V 本地验证失败 → 不应用、不进水位，记安全日志 `pw_verifier_mismatch` + UI 警示（攻击指征，把 DoS 转为检测）。防回放：本地水位 `p2p:pw:appliedVTs` 单调 + LWW 时序。
- **「破解后用于它处」的新增暴露**：V 爆开得口令 → 可解开任何持有的身份文件副本。与今天「拿到身份文件再爆破」产出相同，差异仅在 oracle 可得面（同步面 vs 设备面）。如实登记为可接受的适度扩大。

### 11.3 Q3：与 D′ 的叠加——ack 水位门控（D′ 的完整定义）

D′（epoch 水位踢陈旧设备）：**ikey 包裹的授予门 = 目标设备 ack 覆盖最新 V**（`pwack:{peer}.vTs >= pwv:self.changedAt`），否则 writer 暂扣新 epoch 包裹；元数据面（epoch:state/pwv/pwack）与包裹通道本身保持明文豁免，被踢设备永远握有自愈材料。

- **与 乙+V 正交可共存**：V 是收敛原语（保证口令一致），D′ 是数据面牙齿（不收敛就没新数据）。分期可行：一期 乙+V，二期 D′。
- **重大附加红利（如实报告）**：ack 门控若为**常驻策略**（非仅改密后），则冲突 B 的重配对口在数据面被关闭——攻击者持助记词（seed）换新 peerId 重配对，无 P2 ⇒ 无法 ack ⇒ 一个包裹都拿不到 ⇒ 读不到任何 epoch 数据。合法重配对在首次 unlock 时天然完成 ack（输入口令解锁即可就地算 Kverify 验证并回执），零额外步骤。**这等于不依赖 M5b 就拿到 G2 的数据面效果**（M5b 仍是身份动作面的硬关闭，两者不冲突）。
- **活性边界**：改密者丢失 + 全员陈旧时，首个完成 V 验证的设备在包裹超时未达后自行轮换（reason `"heal"`）自愈；任一已验证设备即可恢复全平面。无死锁。
- **诚实边界**：门控是 writer 侧策略——被攻陷的已验证设备可带外交出密钥（与 M3 revoked 排除同一信任模型，契约已接受）；物理提取旧 epoch 密钥仍读旧数据（§2.2）。

### 11.4 Q4：最终推荐形态与协议改动清单预估

**推荐三件套：乙（标记 + 手动重封 UX）+ V（单一口令不变式原语）+ D′（ack 水位门控）。D(a) 拒绝（被支配）；甲维持拒绝；丙被 V 流程吸收（重封必手输口令，QR 通道失去存在理由）。**

协议侧改动清单：

1. `wiki/protocol/p2p/personal-data-sync.md` 新节：`pwv:`/`pwack:` 记录线形；Kverify/Kack 派生规格（scrypt 参数 + 域分隔串）；明文豁免分类；应用侧守卫（V 自证策略 + 水位 + 授予前 MAC 校验）；heal 轮换规则；并发改密 LWW 收敛语义；golden vectors（V 构造/验证往返、Kack MAC、伪造 V 拒用、缺失/陈旧 ack 门控、无 V 旧版行为）。
2. 存储键：`pwv:self`、`pwack:{peer}`（同步）；`p2p:pw:appliedVTs`（本地水位）。
3. 内核：发布挂点（change/reset/创世/unlock 懒发布，与 after_password_change 同汇聚点）；验证+重封路径（复用 change_password 内部）；重封/unlock 后回执 ack；`maybe_grant_epoch_key` 加 ack 门控；heal 轮换；安全日志四类（`pw_verifier_published`/`pw_verified_resealed`/`pw_grant_gated`/`pw_verifier_mismatch`）。
4. 壳层：1 条新命令（验证+重封）；事件复用乙 E1 规划的 `PasswordChanged`，可选 `PasswordGated` 提示。
5. UI：乙 E2 扩展验证输入流；配对流程零改动（unlock 自动 ack）。
6. 体量预估：协议小、内核中（约 M3 S4–S6 的一半）、壳层 1 命令、UI 中小。p2p 层零改动。

## 12. 决策点（第二轮，留用户/team-lead）

1. **三件套「乙 + V + D′」采纳确认**（取代 §9 三案选择；用户单一口令目标使乙升级为基底）。
2. **D′ 是否首期交付**：推荐 V 首期、D′ 紧随其后——D′ 附带重配对闭口红利（§11.3），不做则重配对口仍待 M5b。
3. **scrypt 参数**：V 与身份文件同档（推荐，移动端单次 0.3–1.2s 已验证）vs V 专用更强参数（验证耗时线性放大）。
4. **reason 细分** `password_reset`（UX 文案「他端重置了口令」）：小项，可与 V 同期。

---

## 13. 实施拆分（E 系列终稿，2026-08-12 用户拍板后定稿）

> 拍板结论：①三件套乙+V+D′ 采纳（D 放弃不进 backlog）；②D′ 首期紧随 V；③scrypt 与身份文件同档 N=32768；④reason 细分 `password_reset` 与 V 同期。
> 派工统一走 team-lead；本表为唯一派工口径。层级标注遵循 coding-standards（纯逻辑层不碰网络，编排在 kernel 门面）。

### 13.1 reason 细分的协议影响（含一项必须修复的兼容缺陷）

- `epoch:state.reason` 枚举扩展为 `"init" | "revoke" | "password_change" | "password_reset" | "heal"`（snake_case 不变；`heal` 为 D′ 自愈轮换，E7）。
- **必须同步修复**：现状 `epoch/mod.rs::RotationReason` 无 serde 未知值兜底——M3 形态二进制收到 `password_reset`/`heal` 时 epoch:state 反序列化失败 → `get_epoch_state` 落空 → 密钥表刷新停摆（fail-closed：停在旧 effective、新密文「不解不推进」，同步停滞但**无泄密**）。修复 = 加 `#[serde(other)] Unknown` 兜底变体（未知 reason 按普通轮换处理，不影响任何语义）。
- **版本矩阵更新**（规格 §9 增行）：M3 无二进制在网（未发布），但规格必须写明——「无兜底实现收到未知 reason → epoch:state 解析失败 → fail-closed 停摆」；本批起实现带兜底，未来新增 reason 无此问题。golden vector 补一条 `reason:"password_reset"` 样例 + 一条未知 reason 容错样例。

### 13.2 E 系列任务清单

| # | 任务 | 边界（做什么/不做什么） | 涉及文件 | 验收标准 | 派给 |
|---|---|---|---|---|---|
| E1 | **协议规格 + golden vectors**（先行，全部实现的唯一事实源） | personal-data-sync.md 新增「口令校验器」节：`pwv:self` 线形（字段序逐字节固定 camelCase）、Kverify/Kack/MAC 推导伪代码、`pwack:{peer}` 线形、明文豁免分类、应用守卫（last-good/水位/MAC 校验）、门控规则（含无 V/无 ack 旧版语义）、heal 规则、并发改密 LWW 收敛、§9 矩阵增行；`code/spec/vectors/pwv.json` 全新 7 条 | `wiki/protocol/p2p/personal-data-sync.md`、`code/spec/vectors/pwv.json` | 向量逐字节可复算；规格含 §13.1 矩阵行；protocol-guard 首轮核对通过 | **protocol-guard** 起草+核对（架构师旁站答疑） |
| E2 | **纯逻辑模块 `core/src/pw/mod.rs`** | 新模块（镜像 epoch 模块形态）：`build_verifier`/`parse_verifier`/`verify_password`（scrypt→AES-GCM 公开常量）、`build_ack`/`verify_ack_mac`（HMAC-SHA256 比对）、存储读写（`pwv:self`/`pwack:{peer}` 走 put_personal/apply 通道、`p2p:pw:appliedVTs`/`p2p:pw:stale` 本地键）、`ack_covers(state)` 门控谓词、`RotationReason` serde 兜底（§13.1）。**不碰** kernel/p2p/事件 | `code/core/src/pw/mod.rs`（新）、`code/core/src/epoch/mod.rs`（仅兜底变体） | E1 向量消费测试 `pwv_vectors.rs` 全绿；单元覆盖伪造 V/MAC/水位/兜底 | **kernel-dev-m3** |
| E3 | **内核编排：发布/验票/重封/ack/heal**（契约对齐 m45 §13.1，见 §13.5 裁定） | `kernel/pw_ops.rs`（新，io_lock 内）：发布挂点四挂（`change_password`/`reset_password_session` 尾部 `after_password_change` 汇聚点、创世 init/recover、`unlock` 懒发布缺 V 时）；**验票** `verify_password_ticket(password)`（试解 V：不一致→ticket-mismatch；V 缺失/损坏→ticket-unavailable；不动文件不清标记）；**重封** `unify_password(old, new)`（`verify_session_password(old)`→invalid-password；内核复验 V→ticket-mismatch 防绕过；`identity::change_password`→set_unlocked 刷新→水位→发 ack→清 stale→`PasswordUnificationDone`；reason=password_reset 记安全日志 `password_unified_after_reset`）；**状态查询** `password_unify_status()`（锁定态可调：stale 标记 + V 元数据，不含密文）；`maybe_ack_on_unlock`（unlock 后 V 覆盖则自动 ack）；`maybe_heal`（本机已验证但缺当前密钥，验证后 24h 未达 → `rotate(Heal)` + 重发 V，24h 为防并发 heal 竞态阈值，写死）。**不做** UI/壳层 | `code/core/src/kernel/pw_ops.rs`（新）、`identity/profile.rs`/`identity/login.rs`/`recovery_ops.rs`（挂点各 ≤10 行） | 集成测试：改密→对端验票→重封→ack 到达→门控解除；三态错误码各自命中；unlock 懒发布/自动 ack；heal 触发；全部在 io_lock 内 | **kernel-dev-m3b**（依赖 E2 接口；可与 E2 并行开工，接口以 E1 规格为准） |
| E4 | **D′ ack 门控（改 epoch 模块 + 补发挂点）**（门控规则以 §13.5 裁定为准） | `maybe_grant_epoch_key` 与 rotate 逐设备包裹加门控（E2 谓词复用；规则：`pwv` 缺失→恒过；ack 覆盖最新 V→放行；ack 覆盖旧 V 且在 graceMs 内→放行；超 graceMs→暂扣+`pw_grant_gated`；**从未验证设备（含新配对）立即暂扣**，不吃 grace）；三处补发挂点参数接线。graceMs 默认 7 天（m45 §12.4 建议值，写死常量，可调列后续） | `code/core/src/epoch/mod.rs`、`code/core/src/kernel/inbound_dm/pdsync.rs`、`inbound_dm/sync.rs` | 测试：无 V 恒过；从未验证立即暂扣；旧验证 grace 内放行/外暂扣+日志；ack 后补发成功；revoked 排除不变 | **kernel-dev-m3**（E2 之后） |
| E5 | **事件 + 壳层命令 + 安全日志**（契约对齐 m45 §13.0/13.1，见 §13.5 裁定） | 事件三件套：`PasswordChangeObserved { rotatedAt, rotatedBy, rotatedByDevice, reason }`（reason ∈ password_change/password_reset；epoch:state 是权威，事件仅 UI 触发器）/ `PasswordUnificationDone { rotatedAt }` / `DeviceOutOfGrace { passwordChangedAt, graceMs }`（本机判定非广播）；壳层三命令：`root_verify_password_ticket({password})` / `root_unify_password({oldPassword, newPassword})` / `root_password_unify_status()`（锁定态可调，返回不含密文）；错误码三态透传（ticket-mismatch / invalid-password / ticket-unavailable）；安全日志五类（published/verified→unified/grant_gated/verifier_mismatch/password_unified_after_reset） | `code/core/src/p2p/mod.rs`、`app/src-tauri/src/commands/identity.rs`、`commands/dto.rs`、`lib.rs` | 壳层测试：三命令各三态；锁定态可调状态查询；事件 DTO camelCase 线形断言（R2 教训） | **kernel-dev-m5**（E3 接口定后可并行） |
| E6 | **前端：验票重封 UX + 标记消费**（以 m45 §13.1 契约 + F1–F10 清单为准，ui-dev 已按此 mock 开工；本行仅留接口锚点不重复设计） | 消费 E5 三事件/三命令/三态错误码；F4 验票+重封流（输旧+新 → verify_ticket → unify_password）；F6 blob 删旧+重录走 `refreshBiometricSecret` 单点 helper（m45 §11.2 纪律）；reason=password_reset 警示分支（F5）；D′ 水位外一次性提示（F8） | 见 m4-m5-mobile-plan §13.2 | 见 m45 F1–F10 验收列 | **ui-dev**（已在跑） |
| E7 | **测试计划与补全** | 内核：E2 单测 + E3/E4 集成（双内核 ack 门控端到端、伪造 V 拒用、水位回放、heal、旧版无 V 语义）；壳层三态；前端 E6；golden vectors 消费 | `code/core/tests/kernel_pw*.rs`（新）、`pwv_vectors.rs`、`kernel_epoch.rs` 扩面 | 全绿 + reviewer 对号 §13.2 验收列 | **tester**（E2/E3/E4 落地节奏跟进） |
| E8 | **文档回填 + 评审闭环** | 本方案 §13 状态回填「实施完成」、m3-epoch-rotation-plan 冲突 B 段补「D′ 常驻门控关闭重配对数据面口」注记、device-trust-and-biometric 状态行 | wiki | reviewer 全量评审通过 | 架构师（m3）+ **reviewer** |

**依赖与并行**：E1 先行（一切的事实源）→ E2 与 E3 可并行（接口=E1 规格）→ E4 依赖 E2 → E5 依赖 E3 接口 → E6 依赖 E5 命名 → E7 穿插 → E8 收尾。E2+E3+E4 总面 ≈ M3 S4–S6 的一半；p2p 层零改动。

**交 reviewer 的重点复核项**（预审提示）：①Kverify/Kack 推导与 E1 向量逐字节一致；②门控旧版语义（无 V 恒过）不可回归；③重封后 set_unlocked 会话口令/密钥刷新（change_password 既有坑的同型）；④事件 DTO camelCase（R2 教训）；⑤heal 不引入第二 V 并发源之外的活性风险。

### 13.5 契约对齐裁定（2026-08-12，team-lead 提请，架构师裁定）

**裁定：内核/壳层契约全面对齐 m4-m5-mobile-plan §13.0/13.1**（两命令 + 锁定态状态查询 + 三事件 + 三态错误码），本节 E3/E4/E5/E6 已按此回填。理由：

1. **两命令分离是三态错误码的前提**：`ticket-mismatch`（与设密设备新口令不一致）与 `invalid-password`（本机旧口令错误）必须分开校验新/旧口令才能区分；单命令把两次校验折叠成一次调用，错误空间无法拆分，「三段式文案」无承载。且验票命令「不动文件、不清标记」的纯查询语义，让验票失败零副作用——单命令做不到。
2. **锁定态状态查询**（`root_password_unify_status`）支撑登录页常驻条（F3）；本文 §8 初稿的单命令只覆盖解锁态 UX。
3. **m45 的 `{oldPassword, newPassword}` 显式双参优于本文初稿的「旧口令取会话」**：状态无关（锁定后重进仍可用），不依赖会话口令在场；本文的小 UX 优化（只输一次新口令）不构成保留单命令的技术理由。
4. **改动成本单向最小**：ui-dev 已按 m45 §13.1 mock 开工（F1–F8 在跑）。

**语义对齐钉（E1 规格必须逐字钉住）**：

- **时戳同源**：口令驱动的轮换，`pwv:self.changedAt == epoch:state.rotatedAt`（同一 now_ms）；ack 的 `vTs` 引用 `changedAt`。防双钟漂移。
- **epoch:state 不加 `passwordChangedAt` 字段**（m45 §13.3 文中的提法作废）——口令元数据以 `pwv:self` 为唯一事实源；epoch:state 仅按 §13.1 扩展 reason 枚举。事件 `PasswordChangeObserved` 的载荷字段由内核从两处装配。
- **键形以本文为准**：校验器 `pwv:self`、回执 `pwack:{peer}`、水位 `p2p:pw:appliedVTs`、标记 `p2p:pw:stale`；m45 §13.3 的 `security:pw-verifier` 提法作废。
- **D′ 门控规则（对 m45 graceMs 语义的细化，已同步 m45）**：`graceMs`（默认 7 天）只适用于**曾验证设备**（ack 覆盖某个旧 V）；**从未验证设备（含新配对/重配对）立即暂扣、不吃 grace**——否则 grace 窗口会重新打开冲突 B 的重配对数据面口（§11.3 红利在 grace 内也保持关闭）。合法新设备首次 unlock 输口令即自动 ack，即时解除，无 UX 代价。
- **heal 与 grace 解耦**：heal 的 24h 是「已验证但密钥未达」的防并发竞态阈值；graceMs 7 天是「曾验证设备」的门控水位。两个参数不同用途，各自写死默认值，可调性列后续。

**m45 §12.4 决策点②（graceMs 默认 7 天）**：2026-08-12 team-lead 转达用户追认——graceMs 默认 7 天（含细化：仅适用曾验证设备；从未验证设备含新配对/重配对立即暂扣不吃 grace；heal 24h 与 graceMs 解耦）。**最终决定，无未决项，契约面冻结。**

### 13.6 裁定：D2 pseudoack 威胁模型与 ack 可信锚（2026-08-12，reviewer 打回项）

**背景**：reviewer 内核评审 🔴D2——`should_gate` 初版直接采信 `pwack:{peer}` 的 `vTs >= pwv.changedAt` 即 Pass；ack 经 pdsync 通用 LWW 落库、无 MAC 校验（`verify_ack_mac` 无生产调用点）。同 root 被撤销/被攻陷设备伪造 `pwack:{自己}` 塞任意 vTs → writer 门控恒 Pass → 拿到新 epoch ikey。🟠1（pwv 入站无防伪造分支）同根，一并裁定。

**威胁建模（裁定的问题一：同 root 自设备能否伪造另一自设备的 ack？）——能。** ack 是 pdsync 明文豁免记录，同身份设备共享根签名管道，任何一台都能向任何键写任何值；设备钥签名不构成门槛（设备私钥与 sled 同盘可提取）；同身份合谋泄露密钥本就出带外（M3 信任模型，契约已接受）。**结论：ack 记录本身永远不可信；可信的只能是「口令知识证明（MAC）+ writer 本地单调状态」。**

**裁定模型：ack 可信锚（方向①的完整形态，非把 verify_ack_mac 硬接进 should_gate）**：

1. **可信锚 = writer 本地键 `p2p:pw:lastVerifiedVTs:{peer}`，只在 MAC 校验通过时单调推进**（已有键，语义升级）。新增纯逻辑 `verify_and_anchor_ack(storage, peer, kverify, now_ms)`：读 `pwack:{peer}` → `derive_kack(kverify)` → `verify_ack_mac` → 通过则 `lastVerifiedVTs = max(现有, ack.vTs)`；失败不写任何状态（伪造 ack 的最大危害 = 触发一次失败的 MAC 校验，零污染）。
2. **`should_gate` 改为只读可信锚，ack 记录退出判定**：Pass ⇔ `lastVerifiedVTs >= pwv.changedAt`；曾验证 ⇔ `lastVerifiedVTs > 0` 且 grace 从 **`lastVerifiedVTs`** 起算（非 `ack.vTs`——伪造大 vTs 推高 grace anchor 的次生洞同根关闭）；从未验证 ⇔ `==0` → Gated。重放旧合法 ack 无害（vTs 语义自带单调，旧 ack 不覆盖新 V）。
3. **Kverify 可得性（裁定的问题二：离线/不持口令的 writer 门控如何成立）**：**不存在「离线 writer」**——writer 角色只在解锁态承担（pdsync 仅解锁态运行、`lock` 必 `stop_p2p`），解锁即持会话口令（生物识别解锁亦从芯片取回口令）。Kverify = `scrypt(会话口令, pwv.salt)` 在门控检查点现派（每检查点一次 scrypt，与 unlock 同级成本；pwv.salt 在存储中），**永不落盘**，会话内存与口令同生命周期。分层：纯逻辑新增 `verify_and_anchor_ack` + 改造 `should_gate`；kernel 门面（pw_ops/epoch_ops）从会话派 Kverify 传入——不污染纯逻辑层签名以口令，而是以派生密钥入参。
4. **锚定时机（双钩子，幂等）**：①pdsync-data 批尾钩子——本批合入 `pwack:` 键后逐条 `verify_and_anchor_ack`（与 `try_refresh_keys` 同型，解锁态保证口令在场）；②门控判定前兜底——rotate/maybe_grant 内对 `ack.vTs > lastVerifiedVTs` 的设备先试锚定（防「ack 到了钩子未跑」时序窗）。锁定期间到达的 ack 在下次解锁后锚定，ack 是持久记录无丢失。

**🟠1（pwv 入站防伪造）同根模型**：

1. `handle_pdsync_data` 加 `pwv:self` 专用前置分支（device: 粘性同型）：解析失败 → continue 不推进 pmeta（M2 裁决 A 惯例）；水位单调（`changedAt > appliedVTs` 才接受）；**未来 ts 拒收**（`changedAt > now + 10min` → 拒——伪造者要推高水位必须用未来 ts，合法 V 的 changedAt≈当前时刻不受反熵延迟影响；与 DM 信封新鲜度窗口同型约束）。缺此条，伪造 V（changedAt=9e15）推死水位 → 真 V 永被水位挡 → 不可自愈的 DoS。
2. **last-good 保留**：接受新 V 前把当前已验证 V 副本写 `p2p:pw:lastGoodV`（本地键）；`verify_password_ticket` 对从未成功验证的 V 失败 → 记 `pw_verifier_mismatch` + UI 警示（三段式文案③「回设密设备重改」即逃生）。**自动回退不做**（回退动作本身可被伪造 V 触发，语义复杂化；保留+警示足够），列为后续增强。
3. 不新增事件/错误码：mismatch 走安全日志 + 既有 ticket-mismatch 文案。**E5 契约零变化**（三命令三事件三态错误码全部不变）。

**对 reviewer 方向②的回应**：「ack 含 writer 可独立验证的授权证明」若指设备钥签名则不成立（同身份可提取伪造）；若指口令知识证明则就是 MAC——但光有 MAC 不够，必须配 writer 本地单调锚点（裁定模型第 1/2 条），否则伪 vTs 仍可污染判定输入。

**实施拆分（kernel-dev-m3b，E3/E4 返工）**：

| # | 内容 | 层级 |
|---|---|---|
| D2-F1 | `verify_and_anchor_ack` + `should_gate` 改可信锚模型（GateDecision 诊断字段 ack_vts→last_verified_vts） | core/pw（纯逻辑） |
| D2-F2 | kernel 编排：`derive_session_kverify`（io_lock 内，会话口令+pwv.salt）+ pwack 合入批尾钩子 + rotate/maybe_grant 判定前兜底锚定 | core/kernel（pw_ops/epoch_ops/inbound_dm/pdsync） |
| D2-F3 | pwv 入站专用分支（水位+未来 ts 拒+解析失败不推进 pmeta+lastGoodV 保留+stale 置位） | core/kernel(inbound_dm/pdsync) |
| D2-F4 | 规格 §13 增补（可信锚模型/Kverify 派生时机/双钩子/入站规则）+ pwv.json 补向量（伪 ack 不锚定/合法 ack 锚定后 Pass/伪造 pwv 未来 ts 拒收/水位回放拒收） | protocol-guard |
| D2-F5 | 测试：D2 攻击链回归（伪造 ack 不推进锚点、门控不 Pass）、合法 ack 锚定→Pass、grace 从 lastVerifiedVTs 起算、pwv 未来 ts/回放/解析失败三分支、门票三态回归 | tester |

**reviewer 复审要点**：①verify_and_anchor_ack 的单调性（锚点只增不减）；②should_gate 不再读 ack.vTs 做任何 Pass/grace 判定；③Kverify 不出会话内存（grep 无落盘）；④双钩子幂等；⑤pwv 入站分支的 fail-closed（解析失败不推进 pmeta，同 M2 裁决 A）。

**reviewer 复核确认的三条补充钉（2026-08-12，并入 D2-F1/F2/F4 验收）**：

1. **锚的单一写入者纪律（单一写入者原则）**：`lastVerifiedVTs` 全库只允许两条正当写入路径——
   - **自锚**（self）：`maybe_ack_on_unlock`（pw_ops.rs L125）与 `unify_password`（L219），前置均为 `verify_value(&pwv, 本机口令)` 通过——本机口令知识即知识证明，构造上合法，不读任何 ack 记录；
   - **远端锚**（remote）：仅经 `verify_and_anchor_ack`（MAC 校验通过才单调推进）。
   现状 epoch_ops 的「对已有 ack 的设备先补 anchor」兜底**正是无 MAC 校验的写入路径（模型漏底点）**，D2-F2 必须将其改造为 MAC 门控的兜底锚定，禁止无条件填充。除上述三处外不得出现第四个 `put_last_verified_vts` 调用点（reviewer 复审时 grep 计数 = 3）。
2. **预筛≠采信**：rotate/maybe_grant 判定前兜底以「ack.vTs > lastVerifiedVTs」做 HMAC 预筛（性能优化，避免逐设备跑 HMAC）；预筛只是决定是否试锚定，采信仍只走锚。代码注释必须写明这层（防复审误读）。
3. **未来 ts 窗口常量**：pwv 入站的未来 ts 拒收窗口**复用** `ENVELOPE_TS_WINDOW_MS`（dm_envelope.rs，10min）——同值同型（时钟漂移容忍族），单一来源防双写漂移；E1 规格注明「与 DM 信封新鲜度窗口同一常量、同一约束语义，非独立取值」。

### 13.7 裁定：QR 备份恢复 × D′ 门控的交互（2026-08-12，reviewer 提请）

**背景**：QR 恢复回归（kernel_identity::qr_backup_payload_compact_and_recoverable）稳定失败——B 经 recover_backup 恢复后是全新 keypair/新 peerId，对 A 是「从未验证设备」→ D′ 立即暂扣 → profile 记录（M3 后 profile 元数据只走 pdsync 加密面）解不开 → 头像找回断言失败。

**裁定：候选①的修正形态 + 候选②的测试/文档部分；锚写入点保持 = 3，不新增。**

1. **recover_backup 不新增独立自锚写入点**。恢复流程 `unlock_identity_and_key` 已验密（错口令拒于 L362-365），随后 login.rs L395 已调 `on_unlock_password_ops`——其自锚（pw_ops L126-133）**以「口令通过当前 pwv 验证」为前置**。这正是区分两种情形的唯一正确闸口：
   - **QR 口令 == 当前口令**（未分叉，测试的主场景）：on_unlock 自动自锚 + 自动发 ack → A 侧经 D2-F2 钩子锚定 → 授权补发 → B 拿到 epoch 密钥 → 之前「不解不推进」的 profile 记录下轮反熵重发 → **全自动收敛，零用户操作**。reviewer ①的「恢复=知识证明」直觉在此情形成立，且由既有自锚路径承载，**锚写入点保持 = 3**（自锚两处 + 远端锚一处，recover 复用 on_unlock 路径、无新调用点）。
   - **QR 口令 ≠ 当前口令**（备份后生过他端改密）：此时若给「恢复即自锚」等于向「持旧 QR + 旧口令」的攻击者无条件发新密钥——D′ 的整个拦截语义失效。**必须 gated**：本机旧口令解锁合法（本机面），敏感数据面停更，用户输新口令走 verify_ticket/unify_password 完成重封后收敛。这是有意行为而非 bug（kernel_epoch.rs:741 注释预警的同款语义）。
2. **测试修复（tester）**：同口令恢复用例从「单轮即断言」改为**反熵收敛断言**——泵同步轮次直至 B 解出 profile（ack→锚定→授权→密钥→重发→解密的完整链）；新增「旧口令 QR 恢复」用例：B 被 gated（敏感面停更）→ verify_ticket 新口令 → unify → 收敛。
3. **文档回写**：QR 备份文档（device-lifecycle/login 相关章节）补一段行为说明——「恢复设备在口令未分叉时自动重获数据密钥（无需操作）；口令已分叉时敏感数据暂缓同步，输一次新口令完成重封即恢复」。

### 13.8 裁定：QR 载荷携带 pwv（2026-08-12，tester 实测暴露 §13.7 前置假设不成立后的修正）

**背景**：§13.7 的「同口令恢复自动收敛」链在实测中卡死——QR 载荷不含 pwv（载荷=紧凑身份文件 JSON），B 恢复后无 V：`maybe_publish_on_unlock` 见 `has_v=false` 给 B **懒发布自建 V**（changed_at=恢复时刻）→ `maybe_ack_on_unlock` 水位比较 `changed_at(恢复时刻) <= appliedVTs(恢复时刻)` 早退、永不 ack → A 收不到 ack → 不锚定 → 不授权 → B 无密钥。**B 把自己当成了 V 源，分叉了**。②（不新建 V、等 pdsync 收 A 的 V）有自举死锁（appliedVTs 在 ack 前不前进，见下），采 **①QR 载荷携带 pwv**。

**为什么①的语义是正的**：QR 备份的既有语义就是「同一身份的可信转移通道」（载荷本身含助记词，物理在场可信）。多带一份 pwv = 把「A 是 V 源」的真相随身份一起转移——口令是身份的公共属性，V 是口令的校验器，载荷带 V 与带助记词同构。这正是「B 是 A 的化身」的语义，与「恢复=口令知识证明」一致。

**注入 V 的严格规则（注入式等价入站，守卫全部复用，缺一不可）**：

1. recover 把 QR 中的 pwv 写入 `pwv:self` **须经 apply 同等守卫**：水位单调（`changedAt > appliedVTs` 才接受）+ 未来 ts 拒收（复用 `ENVELOPE_TS_WINDOW_MS`）。**否则恶意构造的 QR 载荷能塞入伪造 V 推死水位**——旁路掉 D2-F3 的入站守卫。规则与 D2-F3 同一函数承载（复用，不另写注入专用逻辑）。
2. **recover 不推进 appliedVTs**（保持 0）——「applied=已验证的水位」语义不破；B 恢复后 `maybe_ack_on_unlock` 对注入的 A-V 验证口令（`changed_at(A 改密时刻) > applied(0)` 成立）→ 自锚 + ack A 的 V → A 侧锚定授权 → 收敛。
3. **B 恢复后不懒发布**：载荷已含 A 的 V，`has_v=true` → `maybe_publish_on_unlock` 早退，不分叉。QR 由无 V 旧版生成（载荷无 pwv）时 B 恢复后 `has_v=false` → 懒发布兜底——首次同步时 A 的 V（若更老/更新）经水位 LWW 裁决收敛，与「多设备各自懒发布」的既有收敛语义一致。
4. **锚写入点保持 = 3**：注入是写 `pwv:self`（apply_value），不是写 `lastVerifiedVTs`；B 的自锚仍只走 on_unlock 的既有自锚写入点。grep 计数不变（pw/mod.rs 远端锚 + pw_ops 两处自锚）。

**口令分叉情形（QR 早于他端改密）**（2026-09-08 A5 实施实测修正，原「吃 grace 收敛」表述与 D2 可信锚模型不兼容）：B 注入的 A-V 是**旧** V；B 口令 == 旧 V 口令 → verify_value 过 → 自锚到旧 V 的 changedAt + ack 旧 V——**但 A 侧可信锚以新口令会话派生的 Kverify 验 ack MAC（§13.6），旧口令签的 ack 对新口令会话不可验** → A 永不锚定该 ack → B 对 A 等于「从未验证」→ **立即暂扣、不吃 grace**（e2e 证实，行为偏安全侧）。收敛路径 = B 输新口令 unify（验票 → 重封 → ack 新 V）→ A 锚定补发 → 收敛。与「曾验证设备离线期间 A 改密」**不同构**：那台设备的旧 ack 是 A 在口令未变时已锚定过的，可信锚非零。

**②不采的理由（自举死锁）**：ack 只在 unlock 触发且 `maybe_ack_on_unlock` 要求 `changed_at > appliedVTs`；若 recover 后 B 无 V、等 pdsync 收 A 的 V，B 收 V 时 appliedVTs=0、收 V 后水位逻辑前进——但 ack 要 unlock 才跑，unlock 时 applied 已 = A-V 的 changedAt → `> applied` 仍不成立 → 还是不发 ack。需要额外 ack 触发点（收 V 后也触发），引入新状态机分支，复杂度高于①且语义不如「恢复即携带身份全貌」干净。

**实施落点**：

| # | 内容 | 层级 |
|---|---|---|
| QR-F1 | `backup_payload_qr` 序列化时把当前 `pwv`（若有）编入紧凑载荷（顶层可选字段 `pwv`，serde 缺省兼容旧 QR）；尺寸断言 <3KB 不变（pwv <200B 增量，实测载荷 <1KB，预算充裕） | core/kernel（login.rs backup_payload_qr） |
| QR-F2 | `recover_backup` 恢复时若载荷含 pwv → 经 apply 守卫（水位+未来 ts）写入 `pwv:self`，不推进 appliedVTs | core/kernel（login.rs recover_backup，复用 D2-F3 守卫函数） |
| QR-F3 | 规格回写：identity.md「二维码备份载荷」裁剪规则补「携带 pwv（口令校验器，口令的公共属性，与助记词同通道转移）」+ identity.json 向量补「载荷含 pwv 往返」样例 | protocol-guard |

> **QR-F3 补充（v2 紧凑格式，2026-08-13）**：QR 备份载荷压缩（`qr-backup-payload-compression.md`）
> 引入顶层 `v` 1→2 与 `CompactBackupFile`（`i` 内部格式从 `IdentityFile` 升级为 base64 紧凑
> 结构体）后，**pwv 注入链路不受影响**——`pwv` 是**顶层可选字段**（QR-F1 注入于信封
> 顶层 `obj["pwv"]`，独立于 `i`），`i` 内部格式改变不触及它。QR-F1 的注入规则、QR-F2 的
> apply 守卫（水位 + 未来 ts）、QR-F4 的收敛断言均保持不变，仅 `i` 内容升级为 v2 紧凑格式；
> `v:1` 与 `v:2` 的 `backup_payload_qr` 顶层均按需携带 `pwv`。
| QR-F4 | tester：同口令收敛用例的 B 侧前置断言改为「恢复后 pwv==A 的 V、无自建分叉 V」+ 分段断言链（§13.7 + reviewer 补强）照跑；新增「旧版无 pwv QR 恢复 → 懒发布兜底 → LWW 收敛」用例 | tester |

### 13.9 裁定：恢复时设备标识（peerId）时序（2026-08-12，tester 实测 ack 用 local-node 导致收敛卡死）

**背景**：QR 收敛测试卡在 A 锚推进——B 恢复时 `recover_backup` 自动跑 `on_unlock_password_ops → maybe_ack_on_unlock`，但此刻 `sync_node_id()` 仍回退 "local-node"（`persisted_sync_node_id`，doc_ops.rs:37-51：无持久化 keypair 时回退），ack 记录 `pwack:{local-node}`；而 A 侧锚键/包裹键用的是 B 真实 peerId（`ikey:{epoch}:{writer}:{recipientPeer}` 的 recipient 与 `devicePubKey`=libp2p 公钥对应）。标识错位 → A 永不锚定。

**这不是测试环境特有的根因**：任何「恢复时设备持久化 keypair 尚未生成」的场景（全新安装 QR 恢复、清数据重配对、测试 MemoryStorage）都会命中。修复必须落在实现时序上，不是测试迁就。

**裁定：采 ② 的变体——恢复/配对路径在 `on_unlock_password_ops` 之前确保设备身份（keypair）就绪，使 ack 用真实 peerId。不采 ①（延迟 ack 到 p2p 启动），不采 ③（换标识体系）。**

理由：

1. **①（延迟 ack 到首次 p2p 启动）被否**：恢复即收敛是 §13.7 裁定的目标行为（同口令 QR 恢复零用户操作自动重获密钥）；延迟到「p2p 就绪后首次 unlock」把收敛变成依赖用户再次手动 unlock 的动作，且 p2p 启动与 unlock 的相对时序在移动端/桌面端不保证，引入「收敛时机不确定」的新不可测面。ack 本就无法在 p2p 未就绪时送达的说法成立，但**正确解法是让标识在 ack 前就绪，而不是把 ack 推迟到标识就绪之后**——前者消根因，后者绕症状。
2. **③（换持久化 root 派生 id）被否**：锚键/包裹键/DeviceRecord 三者当前统一用 libp2p peerId 作设备标识（`devicePubKey` 就是 libp2p 公钥、包裹 DH 用设备私钥、黑名单按 peerId），换体系动的是整套设备身份模型（M2/M3 已冻结），为一个时序问题重构标识体系是过度设计，且 A/B 双侧一致性改造成本远超时序修复。
3. **②变体的形态**：`recover_backup`（以及 `pair_new_device` 同型入口）在调 `on_unlock_password_ops` 前，若 `persisted_sync_node_id` 将回退 local-node（即 `P2P_IDENTITY_PRIVATE_KEY` 缺失），先 `get_or_create_libp2p_keypair` 生成并持久化 keypair + 更新 `sync_node_cell` 为真实 peerId，再走 on_unlock。**这使 ack 的 peer 标识 = 真实 peerId，A 侧锚键匹配**。`get_or_create_libp2p_keypair` 本就幂等（identity_store.rs:50，已持久化则直接加载），调用安全。

**边界确认**：

- **测试与真实同根**：测试 MemoryStorage 无持久化 keypair 命中 local-node，与真实「全新安装恢复」同根——修复后者即修前者，无测试迁就。
- **keypair 早持久化无害**：恢复设备本就需要 p2p 身份才能同步；提前到恢复流程生成只是把「start_p2p 时才生成」前移到「恢复时生成」，身份语义不变（仍是这台设备的独立 keypair）。
- **sync_node_cell 更新**：mod.rs:382-386 注释已写明「p2p 启动后更新为 peerId」——恢复路径复用同一更新点（`start_p2p` 148-150 同型），不引入第二套 cell 更新逻辑。

**实施落点**：`recover_backup`（login.rs）在 `set_unlocked`/on_unlock 前加「确保设备身份就绪」步骤（keypair 生成持久化 + sync_node_cell 刷新）；`pair_new_device` 同步检查同款时序。**kernel-dev 落**。tester 复跑收敛链：B 恢复后 ack 的 deviceId 应 = 真实 peerId（非 local-node），A 侧 `lastVerifiedVTs(B_peer)` 推进。

### 13.10 裁定：「QR 恢复豁免 D′ 门控」诉求（2026-08-12，team-lead 转达用户诉求）

**用户诉求**：二维码恢复是独立身份转移通道，恢复设备应直接拿到数据密钥，完全不受 D′ ack 门控影响。

**裁定：维持方案 B（门控 + 修 pdsync 同步），方案 A（QR 携带 epoch 密钥）否决；无「数据面豁免门控」的细化空间。**

**① 误区拆解——「直接拿到数据密钥」在密钥派生模型下不存在。** 恢复设备 B 要解的 epoch 数据，其密钥是 `ikey:{epoch}:{writer}:{recipientPeer}` 包裹的随机 32B 密钥（§13.2/§5.2），**与身份（seed/口令）正交**——这正是 M3 决策点 1 修正的核心：密钥不派生自身份（否则持 seed 的被撤销设备可自派生），而是随机生成 + 设备 DH 逐设备分发。因此「恢复身份 ⇒ 自动拥有数据密钥」密码学上不成立：QR 转移了身份，但身份不蕴含密钥。**A 侧的「是否授予」决策点（即门控）是密钥分发模型的必然产物，不是可拆掉的附加层。** 任何「恢复即免授予拿密钥」的设计都等价于「密钥可从身份/QR 派生」，即回到 M3 否决的 KDF 模式。

**② 方案 A（QR 携带 epoch 密钥）否决，两条独立理由：**

1. **破坏 epoch 轮换的存在理由**。epoch 密钥会轮换（撤销/改密触发）；QR 是某个时刻的快照，只能携带生成时刻的当前密钥。改密/撤销后新密钥**无法经旧 QR 分发**——恢复设备拿到的永远是过期密钥，对「新数据」依然解不开。要让 QR 始终有效，要么密钥不轮换（否定 M3），要么每次轮换重新生成 QR（QR 沦为消耗品，物理备份意义尽失）。
2. **QR 威胁面升级**。QR 载荷当前含助记词（身份），已是高价值目标；再塞 epoch 密钥则「拿到 QR = 拿到身份 + 全部数据明文密钥」，物理备份从「身份凭据」升级为「完整数据明文备份」。而 QR 常以截图/拍照/打印形式存在，留存面广、无 at-rest 保护。等价于把 §2.2 已声明的「物理安全边界」主动扩大到「一份 QR 即全量明文」。

**③ 「某些数据面豁免门控」不成立——豁免即泄露。** 门控的意义是让「未验证/未授权设备」解不开敏感数据；若某类数据面对恢复设备豁免（明文或弱密钥下发），该类数据对被门控的攻击者同样可读——豁免是全局削弱，不是定向优待。合法恢复设备（正确口令）在方案 B 下本就零操作自动收敛（§13.7-13.9 修复后），**豁免对合法用户无增量收益，对攻击者是实打实的口子**。

**④ 当前卡点定位**：B 有 ack 但 A 收不到是 **pdsync 同步断点**（已转 kernel-dev-m3b 排查），属方案 B 正常路径的实现 bug，非架构问题。修好同步即通，无需拆架构。
