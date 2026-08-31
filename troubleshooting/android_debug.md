# Android 真机调试

> 本文记录 Spark 在 Android 真机上运行/调试的环境搭建与操作步骤（Tauri 2.x 移动端）。
> 内核/桌面开发见 [开发计划](../product/development_plan)，协议规格见 [协议规格专区](../protocol/overview)。

## 1. 前置环境（一次性）

Spark 移动端走 Tauri 2 的 Android 支持：Rust 内核交叉编译为 `.so`，Kotlin/Gradle 壳层打包 APK，真机经 USB 连接调试。桌面与移动端共用同一内核与前端。

### 1.1 需要安装的组件

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| **JDK** | 17+ | Gradle/AGP 构建必需 |
| **Android SDK** | cmdline-tools + platform-tools(adb) + platforms + build-tools | 真机连接与打包 |
| **Android NDK** | 27.x | Rust 交叉编译（C 依赖 cc 链） |
| **rust android targets** | aarch64/x86_64/armv7/i686-linux-android | `rustup target add` |

### 1.2 环境变量（写入 `~/.zshrc`）

```bash
export JAVA_HOME="$HOME/jdk17/jdk-17.0.2.jdk/Contents/Home"   # 视安装位置而定
export ANDROID_HOME="$HOME/Library/Android/sdk"
export ANDROID_SDK_ROOT="$ANDROID_HOME"
export NDK_HOME="$ANDROID_HOME/ndk/27.0.12077973"
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
```

> 注：本项目在 Intel macOS 上实测；Android 交叉编译的 C 依赖需要 NDK 的 clang 在 PATH 或显式指定 `CC_aarch64_linux_android`（tauri 会自动找到 NDK，一般无需手动设）。

## 2. 真机连接

1. 手机开启「开发者选项 → USB 调试」；
2. USB 连接电脑，授权弹窗允许；
3. 确认 adb 识别：

```bash
adb devices -l
# 输出形如：c92ba1ad  device product:onyx model:25053RT47C device:onyx ...
adb shell getprop ro.product.cpu.abi   # 预期 arm64-v8a
```

> 首次连接若显示 `unauthorized`，请在手机上勾选「始终允许」并重新授权。

## 3. 真机调试（开发热重载）

### 3.1 仅 Android 真机

```bash
cd code/app
npm run tauri android dev
```

- 会先起 vite dev server，再把 devUrl host 替换为局域网 IP（如 `192.168.31.99`），
  构建 APK 并安装到已连接设备；
- **关键前提**：vite dev server 必须监听 `0.0.0.0` 才能被真机访问——`vite.config.ts`
  的 `server.host` 已设为 `process.env.TAURI_DEV_HOST ?? false`，移动端由 tauri CLI
  注入该变量自动开启局域网监听；桌面端保持 localhost 绑定不变；
- Rust 内核热重载：改 Rust 后 dev 会自动重新交叉编译并重装（增量约 1 分钟）；
- 前端热更新：改 Vue/TS 后 vite 即时推送（真机 WebView 加载 devUrl）。

### 3.2 桌面 + Android 联调（共用一个 vite）

桌面端和 Android 真机同时开发调试（如 P2P 联调），共用一个 vite dev server：

```bash
cd code/app
npm run tauri dev android
```

`dev-multi.mjs` 会：

1. 先启动独立 vite dev server（`TAURI_DEV_HOST=0.0.0.0`，监听局域网）
2. 等 vite 就绪后，同时启动 `tauri android dev` 和 `tauri dev`（均通过
   `-c` 覆写 `beforeDevCommand` 为空，复用已运行的 vite）
3. 两端各自有独立的 `SPARK_DATA_DIR`（`.dev-data/instance-android` /
   `.dev-data/instance-desktop`），Ctrl+C 一次全退

> 注意：Android 真机必须和开发机在同一局域网（手机连 WiFi 或 USB 网络共享）。

### 3.3 首次构建耗时

首次构建需下载 Gradle 发行版 + AGP/AndroidX 依赖并全量交叉编译，耗时较长（10+ 分钟）；之后增量构建快很多。

### 3.4 常见问题

**`INSTALL_FAILED_UPDATE_INCOMPATIBLE`（签名不匹配）**
设备上已有旧签名安装包时出现。先卸载再重装：

```bash
adb uninstall com.spark.desktop
```

**`Waiting for your frontend dev server to start on http://<ip>:1420/...` 卡住**
dev server 未监听局域网地址。确认 `vite.config.ts` 的 `server.host` 处理了
`TAURI_DEV_HOST`；也可手动 `TAURI_DEV_HOST=0.0.0.0 npm run tauri android dev`。

**adb 设备状态显示 `offline`**
USB 连接不稳定导致。尝试：
- 重新插拔 USB 线缆
- 手机上重新授权 USB 调试（勾选「始终允许」）
- 换 USB 口或线缆
- `adb kill-server && adb start-server` 后重连

## 4. 真机构建（APK 产物，不依赖开发机网络）

```bash
cd code/app
npm run build && npx tauri android build
# 产物：src-tauri/gen/android/app/build/outputs/apk/<abi>/release/*.apk
```

构建后可手动安装：

```bash
adb install src-tauri/gen/android/app/build/outputs/apk/arm64/debug/app-arm64-debug.apk
```

## 5. 应用内自测要点

- 登录门：注册 RootID（生成 24 词助记词）→ 解锁；
- P2P：`测试页 → 节点面板`查看 peerId/监听地址、已连接节点数；
- 组织：创建组织 → 邀请成员（对方扫码/输入邀请码）→ 成员双向快照同步；
- 通讯录：扫码名片 / 输入 RootID 添加好友 → 双向确认；
- 消息：1:1 会话收发、已读回执、撤回、离线重发（对端不可达置 failed）；
- 多设备：同身份另一台设备扫本机名片配对 → 自消息跨设备同步。

## 6. 相关文件与命令速查

| 内容 | 位置/命令 |
| --- | --- |
| Android 壳工程 | `code/app/src-tauri/gen/android/`（`tauri android init` 生成） |
| Android 清单 | `gen/android/app/src/main/AndroidManifest.xml` |
| 移动端 UI | `code/app/src/components/MobileTabBar.vue` / `MobilePageTransition.vue` / `MobileBackBar.vue`、`stores/mobile-nav.ts` |
| adb 日志 | `adb logcat`（应用 tag 常见 `com.spark.desktop` / chromium） |
| 内核日志 | dev 下看终端输出（Rust `eprintln!` 会随 adb 转发或主进程 stdout） |

## start_p2p 在锁屏/后台网络受限环境永久阻塞（2026-08-31 真机实证）

现象：Android（MIUI，设备锁屏/keyguard 拉起、应用退后台）unlock 流程
`ensure_p2p_after_login → start_p2p` 中第二次 `[P2P_IDENTITY] loaded persisted keypair`
（即 `P2pNode::start` 内部）之后**永久无日志、无返回**——`start_p2p` 以
`runtime.handle().block_on(P2pNode::start(...))` 同步驱动（p2p_ops.rs），
`P2pNode::start` 内部的网络初始化步骤在网络受限（后台限制/captive portal
未验证）时无超时阻塞，连带 unlock 永不返回。设备解锁、应用回前台后同一
二进制正常（01:39 同 APK 解锁 + p2p + epoch 轮换全程 ~15s）。

影响：Android 上「锁屏状态启动应用/登录」可表现为卡在登录态；亦可能是部分
用户「登录后一直转圈」的成因之一。

处置：**已修复（2026-08-31）**——`start_p2p` 以 `tokio::time::timeout(30s)`
包裹 `P2pNode::start`（`kernel/p2p_ops.rs`），超时经 `p2p_start_error` 上报、
unlock 正常继续，后续登录/网络事件可重试。注意 `Handle::block_on` 不提供
reactor 上下文，timeout 计时器需先 `handle.enter()`（否则 panic
"no reactor running"，kernel_network 测试可复现）。内部各初始化步骤的
更细粒度超时仍可后续打磨。
