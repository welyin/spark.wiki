# 测试体系

> 分层验收：字节级向量 → 模块单测 → 集成对跑 → 双端互通 → 市场 e2e → GUI 人工验证。任一层的协议行为变更，先改 spec 与向量，再改实现。

## 1. Golden vectors（字节级对齐的根基）

- 位置：`code/spec/vectors/`（identity.json / org.json / sync-evidence.json / dm_envelope.json），前三个从旧 TS 实现反向提取，dm_envelope 随 `/spark/dm/1.0.0` 直连协议规格新增；
- 覆盖：canonical JSON 序列化（含嵌套字符串化、整数型 key 数值序）、身份派生与加解密、payloadHash/dataHash/链式条目 hash、版本向量全分支、邀请码/claim 线形、dm 信封（Ed25519 根身份签名）线形；
- 标准：每个算法至少 3 组向量，Rust 侧逐字节对齐；
- 执行：`code/core` 的 `tests/identity_vectors.rs` / `org_vectors.rs` / `sync_evidence_vectors.rs` / `dm_envelope_vectors.rs` 随 cargo test 自动跑。

## 2. Rust 单测与集成测试

```bash
cd code/core && cargo test          # 测试全绿，数量以仓库实测为准
```

- 模块单测：identity / storage / schema / sync / evidence / collection / org / data-mgmt / p2p / contact / message 各模块内联单测（另有 `unit_*.rs` 聚合文件），含 p2p/plugin_announce（广播声明 codec/PoW/校验链/索引 store）；
- 集成测试（`code/core/tests/`，按域拆分为 `kernel_*.rs` / `p2p_*.rs` / `sync_apply_*.rs` 多文件）：
  - 身份与数据：`kernel_identity.rs`（身份全生命周期、备份与助记词恢复）、`kernel_docs.rs`（文档写入+存证+重启）、`kernel_purge.rs`（purge 守卫、用量与清理）；
  - 组织：`kernel_org.rs`（组织创建/副本概览）、`kernel_invite.rs`（邀请/claim，含真实 P2pNode 扮演邀请方的 accept_invite 全流程与双 kernel 互连对跑的组织同步编排）；
  - 网络：`kernel_network.rs` / `kernel_p2p.rs`（P2P 启停与事件）、`p2p_basic.rs` / `p2p_dht.rs`（真实协议栈多节点场景）；
  - 消息与通讯录（新链路）：`kernel_message.rs`（dm 发送失败落库/重发/撤回窗口/入站持久化）、`p2p_dm.rs`（**双节点 dm 投递与好友申请互推对跑**，真实 `/spark/dm/1.0.0` 直连）、`kernel_contact.rs`（好友/申请/标签分组/拉黑、申请发送解析与重启持久化）；
  - 插件分发：`p2p_plugin_announce.rs`（`/spark/plugin-announce/1.0.0` gossipsub 声明广播、PoW 校验、relay 资历门控）；
  - 同步裁决：`sync_apply_append_only.rs` / `sync_apply_lww.rs`（水位线拦截、append-only 幂等/拒绝、LWW 分支）。

桌面壳层：

```bash
cd code/app/src-tauri && cargo test --lib   # 命令层 *_inner 直调 + 市场服务 + 懒惰核查
```

- 市场服务（`src-tauri/src/market/tests/`）：install / updates / reconcile / wire / e2e（官方签名链）+ repo（仓库锚定：id 解析规范化、URL 模板、镜像展开、声明双源交叉、id 一致性校验）+ sideload（.spkg 侧载：inspect/import、整包与逐文件哈希复核）+ uninstall（卸载与墓碑防复活）；
- 广播懒惰核查（`src-tauri/src/announce_verify.rs` 内联单测）：核查队列、verified 终态回写内核索引。

跨进程 e2e（真实 P2P 协议栈多实例全链路）：

```bash
cd code/core && cargo build --example e2e_node
cd code && python3 scripts/e2e/run_all.py    # 全量；可加场景名过滤，如 run_all.py chat
```

- `core/examples/e2e_node/`：stdio JSON 行驱动的 kernel 节点（35 个业务命令直通
  kernel 同步 API，p2p 事件异步透出，`--data-dir`/`--preferred-port` 参数）；
- `scripts/e2e/`：Python3 纯标准库场景运行器（wait_event/poll_until 断言，
  不用固定 sleep）。5 个场景：friends（申请/接受/复合 id/拉黑拒收）、chat
  （收发/未读/已读/撤回/离线 failed→resend→delivered/link 截断与非法 url 丢弃）、
  profile（资料变更推送）、org（DM 邀请全流程 + 系统会话卡片 + 双向快照同步 +
  组织昵称/logo 传播）、devices（同身份设备配对自动接受 + 自消息跨设备同步）；
- 已知边界：好友申请「接收方主动发起询问」无出站命令（xfail，p2p-messages §19.2
  边界③）；org-add-member 后立即发邀请存在拨号竞争（邀请 dm 尽力投递无重试，
  场景内等推送落地再发，UI 连发同样可能踩到，待内核加重试/串行化）；内容型
  dm kind 共享 per-peer 1s 限流桶（脚本按限流节奏发）。

## 3. Rust↔TS 双端互通实验（阶段②收官，PASS）

驱动：Rust 例程 `code/core/examples/lab_node.rs`（stdio JSON 行协议）对阵旧 TS `npm run p2p:lab -- interop`，全程真实 libp2p 协议栈（noise、gossipsub、identify），非 mock。四场景全过：

| 场景 | 内容 |
| --- | --- |
| A 互连 | multistream-select 协商出 `/yamux/1.0.0`；gossipsub topic 互见；版本探测双向 |
| B 双向签名 update | Rust 验 TS 的 PEM、TS 验 Rust 的 SPKI DER base64；两侧落库回调均触发 |
| C node-announce | 双向验签通过，verified 入池 |
| D peer-exchange | 双向请求响应并入池 |

实验发现的真实线级不一致仅版本协议一处（修 Rust 侧）；muxer 与公钥线形差异按迁移桥接破例收口，TS 其余协议面未动。细节与协议坑位记录见 [protocol/p2p-messages.md](p2p-messages)（含 gossipsub 配置、直连读帧、冷却计时等 11 条实现注意）。

## 4. renderer 单测（vitest）

```bash
cd code/app && npm run test:unit   # 测试全绿，文件与用例数以仓库实测为准
```

覆盖（vitest 同时收集 `src/**`、`../plugins/**`、`../packages/**`）：

- invoke 适配层（`src/tests/renderer/plugin-sdk-browser.test.ts`：域解析、权限透传、错误形状）；
- 插件桥与沙箱：`packages/plugin-sdk/tests/bridge.test.ts`（桥协议握手/调用/事件/心跳编解码与版本协商）、`src/tests/renderer/plugin-bridge-dispatcher.test.ts`（三重过滤、view 裁剪、messages 域身份注入、identity:sign 使用时询问）、`plugin-watchdog.test.ts`（心跳超时、崩溃环自动停用）、`plugin-iframe-host.test.ts`（srcdoc 宿主与握手）、`plugin-card-actions.test.ts`（卡片 action 归属校验与路由）；
- 市场探索（`src/components/apps/apps-explore.test.ts`：收录/探索分区、随机洗牌与换一批、搜索稳定序、verified 增量并入）；
- spark-example 插件业务（`plugins/spark-example/tests/example.model.test.ts` / `example.service.test.ts`：仅主管理员发帖、260 字上限、评论回复结构、orgId 维度同步回归、发帖通知 sendAppMessage 摘要）；
- 消息/通讯录 mock 接入层（会话与消息水合、发送/重发/撤回状态机、标签分组树）与拼音首字母等纯逻辑。

## 5. 插件市场端到端（file:// 链路，PASS）

```bash
# 1) 构建插件产物并打包真实产物
cd code/plugins
npm run build:example      # vite 多入口构建 → spark-example/dist/
npm run package:example    # 打包签名 → app/dist-market/plugins/spark-example/

# 2) 市场服务单测 + 真实产物 e2e（opt-in）
cd ../app/src-tauri
cargo test --lib
SPARK_MARKET_E2E_RELEASE_DIR=$PWD/../dist-market/plugins \
SPARK_MARKET_E2E_PUBLIC_KEY_PEM="$(cat ../dist-market/plugins/spark-example/update-manifest.pub.pem)" \
  cargo test --lib e2e_real_release_artifacts
```

e2e 覆盖：默认公钥拒装（反）→ env 公钥 reconcile 标装（正）→ file:// 复制安装 → .spkg 内逐文件 sha256/size 一致性 → 同版本 check 为 up-to-date。

## 6. GUI 人工验证清单（阶段③收尾，删除 TS 主进程前必过）

逐项在新 Tauri PC 壳上人工过一遍；全部通过后才删除旧 TS 主进程。

**单机多开（无需多台电脑）**：`npm run tauri dev N` 一条命令起 N 个实例
（`npm run tauri dev` 仍是单实例，行为不变）——实例 1 拉起 vite dev server，
其余实例经 `-c` 覆盖跳过 beforeDevCommand 复用同一 dev server；每实例独立
数据目录 `app/.dev-data/instance-<i>`（已 gitignore；sled 单目录独占必须隔离，
监听端口自动避让）；Ctrl+C 一次全部退出（同进程组收信号，包装器 10s 宽限后
兜底强杀）。各实例各自注册身份、互扫名片即可走通加好友/聊天/组织邀请全流程；
想清空重来删掉 `app/.dev-data/` 即可。

内核层全链路另有自动化 e2e：`cargo build --example e2e_node && python3 scripts/e2e/run_all.py`
（stdio 驱动真实 kernel 实例 + 场景断言，见 §2），GUI 走查只需关注前端显示问题。

**身份**
- [ ] 注册新身份（中文助记词展示、昵称必填、头像可选/自动生成）
- [ ] 助记词恢复（空格/连写、错字高亮、英文词表兼容、恢复即重设密码）
- [ ] 二维码备份与图片上传恢复（密码错误 vs 数据损坏的区分提示）
- [ ] 切换用户（多账号列表、数据目录隔离）
- [ ] 编辑资料（改昵称/换头像/恢复自动头像）

**组织与同步**
- [ ] 创建组织（名称/描述 + 可选基础插件 + 可选 logo）
- [ ] 邀请码生成与加入全流程（双实例：预录 → 凭码直连回拉 → claim 回填地址）
- [ ] 组织详情"副本 m/K"标签与成员"最近同步"列
- [ ] 双实例互连：插件数据（微博发帖/评论）双向同步可见

**消息**
- [ ] 会话列表：置顶在前/按最近消息排序、未读角标、搜索、空状态
- [ ] 1:1 单聊发送：状态流转 sending → delivered → read；对端不可达置 failed，可手动重发
- [ ] 双实例互发：对方消息实时到达（ChatReceived 事件推送），已读回执
- [ ] 撤回（2 分钟窗口内）、逐条删除
- [ ] 草稿：输入中切换会话后回来保留
- [ ] 会话更多操作：置顶、免打扰、清空聊天记录、删除会话
- [ ] 链接预览卡片（白名单域名识别）
- [ ] 标题未读数：document.title 显示 `(n) 星火 Spark`，清零恢复

**通讯录**
- [ ] 好友申请双向确认（双实例：扫码名片解析节点地址 → 申请/接受互推实时入账）
- [ ] 我的名片二维码（编码真实节点名片：RootID + peerId/监听地址）与扫码添加好友
- [ ] 个人空间联系人默认包含自己；给自己发消息即向已配对设备同步
- [ ] 拉黑生效（入站消息/申请被拒、对方收 failed）与取消拉黑
- [ ] 标签分组：创建标签、编辑标签成员、按分组树筛选
- [ ] 列表首字母分类（拼音首字母分组）与搜索（名字/备注/标签/RootID）

**应用与市场（新 UI）**
- [ ] 应用列表：已安装分组展示、右键移动分组
- [ ] 市场浏览：收录/探索分区切换、列表、分类筛选、应用详情页
- [ ] 探索页：随机排序 + 「换一批」洗牌、搜索直达（名称/简介/id）、verified 增量并入提示「换一批查看」
- [ ] 按仓库地址安装：解析 → 预览名称/图标/简介/权限 → 授权安装；目录外已装插件合成市场条目
- [ ] .spkg 侧载：inspect 预览（含整包 sha256 核对）→ import 复核安装；仓库不可达时安装失败提示侧载路径
- [ ] 发布声明（开发者）：解析 spark-plugin.json 预填 → 确认 → PoW 广播；懒惰核查后 verified 进探索页
- [ ] 安装 / 启用 / 禁用（个人空间安装；组织空间管理员统一启用/禁用，非管理员弹确认框）
- [ ] 检查更新与升级（file:// 本地包链路，同 §5 e2e 的手工对照）

**插件沙箱（iframe 运行时）**
- [ ] 插件视图经 iframe 加载（iframe 为唯一加载路径；Windows 走 `http://plugin.localhost` 源）
- [ ] 熔断：插件无响应 → 心跳覆盖层提示，可关闭实例；反复异常 → 自动停用，应用列表置灰 + 「已停用」徽标
- [ ] 停用后手动重新启用恢复可用；停用状态重启后保留
- [ ] 插件改动 `npm run build:example` 重建后重开视图即生效；DevTools 可切到插件 iframe 上下文调试

**设置页与个人中心**
- [ ] 我的资料：昵称/头像编辑，扩展字段（性别/地区/签名）编辑与展示
- [ ] 组织身份卡片：我的组织资料编辑、「使用个人身份」开关（当前本地生效）
- [ ] 备份：二维码/助记词备份统一验密流程
- [ ] 网络状态卡片：普通/高级模式切换、连接状态展示
- [ ] 设置页：当前空间/系统设置各分组展示（未生效开关组有 mock 说明）

**插件与应用会话**
- [ ] 插件市场列表、检查更新、安装（本地 file:// 包）、升级、启用/停用
- [ ] 高级权限安装时授权提示；未授权调用报错文案
- [ ] spark-example 插件：主管理员发帖、成员评论回复、260 字约束；发帖 identity:sign 首次使用弹确认
- [ ] 发帖后应用会话收到通知：已装插件渲染帖子卡片（docs 回读 + 验签徽标），未装插件降级 summary + 「安装插件查看完整内容」跳市场
- [ ] 卡片「去评论」回调：主视图定位该帖并展开评论区高亮；卡片高度经 requestCardHeight 申请（封顶 400px）
- [ ] 应用会话列表：应用分组（标题=插件清单名、渐变头像）、未读角标、免打扰/置顶/删除复用人际操作
- [ ] 屏蔽应用会话：未读角标与聚合被抑制，列表仍可见；输入区禁用「应用会话不支持回复」
- [ ] 系统通知样板：插件安装/升级成功写入 system 应用会话（`app:system`）

**数据治理与其他**
- [ ] "我的"页数据管理卡片（分类用量、磁盘信息）
- [ ] 手动导出全库 JSON；清理预览 → 确认已导出 → 执行（副本不足时禁止）
- [ ] P2P 启停、节点状态页（连接列表、同步进度）
- [ ] 未备份助记词警示与"稍后备份"路径

**自动更新（主程序）**
- [ ] 设置→关于：显示当前版本；「检查更新」在已是最新时给出提示文案
- [ ] 有更新时：启动后约 10s 自动下载就绪，弹「重启安装」对话框；确认即安装并重启、版本号更新
- [ ] 对话框「稍后」/关闭后，设置→关于 出现「重启安装 x.y.z」按钮，可手动完成安装
- [ ] 链路验证（无需真实发版）：本地起 http 服务托管伪造 `latest.json`（版本高于当前），临时改 `tauri.conf.json` endpoints 指向本地即可走通 检查→下载→就绪 提示；install 需真实打包产物
- [ ] 发版链路：Actions 运行「Bump Desktop Version」（或手动推 `desktop-v*` tag）触发 `.github/workflows/release-spark-desktop.yml`（需仓库 Secrets `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` 已配置）；构建后 latest.json + 安装包镜像到滚动 release「desktop-latest」（客户端端点固定指向它，即时生效、不受插件发版影响），版本号 release 为 draft 存档可手动公开

## 7. 真实网络验证（试点前一次即可）

以下能力无法在 localhost 验证，试点前用 2~3 台真机 + 手机热点/VPS 做一次：

- UPnP 端口映射（真实家用路由器）；
- DCUtR 打洞（两个 NAT 后节点，手机热点 + 家庭宽带即可）；
- AutoNAT 公网可达性确认（一台 VPS 常驻节点）；
- IPv6 GUA 可达（手机热点通常直接给真前缀）。

## 8. Android 真机调试（Windows 开发机，2026-08 实测）

> 目标：Tauri v2（`code/app`）在 Android 真机上的 dev 模式调试与热重载。
> 移动端布局 = `≤768px` 的 `isMobileLayout` 分支（stores/ui-layout.ts），真机即走这套。
> 实测机型：Redmi（Android 16 / arm64-v8a）。

### 8.1 环境

```powershell
$adb = "D:\Android\sdk\platform-tools\adb.exe"   # adb 不在 PATH，用绝对路径
& $adb devices                                   # 真机串号，如 c92ba1ad
$env:JAVA_HOME = "D:\Android\jdk17"              # JAVA_HOME 默认未设，必须显式指定
# ANDROID_HOME=D:\Android\sdk；NDK_HOME=D:\Android\sdk\ndk\26.1.10909125
```

### 8.2 失败经验（已踩的坑与解法）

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
- 解法：见 8.3 手动 dev 流程（不依赖管理员、完全可控）。

**④ 其它**
- vite 绑定：devUrl 为 `http://localhost:1420`，真机须经 `adb reverse tcp:1420 tcp:1420` 访问，**vite 必须监听 0.0.0.0**（`$env:TAURI_DEV_HOST="0.0.0.0"; npm run dev`）；只绑局域网 IP 时 reverse 到本机 localhost 会被拒绝。
- 全新安装无数据时 App 停在 RootGate 注册/登录页，属正常；注册本地 RootID 后进入主界面。

### 8.3 成功流程（已验证，无需管理员）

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

完整 `tauri android dev`（管理员终端）仍可用于首次全量构建 / 改动 Rust 内核后重编，但注意避开 ③ 号坑（其 gradle 重编会退回生产 URL）；日常改前端走 8.3 即可。

### 8.4 手动 debug 打包（内嵌前端，免 dev server）

> 与 8.3 的 dev 模式相对：这是「**debug 包**」——前端 dist 内嵌进 APK、离线可用，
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
