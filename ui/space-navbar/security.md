# 安全设置模块（M4 生物识别 / M5 延迟恢复）

> 范围：`code/app/src/components/mine/SecurityModule.vue` 及其子面板、
> `LoginPage.vue`、`RecoverPage.vue`、`stores/recovery.ts`、
> `utils/biometric.ts`。

## 总体约定

- 仅移动端渲染「生物识别解锁」与「忘记密码重置/延迟恢复请求」入口；
  PC 端 `biometric_check` 恒返回 `available: false`，SecurityModule 不渲染该两项。
- 所有壳层命令走 `api/index.ts` 收敛点，组件不直接 `invoke`。
- 生物识别凭据只保存在本机安全芯片/Keystore；修改密码后后台自动重刷凭据（口令保鲜）。

---

## M4 生物识别解锁

### 状态定义

`BiometricStatusDto`：

- `available`：设备/平台是否支持
- `enrolled`：是否已录入指纹/人脸
- `hasSecret`：是否已写入本机凭据

三项任一不满足，详情面板置灰并给出说明，开关禁用。

### 设置入口（SecurityModule 第三栏）

```
┌─────────────────────────────────────┐
│ 安全设置                            │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  │
│  [🔑] 修改密码                      │
│       需验证当前密码                  │
│  [🔒] 自动锁定                        │
│       N 天未使用后需重新输密码         │
│  [👆] 生物识别解锁   ← 仅移动端        │
│       已开启 / 当前设备不支持          │
│  [⚠️] 忘记密码重置   ← 仅移动端        │
│       忘记密码时延迟重置               │
└─────────────────────────────────────┘
```

### 开启流程

```
┌─────────────────────────────────────┐
│ 生物识别解锁                         │
│                                     │
│ 使用指纹或人脸快速解锁当前身份。        │
│ 凭据仅保存在本机安全芯片/Keystore。    │
│                                     │
│ 设备支持        支持                 │
│ 已录入生物特征   已录入               │
│ 已保存解锁凭据   已保存               │
│                                     │
│ 输入当前密码以开启                    │
│ ┌───────────────────────────────┐   │
│ │ 当前密码                       │   │
│ └───────────────────────────────┘   │
│            [取消] [开启生物识别解锁]  │
└─────────────────────────────────────┘
```

1. 用户输入当前密码；
2. 调用 `biometric_store_password`（内核验证密码后调系统 Prompt 写芯片）；
3. 成功则 `spark.settings.biometricUnlock = true`。

### 关闭流程

开关关闭 → 调用 `biometric_delete` → 清除 `spark.settings.biometricUnlock`。

### 登录页自动解锁

```
┌─────────────────────────────────────┐
│ 用户登录                             │
│  [头像] 当前身份                      │
│                                     │
│  登录密码                            │
│  ┌───────────────────────────────┐   │
│  │                               │   │
│  └───────────────────────────────┘   │
│  [登录]                             │
│  使用指纹/人脸      ← 可手动重试       │
└─────────────────────────────────────┘
```

- `onMounted`：若 `biometricUnlock` 开启且 `hasSecret` 为真，自动调 `biometric_unlock`；
- 成功且 `rootId` 与当前活动身份一致 → `emit('login', password)`；
- `rootId` 不匹配 / `key-invalidated` / `no-secret` → 删除凭据、关闭设置项、提示「生物识别已失效」；
- `user-cancelled` → 静默落回密码框，保留「使用指纹/人脸」手动按钮。

### 口令保鲜

- `RootGate.handleLogin`：密码登录成功后，若设置项开启，后台 `biometric_store_password(password)` 重存；
- `SecurityModule` 改密成功：若设置项开启，用新密码再存一次（再弹一次系统认证）。

---

## M5 延迟恢复

### 数据模型

`stores/recovery.ts`：

- `pendingRecovery`：本机发起的请求，由 `root_recovery_status` 水合；
- `inboundRecovery`：他机发起的待否决请求，按 `spark:recovery:inbound:{rootId}` 持久化。

倒计时通过全局 1 秒定时器刷新 `now` ref，UI 用 `remainingMs()` 计算。

### 发起流程（SecurityModule 忘记密码重置）

```
┌─────────────────────────────────────┐
│ 忘记密码重置                         │
│                                     │
│ 发起后进入 24 小时公示期，期间任一    │
│ 已登录设备都可否决。公示期结束后需     │
│ 再次验证生物识别并设置新密码。         │
│                                     │
│  [取消] [发起忘记密码重置]            │
└─────────────────────────────────────┘
```

1. `ElMessageBox` 确认；
2. `biometric_unlock` 仪式获取密码；
3. `root_recovery_initiate({ op:'reset_password', delayHours:24 })`；
4. 成功后刷新 `root_recovery_status` 显示 pending 卡片。

### Pending 卡片

```
┌─────────────────────────────────────┐
│ 等待公示期结束                         │
│ 请求 ID：xxx                          │
│ 确认窗口剩余：23小时15分                │
│          [尚未到确认时间]               │
└─────────────────────────────────────┘
```

当 `readyToConfirm && pending.state === 'initiated'` 时按钮变为「确认重置」：

1. `biometric_unlock` 仪式；
2. 显示新密码表单；
3. `root_recovery_confirm({ requestId, newPassword })`；
4. 成功提示「密码已重置，建议重新导出备份二维码并重新备份助记词」。

### 他机发起（否决 UI）

P2P `RecoveryUpdated { state:'initiated' }` 触发全局 `ElMessageBox`：

```
┌─────────────────────────────────────┐
│ ⚠️ 安全提醒                          │
│ 设备『Alice 的 iPhone』正在发起密码   │
│ 重置，若非本人操作请否决。             │
│        [稍后处理] [否决此操作]        │
└─────────────────────────────────────┘
```

同时 SecurityModule 入口变为「延迟恢复请求」红色项，详情卡片显示否决倒计时：

```
┌─────────────────────────────────────┐
│ 来自『Alice 的 iPhone』的恢复请求     │
│ 该设备正在发起密码重置。               │
│ 否决窗口剩余：5小时30分                │
│              [否决此操作]              │
└─────────────────────────────────────┘
```

`state:'vetoed'/'committed'` 时：`ElMessage.info` 告知并清除卡片。

### RecoverPage 延迟恢复 tab（仅移动端）

```
┌─────────────────────────────────────┐
│ [助记词] [延迟恢复]                  │
│                                     │
│ 没有进行中的延迟恢复请求。             │
│ 若你仍登录着一台可信手机，可在该手机   │
│ 上发起「忘记密码重置」，公示期结束后   │
│ 在本机确认即可重新设置密码。            │
└─────────────────────────────────────┘
```

有 pending 时显示状态 + 剩余时间 + 指引「解锁后在安全设置里确认」。

---

## 错误文案映射

| 错误码 | 文案 |
| --- | --- |
| `TooEarly` | 尚未到确认时间 |
| `RecoveryVetoed` | 该请求已被否决 |
| `RecoveryPending` | 已有进行中的恢复请求 |
| `RecoveryNotFound` | 请求不存在或已结束 |
| `VetoWindowExpired` | 否决窗口已过 |
| `UnsupportedOp` | 该操作暂不支持 |
