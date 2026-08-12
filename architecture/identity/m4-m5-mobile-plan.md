# M4/M5 实施方案：生物识别解锁与延迟恢复通道（移动端）

> 状态：设计定稿（2026-08-12，架构师），决策点已拍板（2026-08-12 team-lead，§8），待派工实施。
> 契约：[device-revocation-and-recovery-contracts](device-revocation-and-recovery-contracts) §1（生物识别解锁）、§3（延迟恢复通道）。
> 关联：[device-trust-and-biometric](device-trust-and-biometric) §2（安全模型依据）、[m1-m2-implementation-plan](m1-m2-implementation-plan)（M1/M2 已落地，本文大量复用其先例）、[coding-standards](../../review/coding-standards)（分层与收敛点）。

## 1. 问题定义与范围

**要解决**：
- M4：移动端日常解锁改为生物识别释放芯片内口令（免输密码）；特征库变更即失效回退密码；高危操作（改密码/看助记词）无任何生物识别通道。
- M5：「忘密码 + 忘助记词 + 仍有已授权设备」的逃生门——生物识别发起 → 全员广播 → 24h 延迟窗任一设备可否决 → 到期再次生物识别确认 → 原地重置密码。

**不解决（如实标注）**：
- PC 端生物识别（无系统级统一语义，契约已定 PC 不做；PC 的 `biometric_*` 命令恒返回 `unsupported`）。
- iOS 实现：当前仅 Android 构建链验证过。命令语义按平台无关设计，iOS（Keychain `biometryCurrentSet`）列为后续包。
- M5 的 `pair_new_device`（免密配对新设备）：状态机与消息协议按双 op 设计，但免密配对投递通道本身是独立的协议工程（新配对线形 + golden vectors），列为 M5b 后续包；本期 M5a 只让 `reset_password` 走完全链路（§8 决策点 1）。
- 系统级（OS 通知栏）推送：同 M1，本期只做应用内提示。

## 2. 现状（已验证的代码锚点，2026-08-12 核）

- **信封与入站先例**：`KIND_DEVICE_NOTICE = "system/device-notice"`（`core/src/kernel/dm_envelope.rs:43`）；入站分支 `inbound_dm.rs:545` → `inbound_dm/notice.rs`（纯校验 + 发事件、零副作用）；golden vector 消费 `code/spec/vectors/dm_envelope.json` + `code/core/tests/dm_envelope_vectors.rs`。
- **事件桥**：`P2pEvent` serde 相邻标签 `{kind, data}`（`p2p/node/mod.rs:155`），`lib.rs:53 spawn_p2p_event_forwarder` 透传新变体无需改动；前端 `api/types.ts P2pEventDto` 联合 + `App.vue:510 listenP2pEvents` 分支 + `stores/device-notices.ts`（localStorage 持久化 + 幂等去重）先例完整。
- **自设备寻址**：`dm_delivery/addressing.rs::list_self_device_peer_infos`（已含 revoked 过滤 + 本机排除），`Kernel::broadcast_device_sync`（`dm_delivery/device_sync.rs`）为「命令触发的自设备广播」先例。
- **安全日志**：`DeviceService::append_security_log`（`device/mod.rs:380`，键 `security:log:{ts}:{kind}:{deviceId}`，本地 append-only 不进 pdsync）+ `Kernel::security_log_list`（`device_ops.rs:228`）+ 壳层 `security_log_list` 命令均已落地。
- **会话口令**：内核解锁会话缓存口令与 v2 封装密钥（`identity/mod.rs:399 set_unlocked`）；`change_password`（`identity/profile.rs:37`）验旧密 + 重封 + 刷新会话——M5 重置密码复用其后半段。
- **认证 UI**：`RootGate.vue` 状态机（register/add/recover/login/switch）、`LoginPage.vue`、`RecoverPage.vue`（单流程助记词 + PC 死路文案 `isMobileLayout` 分流已存在）、`SecurityModule.vue`（修改密码 + 自动锁定两项，`spark.settings.*` localStorage 先例）。
- **原生层先例**：`android_activity.rs` JNI（MainActivity `external fun nativeSetActivity` 注册实例 → Rust 持有 GlobalRef 回调）；`gen/android/` 工程入库维护（MainActivity.kt 已有定制）；minSdk 24，gradle 依赖表无 `androidx.biometric`。
- **生物识别**：`Cargo.toml` 无任何 biometric 插件；内核接口零改动需求（契约 §1.2）。

## 3. M4 设计：生物识别解锁

### 3.1 选型核实结论（官方插件不满足契约，需等效封装）

`tauri-plugin-biometric`（官方，plugins-workspace）**仅两个命令**：`status()`（可用性探测）与 `authenticate(reason, options)`（纯认证弹窗，返回成功/失败）。**无 Keystore/Keychain 口令存取能力，无任何 `setInvalidatedByBiometricEnrollment` 语义**（密钥生命周期管理不存在，因为其根本不持有密钥）。契约 §1.1 的「只释放系统芯片里存的口令 + 特征库变更即失效」两条硬约束它都不满足。

契约已预留「或等效封装」，采**自写 Kotlin 薄层 + JNI 桥**，理由：
- 仓库已有完全同型的原生扩展先例（`android_activity.rs` + `MainActivity.kt` external fun），不引入 Tauri 插件工程结构（新 crate + 插件 gradle include + 权限集配置）那套重框架；
- 安全语义必须逐行可控（密钥参数、失效行为、错误映射），第三方封装反而要再审一遍。

**工作量评估**：Kotlin 助手 ~250 行 + Rust JNI 桥 ~150 行 + 壳层命令 ~120 行 + gradle/manifest 各一行。属中小工程，风险点在 BiometricPrompt 线程模型（§3.3）与厂商 ROM 行为差异（真机清单 §10 覆盖）。

### 3.2 Android 原生层（Kotlin）

新文件 `gen/android/app/src/main/java/com/spark/desktop/BiometricKeystoreHelper.kt`：

- **Keystore 密钥**：alias `spark_bio_gate_v1`，AES/GCM/NoPadding；`setUserAuthenticationRequired(true)` + `setInvalidatedByBiometricEnrollment(true)`（API 24+ 可用，minSdk 24 满足）+ API 30+ `setUserAuthenticationParameters(0, AUTH_BIOMETRIC_STRONG)`（每次使用必须当场认证，无时效窗）。**只要用户新增/删除指纹或人脸，该密钥即永久失效**（`KeyPermanentlyInvalidatedException`）——契约 §1.1 第三条的实现点。
- **存取**：store = 构造加密 Cipher → BiometricPrompt(CryptoObject) 认证 → 加密口令 → `iv‖ciphertext` base64 落 SharedPreferences（private）；载荷为 JSON `{rootId, password}`（per-identity 标签，见 §3.6）。
- **unlock**：读 blob → 构造解密 Cipher → BiometricPrompt(CryptoObject) → 解密返回口令明文。
- **status**：`BiometricManager.canAuthenticate(BIOMETRIC_STRONG)` + blob 存在位 → `{ available, enrolled, hasSecret }`。
- **delete**：删 Keystore key + 清 blob（幂等）。
- **错误映射**（Kotlin → Rust 字符串，前端按此映射文案）：`unsupported`（无硬件/API 不支持）、`not-enrolled`（系统未录入生物特征）、`no-secret`（芯片无口令）、`user-cancelled`、`auth-failed`（识别未通过）、`lockout`（尝试过多系统锁定）、`key-invalidated`（特征库变更/密钥失效）。

`MainActivity.kt`：`onCreate` 中实例化 helper 并 `nativeSetBiometricHelper(helper)`（镜像 nativeSetActivity 先例）。Manifest 加 `android.permission.USE_BIOMETRIC`；app `build.gradle.kts` dependencies 加 `androidx.biometric:biometric:1.1.0`。

### 3.3 Rust JNI 桥（`app/src-tauri/src/biometric_android.rs`，cfg android）

镜像 `android_activity.rs`：`static HELPER: Mutex<Option<(JavaVM, GlobalRef)>>` + `Java_..._nativeSetBiometricHelper` 注册出口。Rust 调 Kotlin 方法为**同步 JNI 调用**：Tauri 命令跑在命令线程（非 Android 主线程），Kotlin 侧 `runOnUiThread` 弹 BiometricPrompt + `CountDownLatch.await(timeout=2min)` 等回调——不阻塞主线程、无死锁；用户不操作最长挂 2 分钟后按 `user-cancelled` 返回。桌面构建整个模块 cfg 剔除，命令直接返回 `unsupported`。

### 3.4 壳层命令（`commands/biometric.rs` 新文件，lib.rs 注册）

不进内核（契约 §1.2：内核接口零改动）——四个命令全是壳层/JNI 直通：

```
biometric_status()                       -> { available, enrolled, hasSecret }   // 桌面恒 unsupported
biometric_store_password({ password })   -> { success }                          // 壳层先验会话口令（§3.5）
biometric_unlock()                       -> { password }                         // 兼作「在场证明」仪式
biometric_delete()                       -> { success }
```

### 3.5 验密码门控：内核新增小查询

开启生物识别需先验密码（契约 §1.2），但前端不该为「验证」去调用有副作用的命令。新增内核门面 `Kernel::verify_session_password(&self, password: &str) -> Result<bool>`（`identity/profile.rs` 旁）：要求解锁态，与会话缓存口令比对，零副作用。壳层 `biometric_store_password` 内部先调它，不通过返回 `invalid-password`——**口令明文只在 JS→壳层→内核之间流转，不落任何存储，也不进芯片前未经内核背书**。

### 3.6 前端链路

- **设置项**：`spark.settings.biometricUnlock`（localStorage，默认关）。芯片 blob 载荷带 `rootId` 标签（§3.2）：多账号设备上切换身份后，blob 属上一身份——unlock 解密后校验 `rootId == 当前活动身份`，不符按 `no-secret` 处理（自动关闭设置项），杜绝「拿 A 的口令试 B 的锁」。此为契约该键的语义补注（键名不动）。
- **开启/关闭**（`SecurityModule.vue` 新增「生物识别解锁」项，仅 `isMobileLayout` 渲染）：开启 = 输入当前密码 → `biometric_store_password`（内核验密 + 芯片写入，一次系统弹窗）→ 置设置项；关闭 = `biometric_delete` + 清设置项。`biometric_status` 三项任一不满足时条目置灰说明。
- **LoginPage**：`onMounted` 若设置项开且 `hasSecret` → 自动调 `biometric_unlock` → 成功取回口令 → 走既有 `emit('login', password)`（RootGate `handleLogin` 零改动）；`user-cancelled` 静默落回密码框（并留一个「使用指纹/人脸」手动重试按钮）；`key-invalidated`/`no-secret` → `biometric_delete` + 关设置项 + ElMessage「生物识别已失效，请用密码登录后可重新开启」。
- **口令保鲜**：密码登录成功且设置项开时，后台 `biometric_store_password` 重存一次（覆盖改密后旧 blob 失配的死路）；`SecurityModule` 改密成功后若设置项开，用新密码同样重存（再弹一次系统认证，用户预期内）。
- mock/降级：非 Tauri 环境 `biometric_status` 守卫返回 `available:false`，全部入口不出现（coding-standards §4.4）。

### 3.7 PC 端行为

`biometric_*` 四命令桌面构建返回 `unsupported`；SecurityModule 不渲染该项；LoginPage 无入口。契约 §1.2 PC 口径不变。

## 4. M5 设计：延迟恢复通道

### 4.1 状态机与持久化（内核持有）

新模块 `core/src/recovery/`（纯逻辑层，`RecoveryService` 无状态静态方法，泛型 `<S: StorageBackend>`，时间注入——对齐 coding-standards §3.1）；内核编排在 `kernel/recovery_ops.rs`。

持久化键（全部本地、不进 pdsync，沿 `security:` 前缀先例）：

| 键 | 值 | 说明 |
|---|---|---|
| `security:recovery:pending` | `{ requestId, op, deadline, initiatedAt, vetoed, state }` | 单槽：本机作为**发起方**的进行中/最近终态记录 |
| `security:recovery:seen:{requestId}` | `{ op, fromDevice, localArrivalMs, windowMs, vetoed, committed }` | 本机作为**接收方**见到的请求（时钟安全判定数据源，§4.4） |
| `security:recovery:veto:{requestId}` | `{ vetoedAt, fromDevice }` | 否决墓碑：veto 先于 initiated 到达的乱序兜底（fail-safe） |

状态机（契约 §3.1 原样）：`idle → pending(delay_deadline, op) → committed / rejected`；before-deadline 确认报 `TooEarly`；`op ∈ { reset_password, pair_new_device }`（pair 本期内核层收 `UnsupportedOp`，见 §8 决策点 1）。终态记录保留供 status 展示，下次 initiate 覆盖。

requestId 生成：`"rc" + rand 16 字节 hex`（core 已有 `rand`，沿 `generate_org_secret` 同型，不引 uuid 依赖）。

### 4.2 消息协议（先协议规格，golden vectors 先行）

复用 DM 信封，新增 kind（`dm_envelope.rs`，对齐契约 §3.2 的 `type`）：

```
KIND_RECOVERY = "system/recovery"   // from == to == 本身份 rootId（自设备管道）
body initiated: { kind:"initiated", op, requestId, deadline, fromDevice }
body vetoed:    { kind:"vetoed",    requestId, fromDevice }
body committed: { kind:"committed", op, requestId, fromDevice }
```

- 规格落点：`wiki/protocol/p2p/p2p-dm.md` §19 表新增一行 + `code/spec/vectors/dm_envelope.json` 追加三条 golden vector（三 kind 各一，`dm_envelope_vectors.rs` 自动消费）。
- **不加限流豁免**（`dm_kind_is_rate_limit_exempt`）：三消息全生命周期各发一次，1s 桶无冲突（与 device-notice 同口径裁决）。
- 广播投递：发起/否决/生效均枚举 `list_self_device_peer_infos`（revoked 已被过滤、本机排除）逐目标 `build_dm_envelope` + `node.dm_direct`，内核侧照 `broadcast_device_sync` 先例实现 `broadcast_recovery(body)`。best-effort 不补投（契约接受：否决窗内离线设备错过 veto 无妨——否决是 receiver-side 便利，发起方 confirm 只信本机收到的 veto）。

### 4.3 入站分支（`inbound_dm/recovery.rs` 新文件 + `inbound_dm.rs` dispatch）

校验口径（核实结论，回答任务书之问）：三条消息全走自设备 DM，信封 `from == to == me`；「哪台设备」由 `body.fromDevice`（peerId）区分。「任一已授权设备可 veto」的「已授权」由三层承载，**无需逐消息再验设备清单**：
1. 信封验签 = 持根私钥（同身份设备共享私钥，互相冒充无增益——device-notice 同型裁决）；
2. 连接层黑名单（M2）已断 revoked 设备，其消息物理到不了；
3. `fromDevice` 非空即可信源标注，仅用于日志/展示。

方向性原则：**veto 采 fail-safe（宁收不错杀），initiated/committed 采 fail-closed（严校验）**——多记一个否决只会让用户多一次确认，漏记一个否决直接是安全事故。

- `initiated`：`from == me` → body 四字段齐 + `op` 合法 + `deadline` 正数 → 写 seen 记录（幂等：同 requestId 已存在则跳过重算）→ 若已有 veto 墓碑则置 `vetoed=true` → `P2pEvent::RecoveryUpdated` + 安全日志 `recovery_initiated`（actor=fromDevice）。
- `vetoed`：`from == me` → requestId 非空 → **无条件写 veto 墓碑**（乱序兜底）→ seen/pending 命中者置 `vetoed` → `RecoveryUpdated` + 安全日志 `recovery_vetoed`。幂等（重复 veto 静默 ok）。
- `committed`：seen 命中置 `committed` → `RecoveryUpdated` + 安全日志 `recovery_committed`（actor=fromDevice）。未知 requestId 静默 ok（补投场景无意义但不报错）。

### 4.4 时钟安全判定算法（契约 §3.2「各设备本地时间独立判定」落地）

- 消息不另带时钟字段：`window = deadline - 信封 ts`（均为发起方本地时钟），接收方 clamp 到 `(0, 7d]`（窗口非法按 7d 上限截断并照常记录——展示用，不影响安全）。
- **接收方否决窗口** = `localArrivalMs + window`（本机时钟独立起算，不信对端 deadline）；`root_recovery_veto` 内核侧校验 `now <= localArrivalMs + window`，窗外 veto 拒绝（`VetoWindowExpired`）。
- **发起方确认判定** = `now >= pending.deadline`（deadline 本来就是自己时钟，无信任问题）+ `pending.vetoed == false` + veto 墓碑不存在。
- 各设备 seen 记录即「本地到达时间」的落点（§4.1 表）。

### 4.5 命令契约（契约 §3.3 + 两处补注）

```
root_recovery_initiate({ op, delayHours? }) -> { success, requestId, deadline }
root_recovery_status()                      -> { state, requestId?, op?, deadline?, vetoed?, readyToConfirm? }
root_recovery_confirm({ requestId, newPassword? }) -> { success }
root_recovery_veto({ requestId })           -> { success }
```

**契约补注 1（initiate 增 `delayHours?`，2026-08-12 lead 拍板，契约 §3.3 已回写）**：延迟窗设置 `spark.settings.recoveryDelayHours` 是前端 localStorage，内核不读前端存储（分层）——由壳层/前端读设置后透传；缺省内核按 24h。语义与契约一致（默认 24h、本机可配），仅参数路径显式化。
**契约补注 2（confirm 增 `newPassword?`，2026-08-12 lead 拍板，契约 §3.3 已回写）**：`reset_password` 生效需要新口令，confirm 时由 UI 一并收集（≥8 位，内核复用 `check_password` 强度校验）；`pair_new_device` 时忽略。契约签名 `{ requestId }` 是其子集。

内核语义（`kernel/recovery_ops.rs`，io_lock + 解锁态要求——status 例外，允许锁定态只读，供 RecoverPage 展示进行中的恢复）：

- `recovery_initiate`：解锁态 + 无 pending 非终态记录（有则 `RecoveryPending`）→ 生成 requestId/deadline → 写 pending → 安全日志 `recovery_initiated`（actor=local）→ `broadcast_recovery(initiated)`。**生物识别前置在壳层**：前端先 `biometric_unlock()` 仪式通过再调本命令（契约 §3.3 原口径；内核以「解锁态」为硬门槛，芯片能释放口令本身即「持机人 + 芯片口令」双要素证据）。
- `recovery_confirm`：解锁态 + pending 命中 + requestId 一致 → `now < deadline` 报 `TooEarly` → veto 标记/墓碑命中：置 rejected + 安全日志 + 报 `RecoveryVetoed` → op==reset_password：`newPassword` 必填 → 内核新方法 `reset_password_session(new_password)`（见下）→ 置 committed + 安全日志 + `broadcast_recovery(committed)`。壳层前置：再次 `biometric_unlock()` 仪式（前端编排，先仪式后命令）。
- `recovery_veto`：解锁态（需签名广播）+ 本机 seen/pending 命中 requestId（未知报 `RecoveryNotFound`）+ 窗口内（§4.4）→ 置标记 + 写墓碑 + 安全日志 + `broadcast_recovery(vetoed)`。发起方 veto 自己的请求 = 「取消」，同路径天然支持。
- `recovery_status`：读单槽 pending → `{ state, ..., readyToConfirm = pending && now>=deadline && !vetoed }`。

**`Kernel::reset_password_session`**（`identity/profile.rs`，复用 `change_password` 后半段）：解锁态 + 强度校验 → 会话内身份密钥以新口令重封身份文件（新 salt/IV，1 次 scrypt）→ `set_unlocked` 刷新会话缓存口令。**不验旧口令**——其安全等价物是「状态机走到 committed」（24h 公示 + 无否决 + 二次生物识别），这是 M5 的核心授权逻辑，必须与 `change_password`（日常改密，验旧密）严格分开两个入口，互不借用。

### 4.6 安全留痕

发起/否决/生效三事件在**每台涉事设备**各写一条安全日志（kind 同契约：`recovery_initiated`/`recovery_vetoed`/`recovery_committed`，fields 含 `requestId/op/fromDevice/actor`）；发起方本地另有 pending 全生命周期可查。`security_log_list` 调试命令直接可断言（M2 已交付）。

### 4.7 前端链路

- **收敛点**：`command-map.ts` 四命令 + `api/index.ts` 新增 `recovery` 域 + `types.ts`（`RecoveryStatusDto`、`P2pEventDto` 加 `| { kind: 'RecoveryUpdated'; data: {...} }`）。
- **store**：`stores/recovery.ts`（沿 device-notices 模式）：`pendingRecovery`（本机发起，来自 `root_recovery_status` 水合）+ `inboundRecovery`（他机发起的 veto 待决，`spark:recovery:inbound:{rootId}` 持久化）。
- **发起入口**（`SecurityModule.vue` 新增「忘记密码重置」项，仅移动端）：说明文案（24h 公示 + 任一设备可否决 + 到期需再次生物识别）→ 确认框 → `biometric_unlock` 仪式 → `root_recovery_initiate({ op:'reset_password', delayHours })` → 成功进入 pending 卡片（倒计时）。
- **他机接收**：`App.vue listenP2pEvents` 分支——`RecoveryUpdated{initiated}` → `ElMessageBox` 警旗「设备『{fromDevice}』正在发起密码重置，若非本人操作请否决」+「否决此操作」按钮（`root_recovery_veto`）+ SecurityModule 出现「延迟恢复请求」卡片（倒计时 + 否决按钮，窗口期内常驻）；`vetoed`/`committed` → ElMessage 告知 + 卡片清除。
- **发起方确认**：App 前台轮询/事件驱动 `root_recovery_status` → `readyToConfirm` → SecurityModule pending 卡片变「确认重置」→ 点击 → `biometric_unlock` 仪式 → 新密码表单 → `root_recovery_confirm({ requestId, newPassword })` → 成功 ElMessage「密码已重置，建议重新导出备份二维码并重新备份助记词」。
- **RecoverPage 移动端「延迟恢复」tab**（契约 M5 交付物）：无 pending → 引导文案（「在已解锁设备的安全设置里发起；本机还能指纹/人脸解锁的话，先解锁再发起」）；有 pending → 状态 + 剩余时间 + 「解锁后在安全设置里确认」指引（status 命令锁定态可调由此而来）。PC 端 RecoverPage **不加 tab**，维持现有死路文案（§5）。

## 5. M4+M5 的 PC 端行为汇总

| 能力 | PC 口径 |
|---|---|
| 生物识别解锁 | 不实现（命令 `unsupported`，UI 不出现） |
| 延迟恢复发起/确认 | 无发起条件（PC 解锁态蕴含知密码，device-trust §2.2）——`root_recovery_initiate/confirm` 在 PC 构建可调但前端无入口；内核不额外平台判断 |
| 延迟恢复**否决** | **必须有**（PC 是已授权设备，接收 initiated 通知 → ElMessageBox + 安全设置卡片否决） |
| RecoverPage | 维持现状：仅助记词 + 死路文案，无延迟恢复 tab |

## 6. 测试点清单（交测试工程师）

**M4 壳层/前端**（`code/app/src/tests/`；生物识别 JNI 无法单测，壳层以 `unsupported` 桩 + 前端 mock 收敛点驱动）：
1. `biometric_store_password`：会话口令不符 → `invalid-password`；桌面 → `unsupported`。
2. 设置项开启流：验密 → 写入 → localStorage 落键；关闭流：`biometric_delete` 调用 + 键清除。
3. LoginPage：设置开 + `hasSecret` → 自动触发 unlock 并走 `login` emit；`user-cancelled` 不弹错；`key-invalidated` → 设置项被自动关闭 + 提示文案。
4. rootId 标签失配 → 按 `no-secret` 处理并关闭设置项。
5. `root_recovery_*` 四命令：参数校验/错误透传/成功形状（壳层 tempdir 真内核）。

**M5 内核/协议**（`code/core/tests/`，新增 `kernel_recovery.rs` + vectors）：
6. golden vectors：`system/recovery` 三 kind 往返（构造/验签一致）。
7. 状态机：initiate → pending 持久化（字段齐）；重复 initiate → `RecoveryPending`；confirm 太早 → `TooEarly`；confirm 无 veto → committed + 身份文件已换新口令（旧口令 unlock 失败、新口令成功）；veto 后 confirm → `RecoveryVetoed` 且状态 rejected。
8. `reset_password_session`：强度 <8 拒；重封后 `reveal_mnemonic(新口令)` 可用（助记词一致）。
9. 入站三分支：`from != me` 静默；字段缺损失衡拒；veto 乱序（墓碑先于 initiated）→ initiated 落库即带 vetoed；重复 veto 幂等。
10. 时钟：seen 记录 `localArrivalMs/windowMs` 正确；窗外 veto 拒 `VetoWindowExpired`；`window` clamp 边界（0 / 7d）。
11. 广播：initiate/veto/committed 目标枚举排除 revoked 与本机（复用寻址过滤语义）。
12. 安全日志：三事件字段完整、发起方与他机各自落痕、`security_log_list` 可断言。
13. 事件：`RecoveryUpdated` 三态各恰好一次上桥。

**前端渲染**：
14. `RecoveryUpdated{initiated}` → ElMessageBox 出现且「否决」调 `root_recovery_veto`；窗口期 SecurityModule 卡片倒计时渲染；`committed` → 卡片清除。
15. RecoverPage 移动端 tab 三态（无 pending / pending 倒计时 / readyToConfirm 指引）；PC 端无 tab 回归。

**真机手工清单（Android）**见 §10。

## 7. 实施拆分（可独立提交/立项）

| 步 | 内容 | 层级 | 依赖 |
|---|---|---|---|
| S1 | M5 协议规格（p2p-dm.md 新 kind 行 + 三条 golden vectors） | wiki/protocol + code/spec | 无（先行） |
| S2 | M4 原生层：BiometricKeystoreHelper.kt + nativeSetBiometricHelper + USE_BIOMETRIC + androidx.biometric 依赖 | gen/android | 无 |
| S3 | M4 壳层：biometric_android.rs JNI 桥 + commands/biometric.rs + lib.rs 注册 + 内核 `verify_session_password` | src-tauri + core(identity) | S2 |
| S4 | M4 前端：utils/biometric.ts + SecurityModule 生物识别项 + LoginPage 自动解锁 + 口令保鲜 | app/src | S3 |
| S5 | M5 内核：recovery 模块（状态机/持久化/时钟判定）+ recovery_ops 四命令内核语义 + `reset_password_session` + KIND_RECOVERY + inbound_dm/recovery.rs + 广播 + 安全日志 | core | S1 |
| S6 | M5 壳层 + 前端收敛点：commands/recovery.rs + command-map/types/recovery 域 | src-tauri + app/src/api | S5 |
| S7 | M5 前端：stores/recovery.ts + App.vue 事件分支 + SecurityModule 发起/否决/确认交互 + RecoverPage 移动端 tab | app/src | S6 |
| S8 | 真机验证（§10）+ 安全日志/事件断言补测 | 手工 | S4+S7 |

S2 与 S1/S5 互不依赖可并行；S5 依赖 S1（线形）；M5 对 M4 的实际依赖仅在**前端编排**（S7 调 `biometric_unlock` 仪式），内核层零依赖——S5/S6 可与 S2–S4 并行推进。

## 8. 决策点（已定，2026-08-12 team-lead 拍板）

1. **pair_new_device 拆 M5a/M5b：认可**。M5a 先交付 reset_password 全链路；消息协议/状态机按双 op 落地，`pair_new_device` 的 confirm 生效侧（免密配对投递通道 = 新配对线形 + 一次性令牌 + 身份文件交付加密）内核报 `UnsupportedOp`、UI 不暴露，独立排期为 M5b。契约 §3.1 枚举不变。
2. **契约补注两处：认可**。initiate 增 `delayHours?`、confirm 增 `newPassword?`，契约 §3.3 已回写（2026-08-12），本文 §4.5 同步标注。
3. **短延迟测试窗：认可不设专门开关**。`delayHours` 参数接受最小 0.001h（≈3.6s），UI 只暴露 24h 固定值，真机测试经调试入口注入。接受「知道路径的用户可自残缩短安全窗」风险（自残不扩面，他机否决不受影响）。
4. **`verify_session_password` 内核小门面：认可新增**（§3.5）。零副作用查询，不复用 `root_backup_payload_qr` 之类有副作用命令代验。

## 9. 边界与取舍（摘要）

| 点 | 结论 |
|---|---|
| 官方插件 vs 自写 | 官方插件无口令存取/失效语义 → 自写 Kotlin 薄层（§3.1）；代价是原生代码入库自维护，收益是安全语义逐行可控。 |
| 生物识别失败场景 | 失败/变更/关闭 → 删芯片口令回退纯密码（契约原样）；「特征库变更 + 忘密码」时延迟通道不可用，回退助记词/他机（device-trust §2.1 边界，UI 不承诺做不到的事）。 |
| 单设备用户残余风险 | 已录入指纹的家庭成员两次间隔接触可静默夺号——device-trust §2.1 已声明，严于 Signal 基线；UI 不额外承诺。 |
| veto 传输可靠性 | best-effort：否决设备离线发出失败则本次窗口无否决——发起方 confirm 只信本机已收 veto，不为「可能存在的否决」阻塞（契约时效模型原意）。 |
| 老版本盲区 | 老版本收到 `system/recovery` 回 `unknown-kind`，无否决能力也无展示——与 M1/M2 同型，全端升级前 M5 语义不闭拢，协议文档注明。 |
| PC 发起延迟恢复 | 不做（§5）；若未来 PC 支持系统级认证（Windows Hello）再议，不预留结构。 |

## 10. 真机验证清单（Android）

M4：
1. 录入指纹 → 设置页开启（验密码 + 系统弹窗）→ 杀进程重开 → 登录页自动弹指纹 → 解锁进主界面。
2. 指纹错误 N 次 → `auth-failed`/`lockout` 回退密码框。
3. 系统设置新增/删除一枚指纹 → 下次解锁报失效 → 自动关闭设置项 → 密码登录 → 重新开启正常。
4. 开启后修改密码 → 后台重存 → 杀进程重开指纹解锁用新口令成功。
5. 无指纹硬件/未录入设备：设置项置灰、LoginPage 无入口。
6. 多账号：A 开启后切到 B → 指纹入口不出现（rootId 标签失配自动关闭）。

M5（双真机或真机+模拟器，delay 用 §8 决策点 3 的短窗）：
7. 设备甲发起 reset_password → 设备乙（在线）收 ElMessageBox + 安全设置卡片 → 乙否决 → 甲 confirm 报 `RecoveryVetoed`。
8. 乙离线发起 → 窗内无人否决 → 到期甲二次生物识别 + 新密码确认 → committed 广播 → 乙上线收提示；甲旧密码失效、新密码可解锁、助记词不变。
9. 发起后乙才上线（窗内）→ seen 记录本地到达时间起算，乙否决窗独立有效（时钟安全）。
10. 甲主动 veto 自己（取消）→ pending 转 rejected，confirm 拒。
11. 安全日志：甲/乙 `security_log_list` 各自三条事件齐（initiated/vetoed/committed 按路径）。

## 11. 需求评估：改密后「全账号换锁」（2026-08-12，待用户拍板，未实施）

> 定位：本节为**甲类路径（口令信封）工程档案**。双架构师对齐后的推荐与三案对比见 [password-change-propagation](password-change-propagation) §6（推荐乙=标记+手动重封、丙=QR 增强、甲不建议）。若用户拍甲，本节的 blob 绕行 / 先重封后锁定 / 移动端时序坑直接可用，并须叠加该文 §2.3 硬化四件 + M4 条款（芯片只删不写，移动端无真零接触）。

用户需求：改密后新口令同步所有设备，在线设备强制重新登录，离线设备上线后也强制重新登录。技术判断如下。

### 11.0 一个绕不开的前提

各设备的身份文件是**各自用本机口令独立封存**的。要让对端「用新密码重新登录」，对端必须拿到新口令（或新口令封存的密文）——**「只发通知不带口令」在密码学上不成立**：对端本地文件仍是旧口令封存，输新密码永远解不开。因此该需求必然引入一条「口令轮换同步」消息，且必须携带新口令载荷（E2E 加密，见下）。这是要向用户说透的第一点。

### 11.1 线形与载体（建议）

- 新信封 kind `system/password-rotation`（自设备管道，from==to==me）：body `{ rotatedAt, boxedPassword }`，`boxedPassword` = 新口令经 crypto_box 加密封向本身份公钥（DM 传输层 noise 之外的第二道 E2E，端点外不可读）。
- **离线覆盖**：仅凭 DM 是 best-effort，离线设备上线后学不到。建议同步写一条 pdsync personal 域记录（`security:password-rotation`，LWW 按 rotatedAt），同样携带 boxedPassword——离线设备反熵即得，无需新增查询通道。诚实标注：这会把「口令加密封团」持久复制到每台设备（暴露面与各设备本地已存的身份密文同类，可接受但不等于零增量）。
- 接收侧内核：验 from==me → 解 box → 校验强度 → **先重封身份文件（1 次 scrypt，原子写）→ 再置轮换标记（rotatedAt 单调 LWW）→ 发 `PasswordRotated` 事件**。顺序必须是「重封先于锁定」，否则锁定后新旧口令都进不去。
- 与老版本兼容：旧端回 `unknown-kind`，不感知换锁——全端升级前语义不闭拢（M1/M2 同型边界）。

### 11.2 M4 blob 刷新闭环（回答问题 1）

**静默重存 blob 在 Android 上不可能**：Keystore 密钥设了 `setUserAuthenticationRequired(true)`，加密同样要当场过生物识别——收到新口令时不能无感重写芯片口令。闭环绕开它：

1. 收到轮换 → 重封身份文件 → **删除芯片旧 blob**（旧口令已废）→ 设置项保留开、置「待重录」标记；
2. 用户用新密码完成下一次解锁 → 走**既有口令保鲜路径**重存 blob（弹一次系统生物识别，用户预期内）；
3. 收敛点必须单点：重存逻辑收在一个 helper（`refreshBiometricSecret(password)`），LoginPage 保鲜、设置面板（「改密后由系统设置面板自行管理」的现改动）、轮换接收路径三方共用——不允许三个写法各自漂移。衔接结论：与设置面板自管保鲜的改动**不冲突**，前提是把重存入口收敛到同一 helper。

### 11.3 强制重新登录流程（回答问题 2）

- **在线解锁态**：`PasswordRotated` 事件 → App.vue 分支 → 非可关 ElMessageBox「密码已在其他设备修改，请使用新密码重新登录」→ `lockAndReload`（现成工具：lock + reload）。
- **锁定态收到**：轮换标记已持久化 → RootGate `refreshStatus`/LoginPage 挂载时检查 → 登录页顶部常驻提示条（不弹窗）。
- **草稿**：会话草稿持久化在 ConversationRecord.draft（conv-sync/pdsync 同步，锁定+reload 不丢）——**无需抢救**；会丢的只有未提交的表单（改资料弹窗等），属可接受瞬态，模态立即弹出即可。
- 重放防护：标记按 rotatedAt 键控单调递增；用户用新密码成功解锁后清除本机标记——旧标记回放不再触发二次锁定。

### 11.4 与 M5/M3 的关系与撤销边界（回答问题 3）

- **M5 reset_password 必须走同一广播**：`change_password` 与 `reset_password_session` 已收敛于 `after_password_change`（M3 epoch 轮换已落地）——轮换广播挂在同一汇聚点，两条改密路径天然同播，不允许分叉。
- 本需求即 M3 epoch 轮换的「口令腿」：epoch 换密钥（已做），本项换口令（待做），语义互补不重叠。
- **被撤销设备收不到信封：可接受**，与 M2/M3 已声明边界一致（断连防新数据，本地旧数据可读属物理安全范畴）。 revoked 设备即使经 pdsync 学到轮换记录也已被黑名单断连（pdsync 无由发生），闭环成立。
- 未被撤销的长期离线设备：上线后旧口令仍可解本地旧文件（物理事实），但学到轮换标记后强制重封+重登——若用户此时已忘新密码，回退路径就是 M5/助记词，心智闭环。

### 11.5 移动端特有坑（回答问题 4）

1. **锁屏/后台收信**：退后台进程保活意味着内核在 gate 锁定态也会处理入站 DM——接收侧必须「只持久化标记、绝不弹 UI」，UI 在下次解锁/前台时消费标记。
2. **生物识别自动解锁竞态**：LoginPage onMounted 自动弹指纹的同一时刻轮换到达 → blob 被删 → `biometric_unlock` 报 `key-invalidated`/`no-secret` 落回密码框（既有回退路径覆盖）；另加一道：轮换标记存在时**跳过自动生物识别弹窗**。
3. **刚解锁即被踢**：unlock 成功后 rotation 才应用的窗口期——RootGate `handleLogin` 成功后检查标记，命中即重封+再锁+提示；窗口秒级，可接受。
4. **scrypt 在移动端命令线程**：重封走 run_kernel 阻塞池（0.3~1.2s），io_lock 与 change_password 同路径，无新并发面。
5. **连续多次改密**：rotatedAt LWW，后到标记覆盖；各端各自幂等。

### 11.6 给用户的取舍小结

- 便利（新口令送到每台设备）的代价是最高秘密以 E2E 加密形态过线+持久复制——主流 IM（微信/Signal）选的是「强制重登但手输新密码」，该选项在 Spark **不可行**（§11.0），所以本需求没有更省密码传输的平替，只有「做/不做」。
- 推荐做：载体 `system/password-rotation` DM + pdsync 记录双通道；blob「删旧+待重录」绕行 Keystore 限制；强制重登复用 lockAndReload；与 M3/M5 汇聚于 `after_password_change`。
- 预估层级：协议（kind+golden vector）、内核（入站/重封/标记/pdsync 记录）、壳层（无需新命令，事件透传）、前端（事件分支+模态+提示条+helper 收敛）。移动端无结构性新坑，均为时序处理。

## 12. 需求评估：乙 + 密码校验器（「账号级单一密码」，2026-08-12，待用户拍板，未实施）

用户真实目标澄清：**任意设备同一密码，系统保证不分叉**。机制：A 改密后同步校验器 V（`scrypt(新密码)` 加密公开常量，不含 seed）；B 收标记 → 用户输新密码 X → B 用 `scrypt(X)` 试解 V，通过才允许本地重封。密码与 seed 均不上网络，UX=每台设备输一遍新密码。

**总体判断：成立且 UX 可控，推荐「乙 + 校验器」为交付默认，D′ 列可选叠加（§12.4）。** 校验器 = 甲类路径的正确收敛——甲的死因是把口令本身推上网络+芯片；校验器只推一个不可逆 proof，口令全程不出设备，磁盘提取面与今天一致（V 与身份文件密文同级，都抗 scrypt 爆破）。

### 12.0 校验器规格（协议侧要点）

- 线形：`{ salt, params: {logN, r, p}, ciphertext }`，`ciphertext = aes-gcm(scrypt(新密码, salt, params), 公开常量)`。salt 随机 per-change，params 显式携带（防未来调参跨端漂移——现状 `SCRYPT_LOG_N/R/P` 是全局常量，见 `identity/crypto.rs:16-20`，但线形必须显式化）。
- 同步：pdsync personal 域 `security:pw-verifier`（LWW 按 rotatedAt），明文豁免——V 本就抗爆破，无需加密域。
- 本地重封仍 1 次 scrypt（change_password 语义不变）；验票 1 次 scrypt（0.3~1.2s 移动端，走 run_kernel 阻塞池）。

### 12.1 移动端「验票→重封→刷 blob」衔接（回答问题 1）

两步独立、无嵌套坑：
1. **验票**：`scrypt(X)` 试解 V → 通过才放行。失败路径（输错）只报「与设密设备的新密码不一致」，不触碰本地文件。
2. **重封**：验票通过 → 走既有 `change_password(旧密码, X)` 重封本机文件 → 成功后**删旧 blob + 重录**（复用 §11.2 绕行：无感写入不存在，弹一次系统生物识别）。重录收在单一 helper `refreshBiometricSecret`，与 ui-dev 已收敛的设置面板路径同口。
时序坑一处：验票通过到重封完成的窗口内若再收新标记（A 又改密），按 rotatedAt LWW 覆盖，重封以最新 V 为准——幂等，无新并发面。

### 12.2 UX 流程（回答问题 2）

- **时机**：标记到达=在线解锁态弹一次可关提示（「账号密码已于 {ts} 在『{设备名}』变更，本机仍是旧密码，建议尽快统一」）；锁屏态只写标记，登录页常驻提示条。与 §11.3 同口径。
- **登录页引导**：提示条旁「统一为新密码」入口 → 验票+重封流（§12.1）；「仍用旧密码登录」保留（旧密码本机仍合法，标记不清，下次再提）。
- **「输错新密码被拒」文案（关键防困惑）**：用户大概率忘了自己在 A 上设的新密码。文案禁止笼统「密码错误」，必须三段式：①「该密码与『{设备名}』{ts} 设置的新密码不一致」②提示「请输入那台设备上设置的新密码（不是本机当前密码）」③兜底「实在想不起？可先用本机旧密码登录，或在设密设备上重新改一次」。内核须为验票失败与解锁失败分设错误码（现状统一 `Invalid password`，kernel/error.rs:78——新旧混态会歧义，必须拆开）。
- **多账号设备**：V 按 rootId 键控（`security:pw-verifier:{rootId}`），互不串。

### 12.3 与 D′ 叠加的移动端感知（回答问题 3）

D′（水位踢陈旧）下，移动端**只在「自己已在水位外且上线后」需要一条一次性提示**：「本设备已超 {grace} 天未同步，数据已停止更新；恢复请扫码或在常用设备上重新授权」。正常在用水位内设备零感知。该提示挂在 pdsync 反熵钩子（学到 epoch:state 且本机 lastSeenAt < passwordChangedAt - graceMs）——一次性 ElMessage + 设置页设备卡片灰态，不弹窗轰炸。

### 12.4 总体判断与决策点（回答问题 4）

- **乙+校验器满足单一密码目标**：验票保证「重封的密码 == A 设的新密码」，各设备密码强制收敛；UX=每台输一遍新密码（可接受，远低于 D 的扫码恢复）。
- **叠加 D′ 后额外收益**：遗忘/被持的长期离线设备静默失能（收不到新 epoch 密钥）——「踢遗忘设备」诉求由 D′ 承载，「单一密码」由校验器承载，两诉求各归其位，互不绑架。
- **诚实边界**：①单设备用户无标记可收（无对端），校验器对其无意义但无害；②攻击者持有「已解锁且在水位内」设备时，校验器不挡（其本就会收到新 ikey）——踢它靠 M2 撤销/D′ 水位，校验器只管密码一致性，不冒充安全机制；③V 抗爆破强度 = 用户密码强度，弱密码下 V 与身份文件同级风险（现状同级，无新增）。
- **决策点留用户**：①乙+校验器为默认，D′ 是否同批交付（推荐同批，叠加成本低）；②D′ graceMs 默认 7 天；③验票失败文案的三段式口径确认；④是否保留「允许长期分叉」的退路（推荐不保留——标记常驻直到统一，与用户「保证不分叉」目标一致）。

## 13. 实施拆分：乙+校验器+D′（2026-08-12 用户已拍板三件套；与 m3 内核拆分并行）

拍板口径：乙+V+D′ 三件套采纳（D 放弃）；D′ 首期紧随 V；scrypt 同档 N=32768；reason 细分 `password_reset` 同期。本节为**移动端/前端侧**任务清单，内核侧（epoch:state 消费、校验器 pdsync 记录、水位过滤、reason 细分）由 m3 拆分并行。

### 13.0 依赖的内核/壳层契约（前端消费的前提，给 kernel-dev 对齐）

**事件**（`P2pEvent` 新增，壳层 forwarder 透传零改动，`api/types.ts P2pEventDto` 加联合）：
- `PasswordChangeObserved { rotatedAt, rotatedBy, rotatedByDevice, reason }`：reason ∈ `'password_change' | 'password_reset'`（细分后 M5 重置走后者）。数据面 epoch:state 是权威，事件仅是 UI 触发器。
- `PasswordUnificationDone { rotatedAt }`：重封完成清标记后广播（其他设备撤提示用）。
- `DeviceOutOfGrace { passwordChangedAt, graceMs }`：D′ 水位外一次性提示（本机判定，非广播）。

**状态查询**（锁屏态/登录页消费，须锁定态可调）：
- `root_password_unify_status() -> { pending: bool, rotatedAt?, rotatedByDevice?, reason? }`：内核读本地标记（`p2p:pw:stale` 或等价）+ 校验器元数据（rotatedAt/设备名/reason），**不含密文**。

### 13.1 壳层新命令需求（给 kernel-dev 对齐，命令层 ui-dev 只做收敛）

验票+重封分两个命令（先验票、通过再重封，与 change_password 旧密校验正交）：

```
# 验票：试解 V，通过才允许重封。不动本地文件、不清标记。
root_verify_password_ticket({ password }) -> { ok: bool, rotatedAt?, rotatedByDevice? }
  # ok=false 区分两类失败：
  #   "ticket-mismatch"  → 与设密设备新密码不一致（三段式文案①）
  #   "invalid-password" → 本机旧密码校验失败（沿用现有 InvalidPassword 口径）
  # 命令须先试解 V（ticket-mismatch），V 缺失/损坏回 "ticket-unavailable"（降级允许手动重封）

# 重封：验票通过后的提交动作。内核语义 = verify_session_password(旧密码)
#   → change_password(旧密码, 新密码) → 清标记 + 广播 PasswordUnificationDone。
root_unify_password({ oldPassword, newPassword }) -> { success }
  # 前置：newPassword 必须刚通过 root_verify_password_ticket（内核复验一次，防绕过）；
  # reason=password_reset 的标记重封后安全日志记 password_unified_after_reset。
```

**错误码拆分（§12.2 关键）**：验票失败 `ticket-mismatch` / 本机旧密失败 `invalid-password` / 校验器缺失 `ticket-unavailable` 三态，壳层透传内核错误文案，前端按码映射三段式文案。`root_unify_password` 复验失败同样回 `ticket-mismatch`。

### 13.2 前端任务清单

| # | 任务 | 边界 | 涉及文件 | 验收标准 | 派给 |
|---|---|---|---|---|---|
| F1 | **校验器 store**（镜像 device-notices/recovery 模式） | 新 store 管 `pendingUnify`（rotatedAt/rotatedByDevice/reason）、水合（按 rootId）、清标记、D′ `outOfGrace` 一次性标记（localStorage `spark:pw-unify:<rootId>`，读写 try/catch） | 新 `stores/password-unify.ts` | store 单测：水合幂等、rootId 隔离、事件消费置态、unify 成功清态 | ui-dev |
| F2 | **App.vue 事件分支**（在线提示） | `listenP2pEvents` 加 `PasswordChangeObserved`/`PasswordUnificationDone`/`DeviceOutOfGrace` 三分支，挂 `handleRecoveryP2pEvent` 旁；在线解锁态弹可关 ElMessage（reason=password_change）/ ElMessageBox 警示（password_reset，见 F5） | `App.vue:513-554` 分支区 | 渲染测：事件→store 置态→提示出现；UnificationDone→提示清除 | ui-dev |
| F3 | **登录页/锁屏常驻条 + 「统一为新密码」入口** | RootGate 解锁态消费 `root_password_unify_status`（refreshStatus 后查）；LoginPage 挂常驻提示条（pending 时显示），条内「统一为新密码」按钮进验票流、「仍用旧密码登录」保留 | `RootGate.vue`（refreshStatus/handleLogin）、`LoginPage.vue` | 渲染测：pending→提示条出现；统一成功→条消失；保留旧密码登录路径不被阻断 | ui-dev |
| F4 | **验票+重封交互流** | 新组合式函数/面板：输旧密码+新密码 → `root_verify_password_ticket` → 通过 → `root_unify_password` → 成功后 blob 重录（见 F6）。失败按错误码出文案（见 13.1） | 新 `components/settings/PasswordUnifyPanel.vue`（或 SecurityModule 内分支） | 渲染测：三态错误码各出对应文案；成功流转；busy 防重 | ui-dev |
| F5 | **reason=password_reset 警示分支** | reason=password_reset 时文案改安全警示（「密码经延迟恢复通道重置于 {ts}『{设备名}』，若非本人操作请立即检查设备管理与安全日志」），比普通改密多一级 | F2/F3/F4 文案分支（按 `reason` 字段） | 渲染测：password_reset 出警示文案、password_change 出普通提示 | ui-dev |
| F6 | **blob 删旧+重录衔接** | `root_unify_password` 成功后：删旧 blob（biometric_delete）→ 弹一次系统生物识别 → `refreshBiometricSecret(新密码)` 重存。复用 §11.2 绕行 + 单一 helper | F4 面板成功分支；helper 落 `utils/biometric.ts`（已有/补齐 refreshBiometricSecret） | 真机验：重封后旧指纹解锁失效、重录后新密码指纹解锁可用；helper 单点无第二写法 | ui-dev |
| F7 | **错误码前端消费** | 验票失败 `ticket-mismatch` → 三段式文案（①与『{设备}』{ts}设的新密码不一致 ②请输入那台设备上设的新密码 ③想不起先用旧密码或在设密设备重改）；`ticket-unavailable` → 降级文案「校验信息缺失，可直接手动重封」；`invalid-password` → 现有「密码错误」 | F4 面板 + LoginPage | 渲染测：三码各出对应文案、不出现笼统「密码错误」歧义 | ui-dev |
| F8 | **D′ 水位外一次性提示** | 消费 `DeviceOutOfGrace` → 一次性 ElMessage + DevicesModule 本机卡片灰态「已超 {grace} 天未同步」；标记 localStorage 防重复弹 | F1 store + `App.vue` + `DevicesModule.vue` | 渲染测：水位外→一次性提示+卡片灰态；水位内→零感知；重进不重弹 | ui-dev |
| F9 | **前端测试补齐** | F1 store 单测 + F2-F8 渲染测（沿现有 `tests/renderer/*.render.test.ts` 模式，mock electronAPI 收敛点） | `tests/renderer/password-unify.*.test.ts` | 新用例全绿 + 回归全绿 | tester |
| F10 | **真机验证（M4 域）** | §10 清单补三项：改密→他机标记→验票重封→blob 重录→新密码指纹解锁；reason=password_reset 警示；水位外一次性提示 | 手工 | 三项真机通过 | tester（手工） |

### 13.3 派工与依赖

- **kernel-dev**：内核/壳层契约（13.0 事件 + 13.1 两命令 + 错误码三态）先行，前端 F1-F8 依赖事件名/命令名/错误码定稿。
- **ui-dev**：F1-F8，与内核并行——先按 13.0/13.1 契约打 mock 收敛点（沿 vitest 既有 electronAPI mock 模式），内核落地后联调。
- **tester**：F9（随 ui-dev 落地）+ F10（真机，待 M4 blob 全链路 S2-S4 完成后）。
- **与 m3 内核拆分的接口**：epoch:state 的 `reason` 字段、口令校验器记录（V）、D′ 水位过滤逻辑是 m3 侧产出；本清单只消费其事件与命令，不重复设计。

> 契约裁定（2026-08-12，与 architect-m3 对齐，以 password-change-propagation E1 规格为准）：
> - **口令元数据唯一事实源 = V（口令校验器记录）**，键形 `pwv:self` / `pwack:{peer}`；本节/§12 的 `security:pw-verifier` 提法、以及「epoch:state 加 `passwordChangedAt`」提法**作废**（V 自带 `changedAt`，且 `pwv.changedAt == epoch:state.rotatedAt` 同 `now_ms`，防双钟）。
> - **D′ 门控细化**：`graceMs`（默认 7 天）仅适用**曾验证设备**（已 ack 覆盖旧 V）；**从未验证设备（含新配对/重配对）立即暂扣、不吃 grace**——否则 grace 窗口内持助记词重配对者能拿到新密钥。合法新设备首次 unlock 输口令自动 ack 即时解除，零 UX 代价。F8 的 `DeviceOutOfGrace` 语义不变（曾验证设备超水位提示）；未验证设备由 ack 门控、不进 `DeviceOutOfGrace`（其表现为同步停更，引导重新授权/ack，不弹「超水位」）。
> - heal 24h（防竞态）与 graceMs 7d（门控水位）解耦。

### 13.4 验收口径（汇总）

单一密码目标达成 = 任意设备改密后，其余设备经「标记→验票→重封」收敛到同一新密码，验票不过不许重封（防分叉）；UX 代价 = 每台输一遍新密码 + 一次生物识别重录；D′ 使遗忘/陈旧设备静默失能。全部前端任务可独立提交，F6 依赖 M4 blob 链路（S2-S4），F8 依赖 D′ 内核水位产出。
