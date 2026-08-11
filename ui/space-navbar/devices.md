# 设备管理模块设计（新设备通知 + 设备撤销）

> 状态：设计定稿（2026-08-11），随 M1/M2 实施落地。
> 契约：[m1-m2-implementation-plan](../../architecture/identity/m1-m2-implementation-plan.md) §3.4（M1 前端）/ §4.3（M2 壳层与前端）。
> 关联：[设置页面](settings.md)（设备管理入口位置）、[device-trust-and-biometric](../../architecture/identity/device-trust-and-biometric.md)。

---

## 1. 概述

设备管理（DevicesModule）展示同一身份下的全部设备（本机 + 已配对自设备），入口有两处：
MinePage「设备管理」菜单项 与 SettingsPage「个人设置 → 设备管理」模块项。

M1（新设备通知）：同身份新设备配对成功后，既有设备收到 `DeviceNoticeReceived` 事件 →
应用内 ElMessage 警告 + 两个入口的「设备管理」项红点；进入设备管理页红点清除，
当次查看中新设备卡片带「新加入」标记。

M2（设备撤销）：设备列表行提供「撤销」操作（本机除外），确认后该设备立即断连并
进入黑名单；已撤销设备行灰化展示（记录保留，作黑名单与灰态数据源），无操作按钮。

## 2. 布局与状态

### 2.1 设备列表行（第三栏）

```
正常设备行：
┌──────────────────────────────────────────────┐
│ 🖥 本机设备                            [在线] │
│    DESKTOP-ABC · Windows                     │
├──────────────────────────────────────────────┤
│ 🖥 小红的 MacBook        [新加入][离线][撤销] │  ← 当次查看的新设备
├──────────────────────────────────────────────┤
│ 🖥 旧手机                  [已撤销]      （灰） │  ← 已撤销行：整体灰化，无操作
└──────────────────────────────────────────────┘
```

- 行尾标签槽位（从左到右）：「新加入」（warning，仅当次查看）→ 「在线/离线」→「可更新」；
  已撤销行不再显示在线标签，只显示「已撤销」（info）。
- 「撤销」为 danger 文字按钮（`el-button text type="danger" size="small"」），仅
  **非本机且未撤销**的行显示；本机行无按钮（本机不可用走「锁定设备」）。
- 已撤销行灰化：名称/摘要/图标统一降到 `--spark-text-3`，行仍可选中查看详情
  （记录是黑名单与撤销时间的数据源，不删除）。

### 2.2 详情栏（第四栏 / 移动端抽屉）

- 已撤销设备：状态区显示「已撤销」标签，副文案「该设备已被撤销，无法连接本账号」；
  详情行追加「撤销时间」一行（revokedAt 格式化）；无撤销操作。
- 未撤销非本机设备：详情底部不重复放撤销按钮——操作收敛在列表行（单一口径，
  避免两处维护确认逻辑）。

### 2.3 入口红点

- MinePage 功能菜单「设备管理」项、SettingsPage「个人设置 → 设备管理」模块项：
  `pendingDeviceNotices.length > 0` 时包 `el-badge is-dot`（小红点，无数字）。
- 移动端两处菜单同型（同一模板循环，徽标逻辑一致）。
- 进入设备管理页（DevicesModule `onMounted`）即调 `markDeviceNoticesSeen()` 清红点；
  「新加入」标记以挂载瞬间的 pending 快照为准，本次查看内持续显示。

## 3. 交互流程

### 3.1 新设备通知（M1）

```
内核 DeviceNoticeReceived ──► App.vue listenP2pEvents 分支
                              ├─ stores/device-notices.handleDeviceNotice(data)
                              │    · deviceId 已存在 → 仅更新 ts，返回 false（不重复弹）
                              │    · deviceId === 本机 peerId → 忽略（返回 false）
                              │    · 新 deviceId → 入 pendingDeviceNotices + localStorage 持久化
                              └─ 返回 true 才 ElMessage（type: 'warning'）：
                                 「新设备「{deviceName}」加入了你的账号，
                                   如非本人操作请立即在设备管理中撤销」（红旗文案已拍板保留）
```

- 持久化：localStorage 键 `spark:device-notices:<rootId>`，按身份隔离；
  App 挂载拿到 rootId 后水合（重启后红点仍在）；读写一律 try/catch（隐私模式降级：
  当次提示与红点正常，重启后丢失）。
- 水合为**合并语义**（非整体替换）：rootId 未就绪窗口内到达的事件先入内存未持久化，
  水合时持久化列表 ∪ 内存项按 deviceId 去重（同设备取 ts 较新者）并落盘——
  否则窗口内到达的通知 toast 已弹但红点被水合冲掉。
- 本机 peerId 回写：DevicesModule `load()` 后取 `isSelf` 记录的 peerId 调
  `setCurrentDevicePeerId`（内核通知的 deviceId 是发送方 peerId，本机自收需排除）。

### 3.2 撤销设备（M2）

```
行「撤销」按钮 ──► ElMessageBox.confirm
                   标题：撤销设备『{deviceName}』？
                   正文（三条口径，逐字稳定）：
                     撤销后该设备将立即断连，不再同步。
                     撤销不会删除该设备上已有的数据，其已保存的聊天记录仍可查看。
                     离线设备将在其下次尝试连接时失效。
                   确认钮「撤销」（confirmButtonType: 'danger'），取消钮「取消」
   确认 ──► window.electronAPI.devices.revoke(deviceId)
            ├─ 成功：ElMessage.success('已撤销「{deviceName}」')；
            │        列表经既有 DeviceUpdated 监听自动刷新（事件携带 revokedAt 记录，
            │        监听为整单重载，天然生效）
            └─ 失败：按 Error.message 映射——
                     'Cannot revoke current device' → 「不能撤销当前设备：本机请使用「锁定设备」」
                     'Device not found'            → 「设备不存在或已被移除」
                     其余                          → 「撤销失败：{message}」
```

- 行容器用 `<div>` 而非 `<button>`（行内嵌撤销按钮，HTML 不允许 button 套 button；
  视觉由 `.mine-list-item` 类保证与既有列表行一致），撤销按钮 `@click.stop` 不触发行选中；
  div 行容器补 `role="button"` + `tabindex="0"` + `@keydown.enter/space`（space prevent 防滚动）
  与 `:focus-visible` 焦点环，保住键盘可达性。
- 撤销是单设备单发操作，不加 loading 态列表锁；失败文案给全原因。

## 4. 降级与边界

- **非 Tauri 环境**（vitest / 纯前端预览）：`listenP2pEvents` 订阅失败静默（既有模式）；
  `devices.list/revoke` 经 electronAPI 桩返回 null/报错，DevicesModule `load()` 既有
  try/catch 兜住；store 的 localStorage 读写 try/catch 降级为当次会话内存态。
- **best-effort 边界**（契约已声明）：窗口在后台/离线时收不到通知不补投，
  用户回应用后看到红点；离线被撤销设备在其下次尝试连接时才失效。
- **老版本盲区**：未升级端不识别 `revokedAt` 字段，黑名单不生效——全端升级前
  撤销语义不闭拢（协议文档与方案 §5 如实标注，UI 不做额外承诺文案）。
- **解除撤销**：M2 无 un-revoke 路径；同 deviceUid 换新 peerId 重新配对是唯一恢复方式。

## 5. 实现收敛点

| 点 | 位置 |
|---|---|
| `DeviceNoticeReceived` 事件类型 | `api/types.ts` `P2pEventDto` 联合 |
| 通知 store（幂等/持久化/已读） | `stores/device-notices.ts` |
| 事件分支 + ElMessage | `App.vue` 既有 `listenP2pEvents` |
| 入口红点 | `pages/MinePage.vue` / `pages/SettingsPage.vue` 菜单循环 `el-badge is-dot` |
| 新加入/已撤销/撤销交互 | `components/mine/DevicesModule.vue` |
| 撤销命令收敛 | `api/command-map.ts`（`root-revoke-device`）+ `api/index.ts` `devices.revoke` + `types.ts` `DeviceRevokeResult`、`DeviceDto.revokedAt` |
| 安全日志收敛（无 UI） | `api/command-map.ts`（`security-log-list`，limit 可选透传）+ `api/index.ts` `devices.securityLogList` + `types.ts` `SecurityLogEntryDto`/`SecurityLogListResult` |
