# 阶段四C Android 存活链路 — 评审记录

> 评审日期：2026-09-04 ｜ 评审角色：代码评审
> 被评审改动：Android 前台服务 + 系统通知 + 原生网络回调（Kotlin/JNI/
> Rust 命令层/前端 TS 四层）。
> 设计依据：[android-notifications](../architecture/p2p/android-notifications.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/）（Rust §三 / TS §四 分语言适用）｜
> 前轮：[sqlite-backend-review](sqlite-backend-review.md) 等。

## 1. 评审范围

- Kotlin（新）：`KeepAliveService.kt` / `NotificationHelper.kt` /
  `NetworkHelper.kt` + `MainActivity.kt`（渠道/权限/通知点击/注册）+
  `AndroidManifest.xml`（4 权限 + service 声明）。
- Rust（新/改）：`src-tauri/src/android_native.rs`（JNI 桥）、
  `commands/system.rs`（两通知命令）、`commands/p2p.rs` /
  `commands/identity.rs`（前台服务启停挂接）、`lib.rs`（注册 +
  命令注册）。
- 前端：`stores/notify.ts`（新，判流编排）+ api 三层 + App.vue 挂载 +
  `NetworkModule.vue` 文案 + `mock/notify.test.ts`（3 用例）。
- core 内核零改动（`p2p_network_changed` 既有）。

## 2. 检查项与结果

### 2.1 JNI 安全（android_native.rs）

- **GlobalRef/JavaVM 生命周期**：HELPER 静态格持有 (JavaVM, GlobalRef)——
  JavaVM 进程级存活无忧；GlobalRef 覆盖写时旧引用随 Option drop 释放；
  NotificationHelper 持有 `MainActivity`——`configChanges` 已声明全量
  （旋转不重建），Activity 实际寿命≈进程寿命，泄漏窗口≈进程死亡（系统
  回收）——与 `nativeSetActivity`/`nativeSetBiometricHelper` 先例同口径。
  观察项：未来若加 onDestroy 反注册更干净，不阻塞。
- **静态内核句柄槽**：register_kernel 前的回调到达 → KERNEL=None →
  静默跳过（安全）；register 在 `app.manage` 后 setup 内调用，时序正确。
- **线程附着**：`attach_current_thread_as_daemon`（线程死亡自动 detach）
  + 单锁作用域内建参数字符串 + 调用（Mutex 不可重入的拆分陷阱注释
  写明）；Java 异常 exception_check → describe → clear（挂起异常污染
  线程的坑，与 biometric_android.rs 同口径）。✅
- **binder 线程 → 内核**：`p2p_network_changed` = `Handle::block_on`（内核
  runtime 独立线程池，无死锁）；Tauri Mutex<Kernel> 最长持锁=长命令
  （join 轮询 ~10s）时 binder 线程等待有界可接受；回调经 500ms 去抖
  限频。✅

### 2.2 前台服务合规

- `foregroundServiceType="dataSync"` 声明（API 34+ 强制）+ onCreate 立即
  startForeground（5s 窗口无虞）；权限 FOREGROUND_SERVICE(+_DATA_SYNC)
  声明齐全；exported=false。✅
- **API 31+ 后台启动 FGS 限制**：`startKeepAlive` 全 Throwable 兜底 →
  false 静默降级（`ForegroundServiceStartNotAllowedException` 被吞为
  false，Rust 侧不冒泡）——启动时机是 start_p2p 成功（通常前台），
  后台重启场景由 START_STICKY 服务重启路径承接（onCreate 重挂通知，
  空转等内核接管，注释写明）。✅
- 不申请 REQUEST_IGNORE_BATTERY_OPTIMIZATIONS（商店敏感权限）+ 设置页
  如实文案引导手动加白——合规立场与设计 §5.3 一致。✅

### 2.3 通知安全

- PendingIntent 指向自家 MainActivity + FLAG_IMMUTABLE——extra
  （spaceKey/convId）来自消息数据，注入面无（最坏打开不存在会话，
  前端 pending-chat 收敛模式兜底）。✅
- notify.ts 判流：免打扰/前台跳过先于防抖登记（跳过的消息不推进防抖
  窗口——正确）；系统会话走泛化提醒**不含内容**（§2.2 口径落实）✅；
  非 Tauri 环境可选链 + catch 降级（规范 §4.4）✅。
- 观察项：通知 id = convId.hashCode() 的 32 位哈希碰撞会跨会话覆盖
  （罕见、装饰性反馈，可接受）；unreadCountOf 按 spaceKey 聚合。✅

### 2.4 网络回调

- 去抖逻辑：窗口内新事件替换未触发任务 ✓ 合并三连发；**发现并已修**
  （必须修 1）：`pending` 的读改写原在 ConnectivityManager 回调线程
  执行而任务体在主线程置空——非 volatile 字段跨线程 check-then-act
  竞态（最坏重复调度多弹一次内核通知，内核幂等无害，但不为竞态留窗）
  → 已修为全部经 `handler.post{}` 主线程串行；Kotlin 重编译验证
  （`gradlew :app:compileArm64DebugKotlin --offline --rerun-tasks`
  BUILD SUCCESSFUL；注：gradle 增量检查对本编辑误报 UP-TO-DATE，
  已用 --rerun-tasks 强制确认）。
- 双通路并存：内核防抖 + 地址快照比对幂等，浏览器事件保留为桌面通路
  ——无害冗余。✅

### 2.5 前端

- vitest 3 新用例钉住三条判流规则 + 防抖边界（恰好 3000ms 边界值
  恢复提醒——严格 `<` 语义正确）；vue-tsc/build 绿（开发自报，本轮
  评审复跑 vitest 470 绿）。
- 三层 api（types/command-map/index）逐字段对齐；`system_notify_*`
  命令返回 `()`（fire-and-forget）——与规范 §3.4「返回 Result」的
  偏差有先例（system-exit-app 同类），可接受。
- NetworkModule.vue 的 isAndroid 用 userAgent 判定（仅控文案显隐，
  用途与风险注释写明）。✅

### 2.6 gen/android 可重建性

- gen/ 目录惯例：MainActivity.kt 本就有手写定制先例（nativeSetActivity
  等），本批新增三 Kotlin 文件随该惯例；重新 `tauri android init` 会
  丢失手写件——建议（不阻塞）：在 gen/android 放 README 列手写件清单
  与恢复方式。

## 3. 发现问题与处置

### 必须修（评审已直接修复）

1. **NetworkHelper `pending` 跨线程竞态**（回调线程 × 主线程的
   非 volatile check-then-act）→ 去抖操作全部转入主线程 Handler 队列；
   Kotlin 强制重编译绿。

### 建议（不阻塞）

1. NotificationHelper 持 MainActivity 的 GlobalRef 无 onDestroy 反注册
   （与先例同口径，configChanges 全量声明下窗口≈进程死亡）——可后续加。
2. gen/android 手写件清单 README（可重建性）。
3. convId.hashCode() 通知 id 跨会话碰撞（罕见、装饰面）——观察项。
4. 真机联调清单（设计 §7 下半表）不变，随移动端批次。

## 4. 验证

- Rust：`cargo check --target aarch64-linux-android`（src-tauri）开发自报
  绿（评审未重跑交叉编译；本批 core 零改动）。
- Kotlin：评审修复后 `:app:compileArm64DebugKotlin --offline
  --rerun-tasks` BUILD SUCCESSFUL。
- core 全量：1222 绿（零改动，前轮已证）。
- 前端：vitest 470 绿（评审复跑）；vue-tsc/vite build 开发自报绿。
- assembleDebug 全链离线被挡（tauri-cli WebSocket 依赖）——与设计 §7
  环境边界一致，Kotlin/manifest 单任务已验证。

## 5. 结论

**修复后通过**（一处必须修 = NetworkHelper 线程竞态，已修+编译验证）。
JNI 生命周期/异常/线程附着核查成立；前台服务合规与降级路径完整；
通知注入面无；前端判流三规则有真断言。运行时行为验证留真机联调
（设计 §7 下半表清单不变）。
