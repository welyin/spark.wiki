# 设备撤销与延迟恢复：内核契约设计

> 状态：契约设计定稿（2026-08-11，架构师），待移动端专项落地实现。§3.3 命令签名 2026-08-12 补注（team-lead 拍板）：initiate 增 `delayHours?`、confirm 增 `newPassword?`，实施设计见 [m4-m5-mobile-plan](m4-m5-mobile-plan)。
> 主题：device-trust-and-biometric 落地路线 1/2/3 的内核与命令层契约——生物识别解锁、新设备通知、设备撤销 + 选择性密钥轮换、延迟恢复通道。
> 关联：[device-trust-and-biometric](device-trust-and-biometric)（安全模型与决策依据）、[spaces-and-plugins §6.4](../plugins/spaces-and-plugins)（选择性密钥轮换定稿）。

## 0. 现状锚点（2026-08 盘点）

| 能力 | 现状 |
|---|---|
| 设备列表 / 配对同步底层 | 已有：`core/src/kernel/device_ops.rs`（查询门面）、`inbound_dm/friend.rs`（同身份 friend-request 自动接受）、`dm_delivery/device_sync.rs`（设备快照广播）、`P2pEvent::DeviceUpdated` |
| 壳层设备命令 | 仅 `devices_list`（`app/src-tauri/src/commands/device.rs`） |
| 新设备配对通知 | 无（前端 DevicesModule 仅静默刷新） |
| 设备撤销 | 无（无命令、无 UI、无内核断连逻辑） |
| 设备密钥 / 选择性轮换 | 无（无 device key 概念） |
| 生物识别 | 无（Cargo.toml 无 biometric 插件） |

## 1. 生物识别解锁（路线 1，移动端专项）

### 1.1 能力边界（对齐 device-trust §2，不可突破）

- 生物识别**只释放系统芯片里存的口令**（Android Keystore / iOS Keychain），应用拿不到生物特征。
- 生物识别**只能用于日常解锁**；改密码、查看助记词永远验密码，无任何生物识别通道。
- **生物特征库变更即密钥失效**：Android `setInvalidatedByBiometricEnrollment(true)`、iOS 绑定 `BIOMETRY_CURRENT_SET`；失效后强制回退密码验证。

### 1.2 命令契约

不新增内核命令——生物识别是壳层/系统层能力，内核接口零改动：

| 层 | 契约 |
|---|---|
| Tauri 插件 | `tauri-plugin-biometric`（或等效封装）：`biometric_store_password(password)`、`biometric_unlock() -> password`、`biometric_status() -> { enrolled, hardwareAvailable }` |
| 前端 | 解锁成功（`root_unlock` 返回后）若用户开启生物识别 → 调 store 把口令写入芯片；LoginPage 启动时若芯片有口令且已录入 → 弹系统生物识别 → 取回口令 → 走既有 `root_unlock` |
| 设置项 | `spark.settings.biometricUnlock`（localStorage，本机，默认关；开启动作本身需先验一次密码） |

要点：**口令是芯片里唯一的秘密**，生物识别失败/特征库变更/用户关闭时删除芯片口令，回退纯密码路径。PC 端不实现（无系统级生物识别门控的统一语义，见 device-trust §2.2 PC 口径）。

## 2. 新设备通知 + 设备撤销（路线 2）

### 2.1 新设备配对/恢复通知（best-effort 便利机制，非安全机制）

- 触发点：同身份 friend-request 自动接受完成时（`inbound_dm/friend.rs` auto_accept 分支），新设备向**全部既有设备**发一条系统通知消息。
- 消息协议（走既有 DM 管道，`type: "system/device-notice"`）：

```json
{
  "type": "system/device-notice",
  "kind": "device_joined",
  "deviceId": "<新设备 peerId>",
  "deviceName": "<用户可读名>",
  "ts": 1760000000000
}
```

- 前端：收到后弹本地通知 + 设备管理页红点（「你的账号在新设备登录」）。展示即可，不阻断。
- 明确 best-effort 语义：依赖旧设备在线可达、恢复方客户端如实执行；恶意恢复可以不通知。**最终防线是撤销 + 轮换，不是通知**。

### 2.2 设备撤销（撤销即断连 + 选择性密钥轮换）

**命令契约**：

```
root_revoke_device({ deviceId }) -> { success }
```

内核语义（`core/src/kernel/device_ops.rs` 扩展）：

1. 校验 deviceId 属于当前身份且非本机（本机撤销走 lock/删除身份路径）。
2. 从设备授权集移除该设备，广播设备快照（既有 `device_sync` 通道，`DeviceUpdated` 事件携带 revoked 标记）。
3. **断连**：连接层（`p2p/node`）维护被撤销设备黑名单，拒绝其连接与同步请求（inbound 握手校验设备授权集成员资格）。
4. **触发选择性密钥轮换**（§2.3）。
5. 安全日志留痕：revoke 发起/生效事件。

**已知边界（写进 UI 提示）**：被撤销设备若离线，撤销令延迟到达；其本地已持有的旧数据仍可自行解密（物理安全范畴），断连防的是新数据。

### 2.3 选择性密钥轮换（对齐 spaces-and-plugins §6.4）

引入 **device epoch** 概念：每次撤销/改密使 epoch +1，身份级对称密钥按 epoch 轮换，新数据用新 epoch 密钥加密，pdsync-hello 携带当前 epoch。

> **公式修正（2026-08-12 team-lead 拍板）**：本小节初稿的派生公式 `key_epoch = KDF(identity_secret, epoch)` 修正为「随机 32B epoch 密钥 + 设备级 DH（crypto_box）逐设备包裹分发」；「设备快照携带当前 epoch」修正为「pdsync-hello 宣告 epoch」（活协商）。原因：identity_secret 的现实载体是根 seed，全配对设备共享（含被撤销设备），KDF 确定性公开——被撤销设备可自派生任意 epoch 密钥，「收不到新密钥 ⇒ 解不开新数据」的语义只有分发模式成立。实施口径以 [m3-epoch-rotation-plan](m3-epoch-rotation-plan) 为准。

- **必须轮换**：根身份加密密钥、身份凭证、设备授权令牌、关键系统数据 → epoch 递增即天然轮换。
- **可选/延迟轮换**：个人插件数据按插件声明敏感度分类，非关键数据允许旧 epoch 可读（避免全量重加密）。
- 被撤销设备收不到新 epoch 密钥 → 解不开新数据；旧数据自行可解（§2.2 边界）。

实现拆两步：先落地「设备授权集 + 断连」（2.2 之 1-3，不含轮换，撤销后旧设备只是断连但历史密钥仍在），再落地 epoch 轮换（2.3）。**第一步独立可用，第二步是加强。**

## 3. 延迟恢复通道（路线 3，依赖 §1 生物识别 + §2.2 设备授权集）

### 3.1 状态机（内核持有，持久化到本机安全存储）

```
idle --bio_init--> pending(delay_deadline, op) --bio_confirm after deadline--> committed
                     |                                |
                     +--any device veto--> rejected   +--before deadline--> error(TooEarly)
```

- `op ∈ { reset_password, pair_new_device }`——**查看助记词永远不进此通道**（device-trust §2.1）。
- 延迟期默认 24h，可配置（`spark.settings.recoveryDelayHours`，本机）。

### 3.2 消息协议（走既有 DM 管道，全员广播）

```json
{ "type": "system/recovery", "kind": "initiated",  "op": "reset_password", "requestId": "<uuid>", "deadline": 1760086400000, "fromDevice": "<peerId>" }
{ "type": "system/recovery", "kind": "vetoed",     "requestId": "<uuid>", "fromDevice": "<peerId>" }
{ "type": "system/recovery", "kind": "committed",  "op": "...", "requestId": "<uuid>" }
```

- 发起：本机生物识别通过 → 写本地 pending 状态 + 广播 `initiated` 给全部已授权设备（复用 §2.1 通知管道）。
- 否决：任一已授权设备在 deadline 前广播 `vetoed`（UI 上是一键「不是我操作」按钮）→ 所有设备收到即作废该 requestId。
- 生效：deadline 后发起设备**再次生物识别确认** → 本地提交 + 广播 `committed`。提交时若收到过 veto 则拒绝。
- 时钟安全：deadline 用发起设备本地时钟 + 各设备收到 initiated 时记录本地到达时间，否决窗口按各设备本地时间独立判定（不信任单一时钟）。

### 3.3 命令契约

```
root_recovery_initiate({ op, delayHours? }) -> { success, requestId, deadline }   # 前置：生物识别已在壳层通过；delayHours 缺省 24h（补注 ①）
root_recovery_status() -> { state, requestId?, deadline?, op?, vetoed?, readyToConfirm? }
root_recovery_confirm({ requestId, newPassword? }) -> { success }                 # 前置：再次生物识别；内核校验 deadline 已过且无 veto；newPassword 仅 op=reset_password 必填（补注 ②）
root_recovery_veto({ requestId }) -> { success }                                  # 任何已授权设备可调
```

> 补注（2026-08-12 team-lead 拍板，实施设计见 [m4-m5-mobile-plan](m4-m5-mobile-plan) §4.5）：
> ① `delayHours?`：延迟窗设置（`spark.settings.recoveryDelayHours`）是前端 localStorage，内核不读前端存储，由壳层/前端读设置后透传；缺省 24h；接受最小 0.001h（≈3.6s）供真机测试经调试入口注入，UI 只暴露 24h。
> ② `newPassword?`：`reset_password` 生效需要新口令，confirm 时由 UI 一并收集（≥8 位，内核强度校验）；`pair_new_device` 时忽略。

### 3.4 安全留痕

安全日志记录 initiated/vetoed/committed 全事件（本机持久化 + 随 committed 广播），完成后本机展示提示。经配对通道出去的设备持有完整身份（最坏结果与助记词泄露等价），**延迟 + 否决是必需品，不可省略**。

## 4. 落地拆包建议

| 包 | 内容 | 依赖 | 可独立交付 |
|---|---|---|---|
| M1 | §2.1 新设备通知（协议 + 前端通知 UI） | 无 | ✅ 桌面端即可做 |
| M2 | §2.2 设备撤销（授权集 + 断连，不含轮换）+ 设备管理页撤销 UI | 无 | ✅ 桌面端即可做 |
| M3 | §2.3 device epoch 选择性轮换 | M2 | 内核重工程，单独排期 |
| M4 | §1 生物识别解锁 | 无 | 移动端专项（需真机验证） |
| M5 | §3 延迟恢复通道 + RecoverPage 移动端入口 | M4 + M2 | 移动端专项 |
