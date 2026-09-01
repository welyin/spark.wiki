# 整体架构

> 本文档描述 Rust 重写后的新架构。旧 Electron 五层架构（见 desktop-wiki）已被「单一内核 + 薄壳」取代；设计思想（内核与业务分离、实用主义去中心化等）不变。

## 设计铁则

产品不可突破的底层原则，所有架构决策服从于它们：

1. **无币非盈利**：永不发行代币，不引入金融激励，不做交易抽成；
2. **实用主义去中心化**：去中心化是手段而非目的，目的是数据主权与服务可持续性（不依赖单一服务商）。系统定义为"无可信中心"——允许少量公共组件（引导节点、中继），但必须不接触明文、可替换、非单点；
3. **默认隐私隔离**：多域身份默认完全隔离不可关联，数据默认仅在本组织域内同步，插件默认无法访问域外数据；
4. **系统功能极简**：内核与壳层只内置消息（1:1 单聊）、通讯录等基础协作能力；其余业务（投票、论坛、朋友圈等）全部插件化；
5. **内核与业务分离**：内核只做通用、无业务属性的基础能力；消息、通讯录、设置等基础协作功能以内核模块 + 壳层内置页面的系统功能形态存在，其余业务逻辑全部下沉到插件层。

## monorepo 布局

所有新代码统一在 [welyin/spark](https://github.com/welyin/spark)（本地 `code/`）单一 git 仓库管理：

```
code/
  spec/vectors/      ← golden vectors（identity/org/sync-evidence.json，cargo 测试消费）
                       ※ 五份协议规格文档已迁至 wiki protocol/（字节级权威地位不变）
  core/              ← spark-core：纯 Rust 内核 crate（lib，不依赖任何壳层框架）
    src/identity/ storage/ schema/ sync/ evidence/ collection/
        org/ data-mgmt/ p2p/ kernel/
    examples/lab_node.rs  ← p2p-lab interop 场景驱动例程
  app/               ← Tauri 2.x 壳：PC（阶段③）与移动（阶段④）共用同一工程，
                       阶段④在 app 内 tauri android init（不单设 mobile/）
    src-tauri/       ← 命令层 commands/ + 插件市场 market/
    src/             ← renderer：Vue3 + Element Plus + invoke 适配层
  plugins/           ← 插件源码 + 打包签名脚本 + 发布 workflow
    spark-example/   ← 示例插件（plugin:spark-example，组织微博参考实现）
```

旧世界（只读参考，冻结将退役）：`desktop/`（Electron+TS 独立仓库，阶段③收尾验证通过后删除）、`desktop-wiki/`（旧 wiki）。

## 分层结构

```
┌─────────────────────────────────────────────┐
│ Vue UI（新 UI 已定稿：顶部空间导航栏 + 左侧 │
│ rail + 消息 / 通讯录 / 应用 / 设置页面；     │
│ 消息、通讯录为内置系统功能，非插件）          │
│ window.electronAPI → invoke 适配层           │
├─────────────────────────────────────────────┤
│ Tauri 2.x 壳（桌面 / 移动）                   │
│ 薄命令层：参数校验、错误文案对齐、事件转发      │
├─────────────────────────────────────────────┤
│ spark-core（纯 Rust crate）                  │
│ 身份 / 存储抽象 / 集合与同步策略 / 存证链      │
│ 组织与 K 副本 / 数据治理 / P2P（rust-libp2p）│
│ kernel 门面层：组装为壳层可调用的单一对象      │
└─────────────────────────────────────────────┘
```

### 内核边界

**内核包含**：

- 身份：BIP39 中文简体词表 24 词助记词（256 位熵）、SLIP-0010 派生 Ed25519、域身份派生、scrypt + AES-256-GCM 备份加密（兼容 v1 PBKDF2/CBC 只读）；
- 存储抽象：`StorageBackend` trait（get/put/delete/prefix scan/batch），sled 与 Memory 两个后端；
- 集合与同步策略：schema 注册（`syncStrategy` 显式声明）、LWW / append-only 裁决、版本向量；
- 存证链：SHA-256 单向哈希链、签名、默克尔根；
- 组织：邀请码、nodeInfoClaim、org-share / org-pull、K 副本记账；
- 数据治理：用量统计、过期清理、域名 purge、水位线、导出；
- 全套 P2P 协议（rust-libp2p + yamux）：pubsub 消息、直连协议、peer exchange、node announce、org recovery、NAT 穿透；
- kernel 门面层：把上述模块组装为壳层可调用的单一 `Kernel` 对象（生命周期、身份会话、P2P 事件 broadcast 外发）。

**内核不包含**：

- UI、插件视图与插件 JS 逻辑（留在 WebView；SDK 的数据/签名调用桥到内核，权限校验在内核侧）；
- 自动更新、托盘、对话框等壳层能力；
- 除消息、通讯录、设置等内核 + 壳层内置的系统功能外，任何业务规则（投票、论坛、朋友圈等业务语义全部在插件层）。

**纪律**：内核 crate 不依赖 Tauri/Electron 任何 API，保证可独立测试；协议行为一律以 wiki [协议规格专区](../protocol/overview) 为字节级权威。

### 壳层职责（app）

- **命令层**（`src-tauri/src/commands/`，97 个 `#[tauri::command]`，随迭代增长）：每个命令是极薄的壳——锁定内核、调用同步 API、把 `KernelError` 映射为与 TS 主进程一致的错误文案。核心函数不依赖 Tauri State，单测直调；
- **插件市场服务**（`src-tauri/src/market/`）：插件清单拉取、Ed25519 验签、安装/升级/启停状态管理（见 [插件体系](plugins/plugin_system)）；
- **invoke 适配层**（`src/api/index.ts`）：用 `@tauri-apps/api` 的 invoke 实现与旧 Electron preload **完全相同**的 `window.electronAPI` 形状——kebab-case 通道映射 snake_case 命令、位置参数映射命名参数对象，页面零改动；未实现通道生成明确报错的桩；
- **P2P 事件转发**：内核 `P2pEvent` 经 `p2p-event` 全局事件结构化推送 renderer。
- **主程序自动更新**（`src-tauri/src/commands/updater.rs`，tauri-plugin-updater）：更新源为 GitHub Releases 的 `latest.json` 清单（端点与 minisign 公钥在 `tauri.conf.json`），启动后自动 检查+下载验签，就绪发 `updater://ready` 事件由前端弹窗引导重启安装；设置→关于 提供手动检查/安装入口；发版由 `.github/workflows/release-spark-desktop.yml` 签名出包。

### 插件边界

- 插件源码独立于 app（`code/plugins/<id>/`，与 `code/app/` 平级），经 Vite `import.meta.glob` 在**编译期**注册视图，内核代码不 import 任何具体插件；
- 插件仅通过统一 SDK（`src/plugin-sdk-browser.ts`）调用内核能力，按 `plugin:<id>` 域隔离，无法跨域访问数据；
- 插件的打包、签名、分发、安装、授权由市场链路负责，与主程序更新链路解耦；
- 详见 [插件体系](plugins/plugin_system) 与 [插件开发指南](plugins/plugin_development)。

## 平台差异

| | 桌面端 | 移动端（阶段④） |
| --- | --- | --- |
| 存储后端 | sled | SQLite |
| P2P | 常驻节点，全协议栈 | 前台服务；iOS 后台会被挂起 |
| K 副本 | **承担 K 副本**（家庭台式机 = 火种节点） | **不计入 K 副本**，轻客户端定位，在线时同步 |
| 顺序 | 已交付 | Android 先行，iOS 随后 |

## 信任根声明

系统内仅存的中心化组件是项目方持有的签名密钥（主程序更新密钥、插件签名密钥），用于保障分发链路完整性。密钥的保管、轮换与使用记录须公开透明。除此之外，系统不存在任何数据面、治理面的中心组件。
