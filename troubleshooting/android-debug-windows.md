# Android 真机调试（Windows 开发机，2026-08 实测）

> 目标：Tauri v2（`code/app`）在 Android 真机上的 dev 模式调试与热重载。
> 移动端布局 = `≤768px` 的 `isMobileLayout` 分支（stores/ui-layout.ts），真机即走这套。
> 实测机型：Redmi（Android 16 / arm64-v8a）。
>
> 另见 [Android 真机调试（macOS）](android_debug.md)。

## 1. 环境

```powershell
$adb = "D:\Android\sdk\platform-tools\adb.exe"   # adb 不在 PATH，用绝对路径
& $adb devices                                   # 真机串号，如 c92ba1ad
$env:JAVA_HOME = "D:\Android\jdk17"              # JAVA_HOME 默认未设，必须显式指定
# ANDROID_HOME=D:\Android\sdk；NDK_HOME=D:\Android\sdk\ndk\26.1.10909125
```

## 2. 失败经验（已踩的坑与解法）

**① Windows 符号链接权限（首次构建必踩）**
- 现象：`tauri android dev` 编译完 Rust 后失败：`Failed to create a symbolic link ... Creation symbolic link is not allowed for this system`。
- 原因：tauri CLI 要把 `target/aarch64-linux-android/debug/libspark_app_lib.so` **软链**进 `gen/android/app/src/main/jniLibs/<abi>/`，Windows 创建符号链接需要 `SeCreateSymbolicLinkPrivilege`。
- 解法：用**管理员** PowerShell 跑构建；或开启 Windows「开发人员模式」。注意：开发人员模式对**已登录会话不生效**（需注销重新登录，重启 VS Code 不够）；当前账户在 Administrators 组但被 UAC 过滤，管理员终端即可。

**② 旧包签名冲突（INSTALL_FAILED_UPDATE_INCOMPATIBLE）**
- 现象：`adb install` 报 `Existing package com.spark.desktop signatures do not match newer version`。
- 原因：设备上已有不同签名（debug key 更换/旧包）的同包名应用。
- 解法：先卸载再装。注意小米双开/多用户：`adb uninstall` 可能报 `DELETE_FAILED_INTERNAL_ERROR`、`pm uninstall --user 0` 报 `not installed for 0`（包装在其它用户/空间）——直接**在手机上手动卸载**最省事。

**③ gradle 重编丢失 dev 上下文（最关键，APK 误加载 tauri.localhost）**
- 现象：装好后手机显示 `http://tauri.localhost/ 无法加载 net::ERR_CONNECTION_REFUSED`。
- 原因：`tauri android dev` 中 gradle 的 `rustBuildArm64Debug` 任务（`gen/android/buildSrc/.../BuildTask.kt` → `tauri android android-studio-script`）会**不带 dev 环境变量重编 Rust 库**，把 devUrl 覆盖成生产自定义协议 `http://tauri.localhost`，真机自然连不上。
- 判定：APK 内 `lib/arm64-v8a/libspark_app_lib.so` 的哈希 ≠ `target/aarch64-linux-android/debug/libspark_app_lib.so`；或 WebView 报错指向 `tauri.localhost` 而非 devUrl。
- 解法：见 §3 手动 dev 流程（不依赖管理员、完全可控）。

**④ 其它**
- vite 绑定：devUrl 为 `http://localhost:1420`，真机须经 `adb reverse tcp:1420 tcp:1420` 访问，**vite 必须监听 0.0.0.0**（`$env:TAURI_DEV_HOST="0.0.0.0"; npm run dev`）；只绑局域网 IP 时 reverse 到本机 localhost 会被拒绝。
- 全新安装无数据时 App 停在 RootGate 注册/登录页，属正常；注册本地 RootID 后进入主界面。

## 3. 成功流程（已验证，无需管理员）

```powershell
# ① dev 环境重编 Rust 库（纯 cargo，不碰 jniLibs 软链接，绕开权限与 ③ 号坑）
$ndkbin="D:\Android\sdk\ndk\26.1.10909125\toolchains\llvm\prebuilt\windows-x86_64\bin"
$env:TAURI_ENV_DEBUG="true"                       # 关键：把 devUrl 写进二进制
$env:ANDROID_NATIVE_API_LEVEL="24"
$env:TARGET_CC="$ndkbin\aarch64-linux-android24-clang.cmd"      # cc-rs 编译 C 依赖(aws-lc 等)必需
$env:TARGET_CXX="$ndkbin\aarch64-linux-android24-clang++.cmd"
$env:TARGET_AR="$ndkbin\llvm-ar.exe"
$env:CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER="$ndkbin\aarch64-linux-android24-clang.cmd"
$env:CARGO_TARGET_AARCH64_LINUX_ANDROID_RUSTFLAGS="-Clink-arg=-landroid -Clink-arg=-llog -Clink-arg=-lOpenSLES"
$env:ANDROID_HOME="D:\Android\sdk"; $env:NDK_HOME="D:\Android\sdk\ndk\26.1.10909125"
cd code/app/src-tauri; cargo build --target aarch64-linux-android --lib

# ② gradle 打包，跳过会重编的 tauri 任务
#    （jniLibs 里的 .so 是软链接指向 target，dev 库会自动随 ① 生效）
$env:JAVA_HOME="D:\Android\jdk17"
cd code/app/src-tauri/gen/android; .\gradlew.bat assembleArm64Debug -x rustBuildArm64Debug

# ③ 起 dev server（必须 0.0.0.0）→ 安装 → reverse → 启动
cd code/app; $env:TAURI_DEV_HOST="0.0.0.0"; npm run dev
& $adb -s c92ba1ad install -r code/app/src-tauri/gen/android/app/build/outputs/apk/arm64/debug/app-arm64-debug.apk
& $adb -s c92ba1ad reverse tcp:1420 tcp:1420
& $adb -s c92ba1ad shell am start -n com.spark.desktop/.MainActivity
```

验证与热重载：
- 打包正确性：APK 内 `.so` 与 `target/.../debug/libspark_app_lib.so` 哈希一致（`Get-FileHash`）；
- UI 已渲染：`adb exec-out screencap -p > s.png` 截屏查看；logcat 无 `ERR_CONNECTION` / `FATAL` / `AndroidRuntime`；
- 热重载生效：改前端后 vite 终端出现 `[vite] hmr update ...` 记录，手机自动刷新；
- 停掉调试：关 vite 进程 → `adb shell am force-stop com.spark.desktop` → `adb reverse --remove tcp:1420`。

完整 `tauri android dev`（管理员终端）仍可用于首次全量构建 / 改动 Rust 内核后重编，但注意避开 ③ 号坑（其 gradle 重编会退回生产 URL）；日常改前端走 §3 即可。

## 4. 手动 debug 打包（内嵌前端，免 dev server）

> 与 §3 的 dev 模式相对：这是「**debug 包**」——前端 dist 内嵌进 APK、离线可用，
> 适合发给真机做功能验收（不需要 PC 在线、不需要 reverse）。改内核/前端后出包都用这条链。
> 2026-08 在 Redmi（Android 16 / arm64-v8a）上反复实测。

**与 dev 模式的关键区别在前端来源**：tauri-codegen 按 `custom-protocol` 特性决定内嵌 dist 还是引用 devUrl（tauri-macros context.rs：`dev = cfg!(not(feature = "custom-protocol"))`）。手动 cargo 构建**必须显式带这个 feature**，否则打进包的是 `http://localhost:1420`，手机打开就是黑屏/连接拒绝。

```bash
# ① 构建前端 dist（tauri-build 在下一步把它嵌进 .so）
cd code/app && npm run build

# ② 交叉编译内核库（NDK 环境变量：直接跑 cargo 时不会自动配，gradle 驱动时才配；
#    用 API 24 的 clang——API 21 缺 getifaddrs 链接不过）
cd src-tauri
NDKBIN='D:\Android\sdk\ndk\26.1.10909125\toolchains\llvm\prebuilt\windows-x86_64\bin'
export CC_aarch64_linux_android="$NDKBIN/aarch64-linux-android24-clang.cmd" \
       AR_aarch64_linux_android="$NDKBIN/llvm-ar.exe" \
       CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER="$NDKBIN/aarch64-linux-android24-clang.cmd"
cargo build --target aarch64-linux-android --features tauri/custom-protocol

# ③ .so 放进 gradle 工程（开了 Windows 开发者模式后此处可能已是硬链接，跳过即可）
cp -f target/aarch64-linux-android/debug/libspark_app_lib.so \
     gen/android/app/src/main/jniLibs/arm64-v8a/

# ④ gradle 打包（排除四个 rustBuild 任务：它们会调 npm.bat 重走 CLI 构建，
#    且在符号链接那步失败；.so 已手动就位）
cd gen/android
JAVA_HOME='D:\Android\jdk17' ./gradlew.bat assembleDebug \
  -x rustBuildArm64Debug -x rustBuildArmDebug -x rustBuildX86Debug -x rustBuildX86_64Debug

# ⑤ 装机（MIUI 会弹确认框，手机上点「继续安装」；装不动就 push 后文件管理器装）
adb install -r app/build/outputs/apk/arm64/debug/app-arm64-debug.apk
```

**这条链路上的坑（全部实测）**：

- 忘带 `--features tauri/custom-protocol` → 黑屏报 `localhost:1420`（前端没内嵌）；
- NDK 用 API 21 → `getifaddrs` 链接失败（arm64 用 24）；
- 直接跑 gradlew 不排除 rustBuild → `npm.bat not found` 或符号链接权限错误（② 号坑同源）；
- 直接 `cargo build` 后管道接 `| tail` 会吞掉 cargo 的非零退出码——链路里要注意（`set -o pipefail` 或分步）；
- `adb install` 报 `INSTALL_FAILED_USER_RESTRICTED`：MIUI 确认框被点掉/超时，重发命令并盯屏点允许，或 push 到 `/sdcard/Download/` 用文件管理器装；
- debug 包 ~490MB 大头是未裁剪的调试符号，发布走 release 构建 + 签名 keystore（未排期）。

**Android 平台已踩过的内核级坑**（修复均已进 main）：websocket 传输层在 Android 必崩（hickory DNS 读 /etc/resolv.conf 不存在）→ Android 禁用 ws；mdns 需 `CHANGE_WIFI_MULTICAST_STATE` + MainActivity 持 MulticastLock；返回键退出改 `moveTaskToBack`（`app.exit(0)` 触发 Adreno GL 析构 FORTIFY 崩溃）；名片通配地址展开（if-addrs）。
