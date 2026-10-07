# spark-contacts 评审报告

> 2026-10-07 ｜ 插件设计 review（设计文档级，不改代码）
> 被评对象：`code/plugins/spark-contacts/`（内置通讯录应用插件版，A19 功能对等迁移自壳层）
> 对照权威：`code/docs/product/plugins/catalog.md`、`code/docs/architecture/community/communication.md`（§4.1/§4.2/§六）、`code/docs/protocol/foundation/p2p/p2p-dm.md`（§19）、`wiki/product/development_plan.md` 阶段④、`code/app/TODO.md`「默认内置插件」节

## 1. 插件概况

- 定位：Spark 默认内置通讯录应用（朋友/分组/标签/申请管理），catalog.md:64 登记状态「内置（插件化重构中）」，与现状一致。壳层预装为 builtin 信任级（`code/app/src-tauri/src/market/builtin.rs:1-16`，资源目录已有 `spark-contacts-0.1.0.spkg`）。
- 形态：iframe 桥插件，`index.ts` 经 `connectPluginBridge` 握手后自挂载；组件树自壳层功能对等迁移，数据面经 `src/sdk-host.ts` 适配层同签名桥接到 `sdk.contacts` + `sdk.runtime`（sdk-host.ts:1-15）。
- 规模：约 30 个源文件 + 3 个单测；产物 `dist/views/main.js` 2.1 MB + `main.css` 364 KB（Vue + Element Plus + jsQR 全量打进 bundle，`vite.config.ts:21-26`）。
- manifest：仅声明 `contacts:read` / `contacts:write`（manifest.json:17-20），`supportedSpaces: [personal, org]`。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性 —— 一致（一处文档陈旧，非插件问题）

- catalog.md:64「通讯录数据内核级，应用可整体替换」与插件实际完全吻合：数据全部经 `sdk.contacts` 进出，插件无本地持久化（见 2.3）。
- communication.md §4.2「数据归属不变：消息/通讯录在 sled，插件经 §4.1 API 访问」——落地符合；§4.2 灰度面更新（通讯录转为空间桌面插件窗口，无 legacy 壳层面）与 plugins/README.md:18-22 一致。
- 好友申请链路：插件只调 `sdk.contacts.sendRequest/resolveRequest/...`，协议层 friend-request/friend-accept/friend-reply 信封走 `/spark/dm/1.0.0`（p2p-dm.md §19.2），插件不触协议——口径一致。复合 requestId、隐含确认、thread 上限等内核语义在 store 注释中准确引用（store/requests.ts:11-16）。
- **文档陈旧（记给主账号，不属本插件缺陷）**：development_plan.md:51 阶段④仍写「消息与通讯录作为内核 + 壳层内置系统功能落地（**不是插件**）」、:9「消息与通讯录是内核 + 壳层内置的系统功能（不是插件）」，已被 A19 插件化事实超越，排期权威文档需修订。

### 2.2 manifest 声明与权限最小化 —— 通过

- 声明 `contacts:read/write` 与实际调用面（sdk.contacts 全域）精确对应，无多余声明。
- `sdk.runtime.listMineOrganizations` 需 `org:read`（bridge-dispatcher.ts:67），manifest 未声明——**不构成违规**：`org:read` 是基础权限，默认授予所有插件无需声明（`market/permissions.rs:50-57` BASIC_PERMISSIONS）。`sdk.runtime.currentRoot` 为免权限基础调用（bridge-dispatcher.ts:51 表外即免权限）。
- 未声明 `network:fetch`/`system:exec`/`storage:*` 等，亦无对应使用——最小化达标。

### 2.3 数据模型与内核边界 —— 边界干净，两处设计不合理

- 朋友/申请/标签/分组树/成员附加资料全部经 `sdk.contacts.overview` 水合为内存响应式缓存（store/store.ts:116-155），写回走 SDK 写方法；插件 iframe 为 opaque origin 无 localStorage（PluginIframeHost.vue:11 `sandbox="allow-scripts"`，org-avatars.ts:2-4 注释同口径），未声明/未使用 sdk.data——**无任何越权持有内核数据的迹象**。
- 不合理①：deep watch 兜底回写（store.ts:166-209）——任一响应式变更 debounce 500ms 后对该空间**全部** friends + memberExtras 逐条 `updateProfile`（store.ts:201-202）。组织空间成员上百时每次变更都是一次全量 IPC 写风暴；且这是「组件直改响应式对象绕过函数」的兜底（store.ts:158-163 自承），属于用放大写掩盖封装破洞。
- 不合理②：名片解析在插件层复刻（card.ts:99-158 四种格式解析 + card.ts:82-96 地址裁剪对齐内核 `sort_addresses`/`trim_qr_addresses`）。requests.ts:46-47 注释自承「内核只认签名节点名片，解析不了 spark-card JSON / 名片内容文本」，故插件解析出 peerId/addresses 上行。名片线形是协议面资产，插件复刻易与内核漂移；且 `trimCardAddresses`/`cardAddressRank` 在插件内**无调用方**（grep 仅 card.ts 自身），是迁移携带的死代码。
- 记录在案缺口（非新问题）：organization 域 SDK 面缺失，`organizationApi()` 恒 undefined（sdk-host.ts:96-100），组织空间「我发出的邀请」面板退化、添加成员入口不渲染（TODO.md:35 已登记）。

### 2.4 SDK 使用与解耦 —— 运行时合规，构建期有耦合

- 运行时唯一依赖 `@spark/plugin-sdk`（相对路径引用，index.ts:12-13），未 import 壳层 `app/src` 任何模块——符合 plugins/README.md:37 边界约定。
- 壳层 DTO 在 host-types.ts 保留同形拷贝并注明「壳层侧变更时按等语义纪律同步」（host-types.ts:1-6）——有纪律但本质双写，漂移风险随时间累积（OrgInviteRecordDto 等已无 SDK 同源类型兜底）。
- 构建期耦合：`vite.config.ts:21-26` 把 vue/element-plus/jsqr 以 alias 锚定 `code/app/node_modules` 副本打进 bundle——插件版本随 app 依赖漂移，无独立锁定；产物 2.1 MB（Element Plus 全量）。
- 迁移残留注释：qr-decode.ts:21-22 头注仍列壳层调用点（utils/card.ts、AddAccountPage.vue、RecoverConnectionPanel.vue），插件内实际调用点是 CardInput.vue；seed.ts:4 注释称「渲染单测（contact-groups.test.ts 等）直接依赖种子」，但该文件测的是壳层 legacy `mock/contacts`（app/src/tests/renderer/contact-groups.test.ts:3），与插件 seed 无关。

### 2.5 安全面 —— 一处硬伤、一处同型风险

- **硬伤：插件→壳层意图是死通道**。`components/open-intents.ts:18-20` 用 `window.dispatchEvent(new CustomEvent('spark:open-chat'))` 请求「发消息」，但插件运行在沙箱 iframe 内，事件不出该浏览上下文；壳层监听在壳层 window（App.vue:1211）。SDK 无导航/意图 API（仅有 `sdk.close`，plugin-sdk/src/index.ts:1315）。后果：插件版通讯录资料卡「发消息」按钮（use-contact-actions.ts:70-76）静默无效——相对壳层老 UI 是功能回归。TODO.md:36-37 登记的意图通道缺口指壳层→插件方向（已经 viewBootstrap.cardData 解，pending-contact.ts:4-9），插件→壳层方向未见登记。
- **摄像头扫码在插件形态下不可用**。iframe 仅 `sandbox="allow-scripts"` 且无 `allow` 属性（PluginIframeHost.vue:6-14），Permissions Policy 默认拒绝 iframe 内 `getUserMedia`；useQrCameraScan.ts:128-132 的摄像头取流（经 CardInput.vue:88 接入添加朋友对话框）在生产形态必被拒。壳层老 UI 在主窗口可直接取流——同为迁移回归。
- 同型风险：`navigator.clipboard.writeText`（NewFriendsPanel.vue:358，复制邀请码）在 opaque-origin 沙箱 iframe 内无 `allow="clipboard-write"`，Chromium 系必拒，WebView2 行为待核。
- 良性面：消息/资料渲染未用 v-html；无网络外呼权限；事件适配层只消费不放大权限。
- 次要不合理：事件适配把每次 `sdk.contacts.onChanged` 同时合成 ContactsSynced + OrgSynced 两个伪事件（sdk-host.ts:145-152），导致每次变更全量重拉个人空间 + 全部已缓存 org 空间——功能正确但刷新放大。
- 次要：个人空间启动必触发一次注定被拒的 `listMineOrganizations`（index.ts:50 无条件预拉；bridge-dispatcher.ts:215 ORG_SPACE_CALLS 在 personal 空间整域拒绝），靠静默 catch 吞掉——日志噪音，且把「预期拒绝」当正常路径。

### 2.6 明显不合理的设计 → 见第 4 节重设计方案

## 3. 问题清单

### 硬伤

| # | 问题 | 依据 |
|---|---|---|
| H1 | 插件→壳层「发消息」意图死通道：iframe 内 dispatchEvent 到不了壳层 window，资料卡「发消息」静默无效 | plugins/spark-contacts/src/components/open-intents.ts:18-20；use-contact-actions.ts:75；app/src/App.vue:1211；app/src/components/plugin/PluginIframeHost.vue:11 |
| H2 | 摄像头扫码（名片二维码）在沙箱 iframe 必被 Permissions Policy 拒绝，添加朋友的扫码入口在插件形态不可用 | plugins/spark-contacts/src/useQrCameraScan.ts:128-132；CardInput.vue:88；PluginIframeHost.vue:6-14（无 allow 属性） |

### 不合理

| # | 问题 | 依据 |
|---|---|---|
| U1 | deep watch 兜底回写：任一变更对全空间朋友/成员资料逐条 updateProfile，写放大且掩盖组件直改封装破洞 | store/store.ts:158-209 |
| U2 | onChanged 一变双发（ContactsSynced+OrgSynced），每次变更双重全量重拉 | sdk-host.ts:145-152 |
| U3 | 名片线形解析与地址裁剪在插件层复刻内核逻辑，且含无调用方死代码 | card.ts:82-158；requests.ts:46-47 |
| U4 | 个人空间启动必发一次注定被拒的 org 域调用，靠静默 catch 吞 | index.ts:50；bridge-dispatcher.ts:215 |
| U5 | 壳层 DTO 双写拷贝 + 构建期依赖锚定 app/node_modules，双漂移面 | host-types.ts:1-6；vite.config.ts:21-26 |

### 建议

| # | 问题 | 依据 |
|---|---|---|
| S1 | organization 域 SDK 面（邀请记录/邀请发送/org-identity/profile-extra 读口/网络状态面）按 TODO 拍板补齐，消灭 sdk-host.ts 的四个 v1 桩 | sdk-host.ts:11-14；org-identity.ts:1-4；org-avatars.ts:1-4；network-status.ts:1-4；TODO.md:35-36 |
| S2 | 产物 2.1 MB（Element Plus 全量）按需引入或评估换轻量组件库 | dist/views/main.js 实测体积 |
| S3 | 剪贴板复制邀请码在沙箱 iframe 的可用性核实并给兜底（降级为可选中文本） | NewFriendsPanel.vue:358 |
| S4 | 清理迁移残留注释与失效注释引用 | qr-decode.ts:21-22；seed.ts:4 |
| S5 | development_plan.md 阶段④「不是插件」表述修订（随 A19 事实） | development_plan.md:9,51 |

## 4. 重设计方案（文档级）

### R1（对应 H1）：插件→壳层意图通道进 SDK

- SDK 增 `sdk.navigation` 模块：`openChat({ rootId, name? })` / `openPlugin({ pluginId, viewId?, cardData? })` 两个方法起步，桥 `navigation.*` 调用面；壳层 dispatcher 校验参数白名单（rootId 64hex 形态、name 长度上限）后路由到 pending-chat/deep-link 既有链路。
- 免权限基础调用（纯 UI 导航，无数据面暴露），但**目标插件 id 不得由调用方任意伪造跳转恶意视图**——壳层只接受已安装插件 id。
- 插件侧删除 components/open-intents.ts 的 CustomEvent 实现，改调 sdk.navigation；壳层 `spark:open-chat` 事件协议保留为壳内机制。

### R2（对应 H2/S3）：设备能力收壳层，插件只收结果

- 原则与「私钥不出内核」同构：**摄像头/剪贴板属设备能力，不出壳层**。
- SDK 增 `sdk.device.scanQr()`（壳层弹原生/主窗口扫码面板，返回解码文本）与 `sdk.device.writeClipboard(text)`；iframe `allow` 属性不放开（保持沙箱最小面）。
- 若短期不做 device 面，过渡方案：iframe `allow="camera; clipboard-write"` 按 manifest 新增能力声明位（`device:camera`）按需下发——但不推荐作为终态。

### R3（对应 U3）：名片解析内核化

- SDK 增 `contacts.parseCard(text) → { rootId, peerId?, addresses? } | null`：内核统一实现四种格式解析 + 地址裁剪（复用 `trim_qr_addresses`/`sort_addresses` 唯一权威实现）+ 签名名片验签。
- 插件删除 card.ts 解析面与死代码，扫码/粘贴统一过 parseCard；`sendRequest` 入参的 peerId/addresses 由内核从 raw 自行提取，插件不再上行寻址细节（收口径：插件只递名片原文）。

### R4（对应 U1）：写路径改 dirty 跟踪，删 deep watch

- 组件一律经动作函数写资料（堵上 TagManager 直改 `profileOf().tagIds` 的破洞，store.ts:158-160 自承）；动作函数记录 dirty rootId 集合，debounce 后只回写 dirty 项。
- 删除 deep watch 兜底（store.ts:166-209）——兜底存在的唯一理由被封装修复后，全量回写随之消亡。

### R5（对应 U2）：通讯录事件面带空间标识

- `sdk.contacts.onChanged` 载荷增 `{ scope: 'personal' } | { scope: 'org', orgId }`（或拆 `onPersonalChanged`/`onOrgChanged`），桥侧按内核事件来源填充；插件按空间精准重拉，sdk-host.ts 的双伪事件合成删除。

### R6（对应 S1/U4）：organization 域 SDK 面拍板

- 按 TODO.md:35 一次性补齐：`org.inviteRecords`/`org.sendInvite`（contacts:write 档或新 `org:write`）、组织身份/扩展资料读口、网络状态读口。
- index.ts:50 的无条件预拉改为「绑定空间为 org 才拉」（一行守卫，消掉个人空间注定被拒的调用）。

## 5. 待核事项

1. WebView2（Windows 桌面）与 Android WebView 对 `sandbox="allow-scripts"` iframe 内 `navigator.clipboard.writeText` 的实际放行行为（Chromium 系按 Permissions Policy 应拒，需实测两壳）。
2. 内核 `contact_send_request` 对插件上行 `peerId`/`addresses` 的信任与校验口径（是否验签名名片、是否限地址条数）——决定 R3 前插件上行寻址的安全等级。
3. 插件版在真实 App 中「发消息」是否有其他兜底路径（如壳层全局搜索直达会话）——若有，H1 的用户可见影响面缩小，但通道本身仍是死的。
4. spark-contacts 插件版在移动端 Android 壳的实际加载路径（移动壳是否同样走 PluginIframeHost）。
