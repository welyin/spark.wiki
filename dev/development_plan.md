# 开发计划

> 本文档是项目的唯一排期权威，随迭代滚动更新。内容迁移自 monorepo `code/README.md` 的「方案与计划」章节（README 此后回归项目说明职能），并对齐旧 wiki 开发计划中的北极星定义。

## 阶段一北极星

**一个真实的业委会，用星火完成一次真实投票，结果被街道办接受。**

一切排期以此为最高优先级倒推。与此无关的工作（弱组织域、生态开放、多场景复制）在达成前不投入。

北极星的工程含义：

- 投票插件闭环：一户一票、append-only 数据模型、链式存证；
- **存证导出包 + 独立核验工具**：任何人无需安装 Spark、无需联网即可离线验证投票记录完整性与签名有效性——这是"结果被街道办接受"的技术桥梁；
- 单小区试点落地，真实走完「筹建 → 签名征集 → 投票 → 结果提交」全流程。

## 重写背景与终态

旧实现为 Electron + TypeScript 主进程。产品落地要求移动端（业主群体只有 PC 门槛过高），PC 与移动端内核逻辑几乎相同，各写一份将长期维护两套代码。因此决定：

- **终态 = 一个 Rust 内核（spark-core）+ 一套 Vue UI + 两个薄壳（桌面 / 移动）**；
- TS 主进程最终整体删除，不做双内核并行维护；
- 当前无生产用户，硬切换，不做 LevelDB 数据迁移。

## 五阶段计划与验收标准

### 阶段① 协议规格 + golden vectors —— ✅ 已完成

- 逐模块写规格文档：identity / sync-evidence / p2p-messages / org / data-mgmt 五份（现维护于 wiki [协议规格专区](协议规格)，与 code 仓库 spec 保持同步）；
- 从旧 TS 实现反向提取 golden vectors（`code/spec/vectors/`，JSON：输入 → 预期输出/哈希/密文结构），解决 JS `JSON.stringify` 与 serde_json 的 key 序/数字格式差异这一最高优先级风险；
- **验收（已达成）**：每个算法至少 3 组向量，TS 侧提取脚本跑通。

### 阶段② spark-core 逐模块移植 —— ✅ 已完成

- Rust workspace 按 `identity → storage+schema/sync+evidence → org → data-mgmt → p2p` 顺序移植，另有 collection 模块与 kernel 门面层；
- 每模块对 golden vectors 逐字节验收；
- P2P 直接上 yamux（rust-libp2p 已弃 mplex，无互通包袱——TS 版将被替换）；
- 改造 p2p-lab 做 Rust↔TS 双端互通实验（`code/core/examples/lab_node.rs`，stdio JSON 行驱动）；
- **验收（已达成）**：282 个 Rust 测试全绿；双端互通四场景 PASS（A 互连 + gossipsub 互见 + 版本探测双向 / B 双向签名 update / C node-announce 双向验签 / D peer-exchange 双向）——详见 [测试体系](testing)。

### 阶段③ Tauri PC 壳切换 —— ✅ 开发完成（收尾中）

- 新建 Tauri 2.x 工程（`code/app/`），命令层 54 个 `#[tauri::command]` 内嵌 spark-core，每个命令是"锁定内核、调同步 API、错误文案对齐 TS"的薄壳；
- renderer 复用旧 Vue3 + Element Plus UI，`src/api/index.ts` invoke 适配层保持 `window.electronAPI` 签名不变，页面零改动；
- 插件市场 Rust 服务落地，`file://` 安装链路端到端验证通过；`accept_invite` 双 kernel 对跑验证通过；
- **验收（进行中）**：PC 端完整功能可用、新旧实例互连同步正常。剩余：GUI 全量人工验证（清单见 [测试体系](testing)）通过后删除旧 TS 主进程，旧 `desktop/` 仓库退役。

### 阶段④ Tauri 移动壳 —— ⬜ 待启动

- 与 PC 共用同一 Tauri 工程 `code/app/`：在 app 内 `tauri android init` 初始化 Android 目标，不再单设 `mobile/` 目录；
- Android 先行：存储后端（SQLite）、P2P 前台服务、邀请码扫码加入；
- iOS 随后：后台约束适配——iOS 后台会被挂起，**手机不计入 K 副本**，轻客户端定位，在线时同步，家庭台式机承担常驻副本；
- **验收**：手机可注册 / 加入组织 / 查看与提交数据。

### 阶段⑤ 回北极星 —— ⬜ 待启动

- 投票插件 + 存证导出 + 单小区试点（按上文北极星定义验收）。

## 业务插件优先级

底座就绪后开发阶段一要求的三个核心业务插件，优先级：

1. **议事投票**（北极星闭环关键）：一户一票、append-only 数据模型、链式存证、默克尔根校验；
2. **签名征集**：联名签署、进度公示（自动统计户数与面积占比）、导出合规格式；
3. **身份认证**：成员 / 户主核验流程（房产证明哈希核验、老业主引荐）。

插件只专注业务逻辑——SDK、同步策略与存证能力均已就位。

## 遗留决策点清单

| 事项 | 现状 | 决策点 / 触发条件 |
| --- | --- | --- |
| 插件签名密钥对统一 | 市场服务内置公钥与本机 `.secrets` 签名私钥**不对应**；本地验证需经 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 注入 | 正式发布前统一密钥对并更新内置公钥 |
| 插件动态加载 | 未做。现行为 = 编译期视图注册（`import.meta.glob`）+ 市场状态/授权管理；安装远端插件不会带来新视图 | 投票插件开发前评估是否引入运行时视图加载（见 [插件体系](plugin_system)） |
| 权限强制粒度 | tab 模式沿用旧语义：高级权限在安装时授权并落库，运行时按安装状态校验 | 沙箱化（独立 WebView/iframe 隔离）随动态加载一并评估 |
| TS 主进程删除 | `desktop/`（Electron+TS）冻结只读，等 GUI 人工验证通过 | 验证清单全过后删除 TS 主进程、旧仓库退役 |
| 存证导出包 + 独立核验工具 | 未实现，北极星硬性前置 | 阶段⑤交付，随投票插件一并验收 |
| PBFT 共识 | 已决策**不引入**：家用节点在线率无法支撑验证者集合假设 | 以存证链 + 定期默克尔根锚定替代；待试点暴露真实需求再议 |
| 社交恢复（m-of-n） | 已记录，不排期 | 利用业委会天然信任网络做身份恢复；待投票插件上线后评估 |
| 最小公共基础设施供给 | 引导节点 / 中继由谁运行、以何种形式（志愿者、社区共建）未定 | 原则已定：公共组件必须不可信化、可替换；试点前需有 interim 方案 |
| DHT 节点发现 | 已决定引入，定位调整为**组织网络的热备轻量恢复面** | 正常模式只发布自身存在并维持最小连接；组织丢失时切换为主动恢复；连接后必须完成三层身份验证才加入缓存 |

## 本周完成（DHT 三件套 + 节点名片 + 网络状态 UI）

以下五项已实现并验证（core 测试 282 → 346 全绿；app 构建/tsc/vitest 通过），字节级权威见 [协议规格专区](协议规格)（p2p-messages §13–17、org §13–18）与 `code/spec/vectors/org.json` 新增 case 组：

- **公共 DHT（发现任意 Spark 节点）**：Kademlia `/spark/kad/1.0.0`（DhtMode Off/Client/Server，默认 Server）；节点存在记录复用 node-announce 签名报文，TTL 8h、4h 周期重发；三层身份确认（记录验签 → identify `/spark/` 前缀 → `/spark/node-challenge/1.0.0` challenge-response）全过才按未验证口径入邻居池；MinePage 新增 DHT 隐私两档开关（`p2p_set_dht_mode`/`p2p_get_dht_mode`）。
- **组织级私有 DHT（网关代理）**：orgSecret 创建时生成（extra 存放、不展示、随快照同步）；`OrganizationRecord.gateways`（管理员指定 2–3 个，`org_set_gateways`）；key = `sha256hex(orgSecret + ":members")`，网关 `dht_provide_record` + 周期重发；成员经 RecoveryTrigger 触发后查 providers，结果未验证入池，组织校验仍走 pull/claim；OrgPage 加网关管理 UI。
- **自认证组织寻址（第一步）**：组织根密钥对 + orgAddress（base32(sha256(pubkey)‖checksum2)，55 字符）；组织地址记录自签名五步校验链；公开组织（`org_set_public`）网关在 `H(orgPublicKey)` 发布 + gossip `org-address` 扩散 + sled 缓存；`org_resolve_address` / `org_search_known`（本地子串搜索已知组织）；OrgPage 加「公开组织」开关与「发现公开组织」搜索。网关邮箱/跨组织信封/根密钥轮换未做，见 [self-certifying-addressing](self-certifying-addressing) 落地路径第二、三步。
- **节点名片（手动恢复连接）**：`spark-node-card` 线形（签名 + base64url，可选恢复 token）；`p2p_make_node_card`/`p2p_import_node_card`；OrgPage「恢复连接」面板（二维码分享 + 粘贴/图片扫码导入）；导入一律未验证入池，组织校验照旧。
- **组织网络状态 UI**：`OrgSyncOverview` 扩展（connectedPeers/recoveryState/lastConnectedAt/dhtMode/status）；五态判定纯函数（良好/不稳定/丢失/恢复中/仅本地，15s 防抖）；App.vue 新增顶栏 NetworkStatusBar（状态圆点 + 详情面板，p2p-event 订阅 + 30s 轮询）；OrgPage 三处写操作（邀请/移除成员/保存网关）在丢失/仅本地时提示。

## 下周计划

- **阶段③ 验收推进（最高优先级）**：完成 GUI 人工验证清单（清单见 [测试体系](testing)），重点走查本周新增界面——MinePage DHT 开关、OrgPage 网关管理/公开组织/恢复连接/发现公开组织、顶栏网络状态；通过后删除旧 TS 主进程，旧 `desktop/` 仓库退役。
- **双端 DHT 冒烟**：lab_node 双节点手动实验（dht-put/dht-get、名片导入、org-address 解析），补 TS↔Rust 互通实验的 DHT 场景（如 TS 端已删则仅 Rust 双端）。
- **移动端 DHT 适配预备**：`DhtMode::Client` 接线到移动壳（阶段④启动时）；移动端名片仅扫码（OrgPage TODO 注释处）。
- **修复 vue-tsc 环境问题**：`npm run typecheck` 首选分支因 vue-tsc 与 TS 版本不兼容崩溃（既有问题，现靠 `tsc --noEmit` 兜底），升级对齐版本。
- **自认证寻址第二步评估**：网关邮箱（跨组织异步投递）是否排期，视阶段③/北极星进度决策，设计见 [self-certifying-addressing](self-certifying-addressing) §7。

## 中期方向（北极星达成后启动）

- 通用插件：账目公示、通知公告、问题反馈；
- 数据迁移能力（跨设备搬家）；
- 插件 SDK 标准化：开发文档、脚手架与调试工具链；
- 单小区试点复制，达成北极星。

## 远期储备（北极星达成前不排期、不预研、不投入）

- 弱组织动态域：地理自动生成、自动准入退出、规则引擎；
- 信用分体系、随机陪审团仲裁机制；
- 本地生活服务类插件试点；
- 完全开放插件开发规范，建立社区开源生态；
- 跨域身份验证与数据互通能力。

## 纪律

- 旧 TS 侧冻结：只修 bug，不加新功能；
- 每个阶段完成验收后再进下一阶段；
- 内核 crate 不依赖 Tauri/Electron 任何 API，保证可独立测试；
- 协议行为变更必须先改[协议规格](协议规格)与 golden vectors，再改实现。
