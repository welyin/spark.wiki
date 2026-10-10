# 开发计划

> 本文档是项目的唯一排期权威，随迭代滚动更新。内容迁移自 monorepo `code/README.md` 的「方案与计划」章节（README 此后回归项目说明职能）。

## 产品定位与北极星

**Spark 是一个去中心化的协作平台——对标飞书 / 钉钉 / 企业微信的 IM 消息 + 通讯录 + 组织协作 + 插件应用市场，但自托管、无中心服务器。**

一切排期以此为最高优先级倒推。消息与通讯录的数据面在内核（sled 唯一真源），默认 UI 已随 A19 插件化为内置插件（spark-chat / spark-contacts，数据经 SDK 访问、可整体替换）；组织协作与应用市场是平台之上的第一层生态。

北极星的工程含义：

- **1:1 消息闭环**：直连协议可达、状态真实（sending→delivered→read，不可达→failed）、本地持久化；离线投递与端到端加密逐步补齐；
- **通讯录闭环**：好友申请双向确认、拉黑、自设备配对；身份即 RootID，无需中心账号体系；
- **组织协作 + 应用市场**：个人空间 / 组织空间双轨容器，应用按空间安装与启用，市场数据本地验签、不盲信单一市场源；
- **验证里程碑（平台就绪后的检验，非排期锚点）**：分两棒——**第一棒 Spark 自举**（阶段⑥）：Spark 自身的开发、发布、分发、反馈闭环全部在 Spark 上完成，验证新架构的机器正确性；**第二棒 业委会投票 + 街道办存证**（阶段⑦）：一个真实业委会用投票插件完成一次真实投票，存证导出包 + 独立核验工具使结果被街道办接受——验证组织协作与插件能力的社会接受度。

## 重写背景与终态

旧实现为 Electron + TypeScript 主进程。产品落地要求移动端（业主群体只有 PC 门槛过高），PC 与移动端内核逻辑几乎相同，各写一份将长期维护两套代码。因此决定：

- **终态 = 一个 Rust 内核（spark-core）+ 一套 Vue UI + 两个薄壳（桌面 / 移动）**；
- TS 主进程最终整体删除，不做双内核并行维护；
- 当前无生产用户，硬切换，不做 LevelDB 数据迁移。

## 阶段计划与验收标准

### 阶段① 协议规格 + golden vectors —— ✅ 已完成

- 逐模块写规格文档：identity / sync-evidence / p2p-messages / org / data-mgmt 五份（现维护于 wiki [协议规格专区](../protocol/overview)，与 code 仓库 spec 保持同步）；
- 从旧 TS 实现反向提取 golden vectors（`code/spec/vectors/`，JSON：输入 → 预期输出/哈希/密文结构），解决 JS `JSON.stringify` 与 serde_json 的 key 序/数字格式差异这一最高优先级风险；
- **验收（已达成）**：每个算法至少 3 组向量，TS 侧提取脚本跑通。

### 阶段② spark-core 逐模块移植 —— ✅ 已完成

- Rust workspace 按 `identity → storage+schema/sync+evidence → org → data-mgmt → p2p` 顺序移植，另有 collection 模块与 kernel 门面层；
- 每模块对 golden vectors 逐字节验收；
- P2P 直接上 yamux（rust-libp2p 已弃 mplex，无互通包袱——TS 版将被替换）；
- 改造 p2p-lab 做 Rust↔TS 双端互通实验（`code/core/examples/lab_node.rs`，stdio JSON 行驱动）；
- **验收（已达成）**：Rust 测试全绿（截至 2026-09 约 1150 个，随迭代增长，以仓库实测为准）；双端互通四场景 PASS（A 互连 + gossipsub 互见 + 版本探测双向 / B 双向签名 update / C node-announce 双向验签 / D peer-exchange 双向）——详见 [测试体系](testing)。

### 阶段③ Tauri PC 壳切换 —— ✅ 已完成

- 新建 Tauri 2.x 工程（`code/app/`），命令层 171 个 `#[tauri::command]` 内嵌 spark-core（数量以仓库实测为准），每个命令是"锁定内核、调同步 API、错误文案对齐 TS"的薄壳；
- renderer 复用旧 Vue3 + Element Plus UI，`src/api/index.ts` invoke 适配层保持 `window.electronAPI` 签名不变，页面零改动；
- 插件市场 Rust 服务落地，`file://` 安装链路端到端验证通过；`accept_invite` 双 kernel 对跑验证通过；
- **验收（已达成）**：PC 端完整功能可用、新旧实例互连同步正常，产品制作人确认阶段③完成（2026）。GUI 走查清单（见 [测试体系](testing)）转为回归测试参考；旧 TS 主进程删除与 `desktop/` 退役转入遗留决策点执行。

### 阶段④ 协作功能内置：消息 + 通讯录 + 新 UI —— ✅ 已完成

消息与通讯录数据面作为内核系统功能落地（sled 唯一真源；默认 UI 后随 A19 插件化为内置插件，见阶段④末「插件体系终局形态」与 communication §4.2），同步完成新 UI 重构（设计见 [UI 设计](ui-Home)）：

- **消息**：内核 `message` 模块（sled 持久化）+ `/spark/dm/1.0.0` 直连协议（Ed25519 根身份签名信封，协议规格 p2p-messages §19）+ `messages.*` 命令域；会话/消息水合、发送/重发/撤回/置顶/免打扰/草稿/清空/删除全部落库；状态流转真实（sending→delivered→read，不可达→failed）；对方消息经 `ChatReceived`/`ChatStatus` 事件推送；会话 id 约定 `dm:{peerRootId}`；
- **通讯录**：内核 `contact` 模块（朋友/申请/标签/分组树/成员附加资料 sled 持久化）+ `contacts.*` 命令域；好友申请双向确认走 `/spark/dm/1.0.0` 直连（扫码名片解析节点地址，申请/接受互推，`FriendRequestReceived`/`FriendRequestAccepted` 事件实时入账）；拉黑真实落库并过滤入站消息；自设备配对（扫自己另一台设备名片，对端自动接受；个人空间联系人默认包含自己，给自己发消息 = 向所有已配对个人设备直发同步）；
- **新 UI**：顶部空间导航 + 左侧 rail 重构，消息 / 通讯录 / 应用市场 / 设置四大页面落地；前端 mock 层改为「内核真实数据 + 内存响应式缓存」接入层（导出签名不变，组件零改动）；应用市场页真实市场数据（spark-example）与 mock 条目合并展示，安装/启用状态管理就位；
- **验收**：内核与命令域测试全绿；GUI 全量人工验收随阶段③收尾一并走查。遗留 mock/占位细项统一记录在 `code/app/TODO.md`。
- **插件体系终局形态已落地**（阶段④后插件专项 A–E）：iframe 沙箱运行时（plugin:// 源服务 + 桥握手 + 熔断 + 权限三重过滤）、内核级 QuickJS 后台运行时沙箱（一插件一线程一实例，ai-chat bot 已迁移，旧 PluginBackgroundHost/bot-presence/长轮询 relay 已清理）、应用会话与消息卡片（p2p-messages §20）、分发市场（仓库锚定 + 广播索引 + 侧载，plugin-dist）、插件分类体系（category+requires 声明）、示例插件 spark-example（原微博插件更名改造；集合名 weibo_* 沿用，但存储键含插件域段，更名为不兼容升级、旧域数据不迁移，0.1.0 预发布接受）+ ai-chat（AI 助手类，personal 空间，desktop 限定）；差距表见 [插件体系](plugin_system)，剩余遗留见「当前待办」。

### 阶段⑤ Tauri 移动壳 —— 🔶 进行中（Android 已落地，iOS 挂起）

- 与 PC 共用同一 Tauri 工程 `code/app/`：Android 工程初始化已完成（`src-tauri/gen/android/`），不单设 `mobile/` 目录；
- Android 先行（已落地）：SQLite 存储后端（4B）、P2P 前台服务保活链（4C）、移动端生物识别解锁（M4）、移动端 UI 组件（mobile-tab-bar / mobile-space-drawer / mobile-stack 等）；
- **iOS 适配正式挂起**（2026-10-07 决策）：iOS 上架——App Store 审核/分发——存在很大障碍，移动端先只做 Android。原 iOS 定位设计留档备查：iOS 后台会被挂起，**手机不计入 K 副本**，轻客户端定位，在线时同步，家庭台式机承担常驻副本；
- 剩余：邀请码扫码加入等；
- **验收**：手机可注册 / 加入组织 / 收发消息 / 查看与提交数据。

### 阶段⑥ 验证里程碑一：Spark 自举 —— ⬜ 待启动（下一步工作重心）

> 2026-10-07 决策：本阶段为下一步工作重心，自举业务插件**从产品设计入手**；经济内核（积分发行/兑付/恒等式）暂缓实现，不再作为本阶段前置。

**从指定版本起，Spark 自身的开发、打包、发布、分发、反馈闭环全部在 Spark 上完成**（过渡期内继续使用 GitHub，不假装）。这是新架构（[共同体与公共事务总体方案](community-affairs)，实施拆分 C0–C11）的第一个完整用例，也是对它最狠的检验——团队每天用自家的事务、搜索与分发，设计缺陷按天暴露。

验收标准（全部满足才算达成）：

- **源码托管**：Spark 源码仓库在 Spark 上可获取与回流（只读镜像经文件同步分发 + PR 子事务/bundle，无独立 Git 协议层——2026-09-07 #24 拍板，见 docs/product/affairs/public-topics.md）；
- **议题驱动开发**：bug 与建议以事务形式提交、讨论、形成决议（事务容器 + 议题客户端参考插件）；
- **签名发布**：发布包经签名发布，包哈希进存证链；
- **P2P 分发**：用户通过 Spark 网络（而非 GitHub Releases）收到该版本更新；
- **反馈闭环**：用户对运行版本的反馈在 Spark 上提交，回流为开发事务。

附带收益：Spark 自身的开发事务成为公共议题平台上第一个活的公共社区，平台上线即有真实内容。

### 阶段⑦ 验证里程碑二：业委会投票 + 街道办存证 —— ⬜ 待启动

平台能力就绪后的社会场景检验（原「阶段一北极星」降级而来）：

- 投票插件闭环：一户一票、append-only 数据模型、链式存证；
- **存证导出包 + 独立核验工具**：任何人无需安装 Spark、无需联网即可离线验证投票记录完整性与签名有效性——这是"结果被街道办接受"的技术桥梁；
- 单小区试点落地，真实走完「筹建 → 签名征集 → 投票 → 结果提交」全流程。

## 业务插件优先级

底座与应用市场链路就绪后，按通用工作台方向排布插件（分类口径见 [应用与市场](apps-market) §3.3）：

1. **基础协作类**：论坛、公告、组织微博（spark-example 已上市场）——组织日常沟通的最小闭环；
2. **个人社交类**：[朋友圈](moments)——已落地 0.1.0（`code/plugins/spark-moments/`，个人空间动态 + 点赞 + 评论 + 消息卡片视图）；
3. **办公协作类**：日历、任务看板、文件——通用工作台骨架；
4. **验证里程碑插件**（业委会场景，随阶段⑦验收）：议事投票（一户一票、append-only、链式存证、默克尔根校验）、签名征集（联名签署、进度公示、导出合规格式）、身份认证（成员 / 户主核验）；
5. **工具类**：数据导出、网络诊断等系统辅助。

插件只专注业务逻辑——SDK、同步策略与存证能力均已就位。

## 遗留决策点清单

| 事项 | 现状 | 决策点 / 触发条件 |
| --- | --- | --- |
| 插件签名密钥对统一 | 市场服务内置公钥与本机 `.secrets` 签名私钥**不对应**；本地验证需经 `SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 注入 | 正式发布前统一密钥对并更新内置公钥 |
| 插件动态加载 | ✅ 已落地：iframe 沙箱运行时（plugin:// 源服务 + srcdoc 宿主 + 桥握手）为唯一加载路径，市场安装 .spkg 动态加载 | 大规模第三方插件放开随信任模型（仓库锚定已落地）逐步推进 |
| 权限强制粒度 | ✅ 已落地：桥分发器三重过滤（grantedPermissions ∩ view 裁剪 ∩ 当前 space），identity:sign 使用时询问 | 权限变更事件（运行中回收对已开 tab 即时生效）待做，见「当前待办」 |
| TS 主进程删除 | ✅ 已完成：`desktop/` 旧仓库已不存在，全仓库无 Electron 残留引用 | — |
| 存证导出包 + 独立核验工具 | ✅ 已落地（4F）：`core/src/evidence/export.rs` + 独立核验 CLI（`core/src/bin/evidence-verify.rs`）+ 默克尔锚定与 vectors | 阶段⑦随投票插件一并验收；导出包格式的独立参考核验实现（极简网页/CLI）按 community-affairs §10 决策 6 另行安排 |
| PBFT 共识 | 已决策**不引入**：家用节点在线率无法支撑验证者集合假设 | 以存证链 + 定期默克尔根锚定替代；待试点暴露真实需求再议 |
| 社交恢复（m-of-n） | 已记录，不排期 | 利用组织内天然信任网络做身份恢复；待验证里程碑场景上线后评估 |
| 最小公共基础设施供给 | 引导节点 / 中继由谁运行、以何种形式（志愿者、社区共建）未定 | 原则已定：公共组件必须不可信化、可替换；试点前需有 interim 方案 |
| DHT 节点发现 | 已决定引入，定位调整为**组织网络的热备轻量恢复面** | 正常模式只发布自身存在并维持最小连接；组织丢失时切换为主动恢复；连接后必须完成三层身份验证才加入缓存 |
| 主程序更新签名私钥 | minisign 密钥对在 `code/.secrets/spark-update-signing-private-key.pem` / `spark-update-signing-public-key.pem`（gitignored），公钥已入 `tauri.conf.json`；CI 签名需仓库 Secrets `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 私钥泄露=可推送任意"更新"包，正式发布前需妥善备份并限权保管；泄露即换密钥对并发强制更新 |

## 已完成批次快照（截至 2026-09-04：DHT 三件套 + 节点名片 + 网络状态 UI + 非应用页功能内核化 F0–F5；其后 4A–4F、M3–M5、spark-moments 等批次见 git 历史与各协议文档）

以下各项已实现并验证（截至 2026-09-04 实测：core `#[test]` 约 1150 个、tests/ 顶层约 45 个 target；src-tauri 约 190；renderer 62 个测试文件约 342 用例），字节级权威见 [协议规格专区](../protocol/overview)（`protocol/p2p/`、`protocol/org/` 多文件结构）与 `code/spec/vectors/org.json` 新增 case 组：

- **公共 DHT（发现任意 Spark 节点）**：Kademlia `/spark/kad/1.0.0`（DhtMode Off/Client/Server，默认 Server）；节点存在记录复用 node-announce 签名报文，TTL 8h、4h 周期重发；三层身份确认（记录验签 → identify `/spark/` 前缀 → `/spark/node-challenge/1.0.0` challenge-response）全过才按未验证口径入邻居池；MinePage 新增 DHT 隐私两档开关（`p2p_set_dht_mode`/`p2p_get_dht_mode`）。
- **组织级私有 DHT（网关代理）**：orgSecret 创建时生成（extra 存放、不展示、随快照同步）；`OrganizationRecord.gateways`（管理员指定 2–3 个，`org_set_gateways`）；key = `sha256hex(orgSecret + ":members")`，网关 `dht_provide_record` + 周期重发；成员经 RecoveryTrigger 触发后查 providers，结果未验证入池，组织校验仍走 pull/claim；OrgPage 加网关管理 UI。
- **自认证组织寻址（第一步）**：组织根密钥对 + orgAddress（base32(sha256(pubkey)‖checksum2)，55 字符）；组织地址记录自签名五步校验链；公开组织（`org_set_public`）网关在 `H(orgPublicKey)` 发布 + gossip `org-address` 扩散 + sled 缓存；`org_resolve_address` / `org_search_known`（本地子串搜索已知组织）；OrgPage 加「公开组织」开关与「发现公开组织」搜索。网关邮箱/跨组织信封/根密钥轮换未做，见 [self-certifying-addressing](self-certifying-addressing) 落地路径第二、三步。
- **节点名片（手动恢复连接）**：`spark-node-card` 线形（签名 + base64url，可选恢复 token）；`p2p_make_node_card`/`p2p_import_node_card`；OrgPage「恢复连接」面板（二维码分享 + 粘贴/图片扫码导入）；导入一律未验证入池，组织校验照旧。
- **组织网络状态 UI**：`OrgSyncOverview` 扩展（connectedPeers/recoveryState/lastConnectedAt/dhtMode/status）；五态判定纯函数（良好/不稳定/丢失/恢复中/仅本地，15s 防抖）；App.vue 新增顶栏 NetworkStatusBar（状态圆点 + 详情面板，p2p-event 订阅 + 30s 轮询）；OrgPage 三处写操作（邀请/移除成员/保存网关）在丢失/仅本地时提示。
- **个人资料扩展字段（F1）**：身份文件 payload 与存储字段新增 `gender/region/signature`（≤16/64/128 字符，trim 落库，Option 缺省不序列化、旧文件兼容）；`root_update_profile` 三态补丁（缺省=不变、空串=清除）；profile-extra store 个人键走内核水合/写回。
- **组织身份 + 组织 logo（F2）**：`OrganizationMember` 新增 nickname/avatar/signature/gender/region/usePersonalIdentity；`org_update_my_identity`（仅本人可改，校验复用个人资料口径，幂等不 bump 版本）——内核能力已落地并测试，前端 org-identity 维持 localStorage 方案暂未接线。组织 logo：`OrganizationRecord.avatar: String`（空串=无，serde 空串丢键），create/`org_update_info` 写入侧过 `validate_avatar`（data-URL ≤200KB），快照推送恒 Some、合并缺省保留 existing；前端 org-avatars store 以 `OrgView.avatar` 为权威、localStorage 仅缓存。
- **通讯录增强（F3）**：组织分组跨级移动（`contact-org-group-move` 增 `newParentId` 三态，成环/越界防护，mock 与内核逐行等价）；删除好友可同时拉黑（`contact_remove_friend` 增 `block`，拉黑集合独立存储、删友不清拉黑、陌生人可拉黑）；好友申请回复（friend-reply 信封，接收方询问/申请方回答同 kind 双向匹配，thread 上限 100 条截最旧，`contact-reply-request` 命令）；**组织邀请走 DM 系统消息确认流程**（`org-invite`/`org-invite-reply` 信封 + `OrgInviteRecord` 双端持久化状态机 pending→accepted|declined 终态不可逆 + personal 空间系统会话 `sys:notice` 链接卡片 + `OrgInviteReceived`/`OrgInviteUpdated` 事件 + `org_send_invite`/`org_respond_invite`/`org_invite_records` 命令）。
- **好友链路健壮性（继承远端修复）**：复合 requestId `{from}:{id}` 归一化；已是朋友收到重复申请直接回发 friend-accept 重确认；个人空间收到非朋友消息且有其 pending 出站申请时隐含确认；`merge_friend_record` 建朋友保留本地备注/标签/分组/照片；`profile-sync` dm kind 资料变更广播 + `FriendProfileUpdated` 事件，朋友在线状态以 conversation peer 回退朋友记录 peerId 判定。
- **托盘未读角标（F4）**：`system-set-badge` 命令（macOS dock label / 其余平台 badge_count，count ≤0 清除、>999 收敛，不支持平台静默降级）；前端按未读总数（排除免打扰）fire-and-forget 同步；另有空间级未读提醒（rail 通讯录角标 + 空间切换器红点，纯前端 `space-notifications` store）。
- **链接预览真实抓取（F5，[消息设计](messages) §6）**：发送方本地抓取随消息携带、接收方只展示不访问。抓取在 src-tauri 壳层（`commands/link_preview.rs`，reqwest blocking + `spawn_blocking`，不进 core）：OG/Twitter Card 优先、回退 `<title>`/`<meta name="description">`；connect 3s/每跳请求 5s（最多 4 个请求串行，最坏约 20s）/重定向 ≤3 跳/响应 ≤512 KiB/只扫 `<head>`。SSRF 边界：仅字面量防护（http/https scheme；IP 字面量私有/回环/链路本地/未指定段 + 100.64/10 CGNAT；localhost 含尾点与 *.localhost、.local、.internal），**重定向逐跳手工跟随、每跳重新过守卫**，不做 DNS 解析后 IP 检查、不防 DNS rebinding。内核入库前 `sanitize_link_preview` 收敛（trim + 五字段限长截断，url 空或非 http(s) 整条不落，入站对端自报 link 同口径）；前端发送时先上诚实占位（域名白名单站点名 + 空描述），dto.link 回来后替换。隐私设置「关闭链接预览」开关组件本期未做。
- **应用页卡死修复**：市场 reqwest blocking client 加 connect 5s/整体 30s 超时，五个市场命令改 `async` + `spawn_blocking`。
- **主程序自动更新**：tauri-plugin-updater（GitHub Releases `latest.json` 清单 + minisign 验签，端点/公钥在 `tauri.conf.json`）；壳侧 `commands/updater.rs` 四命令（status/check/stage/apply-restart，busy 互斥防重入）+ 启动 10s 后自动检查并下载，就绪发 `updater://ready` 事件；前端弹「重启安装」对话框（取消后可去 设置→关于 手动安装），关于页加版本展示与手动检查入口；发版走 `.github/workflows/release-spark-desktop.yml`（`desktop-v*` tag 触发——避开插件流水线的 `v*`，tag 与 tauri.conf.json 版本一致性防呆，tauri-action 签名出 draft release，私钥/密码读仓库 Secrets），日常发版用「Bump Desktop Version」workflow 一键 bump+tag+触发。

## 当前待办

- **插件体系剩余遗留**（终局形态已落地，以下为裁剪项与增强，详见 [插件体系](plugin_system)「现行为 vs 设计目标」）：
  - 用户→应用文本指令（应用会话双向的上行半侧；当前输入区禁用）；
  - repo 插件更新通路（checkForUpdates/upgrade 只认内置目录，仓库锚定/侧载安装需重跑安装升级；含声明缓存刷新策略、jsDelivr 源消费、声明续期提醒）；
  - 权限变更事件（运行中权限回收对已开 tab 即时生效，grantedPermissions 目前为桥建立时快照；内核 QuickJS 后台运行时的授权清单同为启动时快照——sync 跳过运行中插件，授权变更需重启插件生效，可在 sync 时比对快照差异并重启）；
  - theme-changed 事件推送（`ctx.theme` 目前为握手时快照，壳层主题切换不实时同步已开插件）；
  - 聚合器 pull 模型演进（plugin-dist §8 演进方向，广播通道退役为远期）；
- **统一 DM 基础设施（E2E + 离线投递 + 多设备寻址 + 出站过滤）**：**已基本落地**——DM 全 kind E2E（X25519 DH + AES-256-GCM，`core/src/dm_e2e/`，vectors 在 `spec/vectors/dm_e2e.json`/`dm_envelope.json`）、统一密文暂存补投层（`core/src/dm_offline/`）、`FriendRecord.peers` 多设备升级、chat+feed 出站过滤均已完成（双端种子集成测试全绿）。剩余尾项：feed-blob 明文与同步类明文是否收口等，以 `code/app/TODO.md` 为准；
- **系统通知 / 管理员公告**：系统会话样板已落地（内置 `app:system` 应用会话，已接「插件安装/升级成功」通知源）；其余通知源（安全告警、更新提示等）与组织公告（messages §8.3）、托盘角标 / 任务栏徽标 / 桌面通知气泡待接；
- **音视频通话**：聊天顶栏电话 / 视频按钮 UI 已占位，待真实能力；
- 其余细项（照片真实存储、RootID→节点地址发现、摄像头扫码、应用卸载接口、应用分组内核模型、设置页各开关组落地等）以 `code/app/TODO.md` 为准。

## 中期方向

- 插件 SDK 标准化：开发文档、脚手架与调试工具链；
- 应用市场生态：多市场源与自定义源、恶意应用举报降权（ui-apps-market §3.5）、开发者提交流程打通（ui-apps-market §3.6）；
- 通用插件扩充：账目公示、通知公告、问题反馈；
- 跨组织通讯：网关邮箱（异步投递）、跨组织信封——自认证寻址第二、三步（见 [self-certifying-addressing](self-certifying-addressing) §7）；
- 数据迁移能力（跨设备搬家）；
- 移动壳落地后补齐移动端体验（扫码链路、可达性与省电策略）。

## 远期储备（不排期、不预研、不投入）

- 弱组织动态域：地理自动生成、自动准入退出、规则引擎；
- 本地生活服务类插件试点；
- 完全开放插件开发规范，建立社区开源生态；
- 跨域身份验证与数据互通能力。

> **明确不做**（Q19 已决 2026-09-06，对齐 code 仓库 `docs/product/roadmap.md` §六）：信用分体系、随机陪审团式自动仲裁机制——非"远期再做"，是不做。

## 纪律

- 每个阶段完成验收后再进下一阶段；
- 内核 crate 不依赖 Tauri/Electron 任何 API，保证可独立测试；
- 协议行为变更必须先改[协议规格](../protocol/overview)与 golden vectors，再改实现。
