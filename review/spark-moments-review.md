# spark-moments 评审报告

> 日期：2026-10-07
> 对象：`code/plugins/spark-moments`（朋友圈：个人空间动态、点赞评论、消息卡片视图，0.1.0）
> 评审方式：设计 review（不改代码）；依据为插件源码、`code/packages/plugin-sdk`、壳层桥分发器（`app/src/plugin/bridge-dispatcher.ts`）、内核（`core/src/kernel/feed_ops.rs`、`app/src-tauri/src/market/permissions.rs`）与权威文档（catalog、开发指南、`wiki/product/moments.md`、`wiki/architecture/plugins/social-feed.md`）。

## 1. 插件概况

- manifest：`plugins/spark-moments/manifest.json` — id `spark-moments`，domain `plugin:spark-moments`，version `0.1.0`，category `social`，supportedSpaces `["personal"]`（manifest.json:10），views = `default`（app）+ `notify-card`（message-card），`background: views/background.js`，`chrome.hostTitleBar: false`（manifest.json:15-18），permissions 六项：`identity:sign, identity:verify, contact:read, feed:read, feed:write, message:app`（manifest.json:19-26）。
- 形态：iframe 桥插件，入口与 spark-example 同构（index.ts:27-56）；QuickJS 后台承担 feed 三通道验签收件 + 互动通知（background.ts:424-427）；notify-card 为互动通知消息卡片。
- 数据面：**新数据 API** `sdk.data.declareCollection`（personal scope 默认 sync，service.ts:72-99）——与 spark-example 的旧 docs 通道形成新旧两代样例。集合三个：`spark-moments:posts` / `spark-moments:interactions` / `spark-moments:profile`（model.ts:48-53），lww-record。
- 投递面：`sdk.feed` 三通道定向投递 `spark-moments:post | interaction | delete`（service.ts:66-70），互动为「互动者→作者→投递名单」两跳广播（service.ts:281-310, 391-405）。
- 仓库声明：`spark-plugin.json` 权限清单与 manifest.json 不一致（见问题 U1）。
- 边界定位：个人空间插件，与 spark-example（组织微博，组织域）分属两个容器；产品文档红线「朋友圈与组织内事务绝不混排……切换到组织看到的是组织微博/论坛」（`wiki/product/moments.md:33`，依据 spaces-and-plugins §8.3）。

## 2. 逐维度评审结论

### 2.1 与权威文档一致性

**结论：定位与 catalog 一致；产品 wiki 的权限表已过时（A18 权限归一未回写），代码内一处注释与现实矛盾。**

- catalog 登记「个人空间动态、点赞评论、消息卡片视图，已开发版本（0.1.0）」（`docs/product/plugins/catalog.md:61`）——与 manifest 逐项吻合。**一致**。
- 数据模型对齐修正后的 moments.md §6：三集合、scope sync（model.ts:14-17 头注引用 social-feed §10 偏差表第 1 条；moments.md:188 修正注）；互动复合键 `{postId}:{type}:{rootId}` 与 moments.md:185 逐字一致（model.ts:323-325）。
- **不一致**：moments.md §8 权限表仍写 `feed:deliver`（moments.md:308），而 A18 起 canonical 权限位为 `feed:write`（投递）/`feed:read`（收件），旧位「保留向后兼容但不再门控任何调用面」（`app/src-tauri/src/market/permissions.rs:26-28`；桥 dispatcher `app/src/plugin/bridge-dispatcher.ts:88-91`；内核 QuickJS 面 `core/src/plugin/host_env/mod.rs:380-382`）。代码 manifest 已用新位，wiki 未回写。
- **注释失真**：model.ts:12 称集合名「与 manifest 权限声明一一对应（storage/identity/contact/feed/message）」，但 manifest 并未声明 storage——storage:read/write 是基础权限恒授予（permissions.rs:49-55），功能无损，注释口径错误（S1）。
- 开发指南 §6 称新数据 API「个人空间插件现已可用」（plugin-development-guide.md:155）——本插件即首个实际使用者，与文档口径一致。

### 2.2 manifest 声明与权限最小化

**结论：权限面基本最小化，但两处声明问题：identity:verify 冗余、双清单分叉（后者可能致命）。**

- `identity:verify`（manifest.json:21）是基础权限、恒授予、免使用时询问（permissions.rs:49-55；host_env/mod.rs:383-386）——声明冗余，最小化角度应删除（S2）。
- `feed:read`/`feed:write`/`contact:read`/`message:app`/`identity:sign` 均有真实消费点（feed 收发 service.ts:226, 186, 411；通讯录展开 service.ts:110-128；应用消息 service.ts:533；签名 service.ts:209）。storage 未声明但由基础权限覆盖（dispatcher 强制 data.* → storage:read/write，bridge-dispatcher.ts:59-66）——功能正确。
- **双清单分叉**：spark-plugin.json 声明 `feed:deliver`（旧位，不门控任何调用）且缺 `feed:read`（spark-plugin.json:9-15），manifest.json 声明 `feed:read/feed:write`。若市场安装授权以仓库声明为准，则投递（feed.deliver→feed:write）与收件（feed.pull→feed:read）双双被拒，插件功能全灭；若以包内 manifest 为准则无碍。**分叉本身是不合理，致不致命待核**（U1 + 待核 1）。
- `chrome.hostTitleBar: false` 有 SDK 类型定义（`packages/plugin-sdk/src/index.ts:1451-1453`）且移动端退出钮逻辑自洽（ui-layout.ts:6-14），但开发指南 §4 字段说明未收录 `chrome`/`background`（plugin-development-guide.md:108-115）——文档缺口（S3）。

### 2.3 数据模型（集合命名 / 存储键 / 同步语义）

**结论：集合命名规范、同步语义选型正确；评论键设计是产品级缺陷，另有一处死代码与一处线形不一致。**

- 集合名 `spark-moments:*` 前缀 == 插件 id，符合新数据 API 的内核强制约定（model.ts:11）；personal scope 默认 sync 的声明正确（service.ts:72-77，对照 moments.md:188 修正）。
- **评论键 `{postId}:{type}:{rootId}`（model.ts:323-325）+ lww-record = 每个用户对每条动态只能存在一条评论/一个赞**——第二条评论覆盖第一条。moments.md:185 如此规定，代码实现与文档一致，但与 manifest description 自称「对标微信朋友圈核心体验」矛盾（微信允许多条评论）。属产品级**不合理**（U2），需修订产品文档与键设计。
- 死代码/半成品：model 定义了 `buildMomentId`（model.ts:208-212）但 service 实际用 `newId('post')`（service.ts:181）；删除签名载荷 `buildDeleteSignPayload`/`encodeDeletePayload`（model.ts:271-274, 486-497）定义了却从未被 service.deletePost 使用（见 2.5 H1）。
- 投递线形不一致：deliverPost 以信封 `{post: …}` 投递（service.ts:223-231，测试亦钉死该线形 tests/moments.service.test.ts:78-82），而 receivePost 把 payload 直接当 `MomentsPost`（service.ts:244）——见 2.5 H3。
- 存储键：interactions 以复合键寻址、posts 以 postId 为键「重复投递天然覆盖」（service.ts:252 注释引用 social-feed §4.3）——幂等设计正确。
- 同步语义：posts 为 lww-record，作者覆盖（软删除 deletedAt）可经 pdsync 收敛到自设备；但**编辑语义缺失**——发帖后无编辑流程，接收方副本只在删除时更新（U3，产品可接受则降级为建议）。
- 规模隐患：feed body 上限 32 KiB（`core/src/kernel/feed_ops.rs:68`），投递载荷内嵌 `recipients`/`visibleList` 全名单（service.ts:223-231），大通讯录下有超限风险（待核 4）。

### 2.4 SDK 使用与解耦

**结论：分层纪律好（service 收敛 + composable 收口）；但双收件路径职责重叠且无去重。**

- SDK 调用集中 service 层、视图经 `composables/useMoments.ts` 收敛（useMoments.ts:1-6），不直接碰 sdk.data/feed/contacts——沿用 spark-example 纪律，权限审计面清晰。
- 运行时依赖仅 SDK 包 + vue/element-plus（index.ts:9-16），无壳层 import，符合指南 §1 边界。
- background.ts 因 QuickJS 零依赖约束把 model 纯函数逐字内联（background.ts:20-22, 68-148）——约束真实，但**两份事实源无同步机制**，漂移风险（S4；tests/background.test.ts 存在，缓解但不消除）。
- **双写者问题**：iframe 视图（useMoments.ts:114-147）与 QuickJS 后台（background.ts:388-401）都订阅同一收件箱、都会生成互动应用通知（useMoments.ts:150-175 与 background.ts:292-329），且**都没有通知去重台账**——spark-example 的 localStorage 台账模式（spark-example/service.ts:62-97）未被继承，同一互动可能产生两条应用消息（U4）。
- `service.ts:376` 用 `post.authorRootId !== this.sdk.domain` 做「本人动态」判定——`sdk.domain` 是插件域身份字符串（SDK 语义见 plugin-development-guide.md:128），与 rootId 永远不等，守卫形同虚设；且该分支仅注释、不阻断，随后 `if (post && this.sdk.feed)` 照常广播（service.ts:374-387）。**硬伤**（H2 的一环）。

### 2.5 安全面（XSS / 消息卡片注入 / 投递伪造）

**结论：渲染侧干净；feed 收件侧存在三个硬伤——删除可伪造、互动广播可伪造、视图收帖路径断路，且可串联成放大攻击。**

- XSS：全插件无 `v-html`/`innerHTML`（grep 全仓无命中）；动态文本、评论、昵称全走 Vue 插值转义；图片经 `data:{mime};base64` 进 `<img>`（ThumbImage.vue:50-53），mime 虽为对端可控字段，但 `<img>` 上下文不执行脚本（含 SVG），风险低。卡片 NotifyCard 同样纯插值（NotifyCard.vue:11-27）。XSS：**安全**。
- 消息卡片注入：cardData 仅互动摘要字段 + postId 引用（notify-card.ts:25，service.ts:537-549），`triggerCardAction('open-post', {postId})` 单动作上行（NotifyCard.vue:72-77）。**安全**。
- **H1｜删除通知可伪造**：`service.deletePost` 投递的删除 payload 为**无签名** `{postId, deletedAt}`（service.ts:440-444）；`service.receiveDelete` 对任何带 postId 的 payload 直接标记删除、零校验（service.ts:449-456）；后台 handleDelete 对无签名删除仅警告「旧版降级」仍执行（background.ts:358-366）。后果：任意联系人向 spark-moments:delete 发 `{postId}` 即可删掉我本地的任意动态副本。model 层的删除签名载荷（model.ts:271-274）已定义却未接线，属半成品安全机制。即便签名路径，background.ts:347-365 验签后也未校验 `payload.authorRootId` 与本地 `post.authorRootId` 一致。
- **H2｜互动广播无签名 + 作者守卫失效 = 伪造放大**：第二跳广播 payload 不带签名（service.ts:391 注释自认），接收方 `receiveInteractionBroadcast` 无验签直接落库（service.ts:415-422；后台同 background.ts:240-248）——任意联系人可伪造「任意 rootId 赞了/评论了某动态」写入我的时间线。叠加 H2 的守卫失效（service.ts:376）：攻击者把「第一跳」互动直接投递给非作者收件人，受害本机即按其本地 post.recipients 把伪造互动**放大广播**给全名单（service.ts:384-386，background.ts:261 的「内核定向投递到作者故本机即作者」假设不成立——recipients 由发送方指定，内核只做形态/收件人过滤，feed_ops.rs:19, 60-69）。
- **H3｜视图路径收帖断路**：投递线形是信封 `{post}`（service.ts:228），receivePost 却不拆封直接 `payload as MomentsPost`，`post.id` 恒 undefined → 一律拒收（service.ts:242-247）；只有后台 handlePost 做了 `envelope.post ?? envelope` 兼容（background.ts:203-204）。内核 feed 对 payload 仅做 body 校验透传（feed_ops.rs:74, 86-88），信封不会在链路中被拆。单测用裸 post 直调 receivePost（tests/moments.service.test.ts:151），未覆盖真实线形，故未暴露。后果：QuickJS 后台未运行/被禁用期间，视图在线收帖与 pull 补读全部静默丢弃动态。
- 隐私外泄：投递载荷携带完整 `recipients` + `visibleList`（deliverPost 只剥离头像，service.ts:223-225），与 model.ts:336「投递名单只存作者本机，不外泄」的设计意图直接矛盾——exclude 场景收件人可反推被排除者（U5）。
- 诚实标注的共性缺口：域身份签名无法反推 rootId，公钥↔作者绑定未校验（background.ts:15-18）——与 spark-example 同款的记录在案缺口，验收时不应视为已解决。

## 3. 问题清单

**硬伤**：

- H1｜删除通知全链路无签名强制，任意联系人可远程删除本地动态副本（service.ts:440-456；background.ts:358-366；签名机制半成品 model.ts:271-274, 486-497）。
- H2｜互动广播免验签 + 作者守卫失效（`sdk.domain` 误用，service.ts:376），伪造互动可被放大广播（service.ts:384-422；background.ts:240-248, 261）。
- H3｜视图路径 feed 收帖不拆信封 `{post}`，全部静默拒收（service.ts:228 vs 244；feed_ops.rs:74, 86-88；测试盲区 tests/moments.service.test.ts:151）。

**不合理**：

- U1｜spark-plugin.json 与 manifest.json 权限清单分叉（`feed:deliver` vs `feed:read/write`，spark-plugin.json:9-15）——市场锚定文件声明的权限不门控任何调用面。
- U2｜评论复合键 `{postId}:{type}:{rootId}` 限制一人一评，与「对标微信朋友圈」定位矛盾（model.ts:323-325；moments.md:185；manifest.json:7）。
- U3｜动态无编辑语义：lww-record 支持覆盖但无编辑投递通道，接收方副本永远停留在首投版本。
- U4｜视图与后台双写者都会生成互动通知且无去重台账（useMoments.ts:150-175；background.ts:292-329；对照 spark-example/service.ts:62-97）。
- U5｜投递载荷外泄 recipients/visibleList 全名单，与「名单只存作者本机」的设计意图矛盾（service.ts:223-225；model.ts:336）。

**建议**：

- S1｜model.ts:12 注释「与 manifest 权限一一对应（storage/…）」失实，storage 未声明（基础权限恒授予）。
- S2｜删除 manifest 冗余的 `identity:verify` 声明（基础权限，permissions.rs:49-55）。
- S3｜开发指南 §4 补 `background`/`chrome` 字段说明（plugin-development-guide.md:108-115）。
- S4｜background.ts 内联纯函数与 model.ts 双事实源，建议构建期由 model.ts 生成内联段或加一致性测试。
- S5｜moments.md §8 权限表回写 A18 后的 `feed:read/feed:write`（moments.md:308）。
- S6｜`buildMomentId` 死代码（model.ts:208-212 vs service.ts:181 用 newId）。
- S7｜图片 mime 对端可控，建议接收侧按 magic number 或白名单收敛后再渲染（当前风险低）。

## 4. 重设计方案

针对硬伤与不合理项的文档级重设计（不改代码）：

1. **删除与互动的全链路签名化**（修 H1/H2）：
   - 删除：`deletePost` 改用已定义的 `buildDeleteSignPayload`/`encodeDeletePayload`（签名失败则不投递，与互动第一跳同口径）；接收方验签 + 强制校验 `payload.authorRootId === 本地 post.authorRootId`；删除「无签名降级」分支——跨版本兼容以「旧版删除不生效 + 日志」为代价换安全，一次性版本说明解决。
   - 互动广播：第二跳 payload 携带原互动者签名 + 作者转发签名双重证据；接收方验证作者转发签名（证明「该动态作者认可此广播」）后落库。
   - 作者判定：当前用户 rootId 经构造参数/方法入参注入 service（useMoments 已有 myRootId），替换 `sdk.domain` 误用；非本人动态的第一跳互动只落库不广播。
2. **统一 feed 线形与收发对称**（修 H3）：三通道一律走 model 层 `encode*/decode*`（信封或扁平二选一，建议信封 `{kind, body}` 以留扩展位）；`receivePost` 必经 `decodePostPayload`；测试改为以「deliver 的线形」驱动接收路径（集成式 mock：deliver mock 捕获 payload 直接喂 receive*），消灭当前「测试用裸对象、生产用信封」的盲区。
3. **通知单写者 + 去重**（修 U4）：明确「互动通知仅由 QuickJS 后台生成」（视图在线时后台也在运行），或照搬 spark-example 的 localStorage 台账（spark-example/service.ts:62-97）做双写者去重；优先前者，消灭一类一致性 bug。
4. **投递名单私有化**（修 U5）：`recipients`/`visibleList` 从投递载荷剥离，仅存作者本机记录（或单设作者私域集合 `spark-moments:delivery` 以 postId 为键）；接收方收到互动广播时的可见性依据改为「本机确有该 post」（已是事实判据，service.ts:413 注释）。
5. **评论模型升级**（修 U2）：键改 `{postId}:comment:{rootId}:{commentId}`，支持多条评论；remove 语义改墓碑记录（保留 ts 供排序收敛）；同步修订 moments.md §6.2。
6. **manifest 双文件归一**（修 U1）：以包内 manifest.json 为唯一事实源，构建期生成 spark-plugin.json 的 permissions/category；删除冗余 `identity:verify`；wiki 权限表随 A18 回写。
7. **编辑语义**（修 U3，可选）：若产品要支持编辑，复用删除通道模式新增 `spark-moments:edit` 签名投递；若不要，应在 moments.md 明示「动态发出后不可编辑，仅可删除」。

**与 spark-example 的边界评估**：边界**清晰**。容器隔离是第一道分界——moments `["personal"]`、example 组织域（catalog.md:60-61 分行登记）；产品红线「信息流不跨容器混排」（moments.md:33）排除了功能混排；数据面也完全不同（feed 定向投递 vs orgId 快照同步）。唯一模糊点在对方一侧：example 的 supportedSpaces 含 `personal`（见 spark-example 评审 U1），收敛后两插件边界完全干净。

## 5. 待核事项

1. 市场安装授权以包内 manifest.json 还是仓库 spark-plugin.json 为准——决定 U1 是文档瑕疵还是致命缺陷。
2. message-card 视图能力裁剪是否放行 `data.readBlob`（NotifyCard 缩略图依赖，NotifyCard.vue:6 注释自称「若未放行则降级」，需对照 dispatcher 裁剪表）。
3. 内核 feed 入站是否有「发件人 ∈ 收件人联系人」之外的过滤（feed_ops.rs:19 称「壳层权限 + 内核收件人过滤」），即 H1/H2 的攻击者是否须先互为联系人。
4. 大通讯录场景 recipients 内嵌投递逼近 32 KiB 上限（feed_ops.rs:68）的实际阈值与失败表现。
5. lww-record 在 pdsync 下的远端覆盖细节：作者软删除标记能否可靠收敛到全部自设备（多设备验收口径 moments.md:188）。
6. QuickJS 后台与 iframe 视图同时在线时，`feed.pull` 游标是否共享（同一收件箱被两侧各自 pull 的语义）。
