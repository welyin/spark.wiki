# 共同体模型 SDK/壳层/参考插件 + C7 删除面 — 评审记录

> 评审日期：2026-09-05 ｜ 评审角色：代码评审
> 被评审改动：共同体模型变更集之「SDK/壳层/参考插件 + C7 删除面」区域——
> `code/packages/plugin-sdk`（bridge/protocol.ts、bridge/client.ts、index.ts
> 三模块扩展）、`code/app/src-tauri/src/commands/`（affairs.rs / credentials.rs /
> policy.rs + mod.rs / lib.rs 注册）、`code/app/src/plugin/`（bridge-dispatcher.ts、
> sdk-browser.ts）、`code/app/src/api/`（types.ts / command-map.ts / index.ts
> 三域）、`code/app/src-tauri/src/market/permissions.rs`、
> `code/plugins/` 下 spark-affairs / spark-verify-hoa / spark-threshold-vouch
> 三个 C11 参考插件，以及 C7 删除面（orgkey / org:acl / grantAccess 家族在
> 内核 + tauri + 桥 + SDK 的残留扫描）。
> 对照：总体方案 [community-affairs](../architecture/community-affairs) §7.2
>（权限命名以实际落地 `affairs:*` / `credentials:read` / `policy:*` 为准）、
> [plugin_system](../architecture/plugins/plugin_system) 边界约定（插件只依赖
> @spark/plugin-sdk、壳层不 import 插件模块）；规格：
> [community 协议区](../protocol/community/README)（affair / credential /
> policy / read-gate / org-genesis / org-signature / affair-sync）。
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [community-affair-review](community-affair-review.md)（C1/C6 内核容器）、
> [community-credential-policy-review](community-credential-policy-review.md)
>（C2/C5/C9 内核门面）——本区域为同变更集的壳层/插件侧续审。

## 1. 评审结论

**有条件通过：SDK / 壳层命令层 / 权限位 / api 三域 / C7 删除面全部通过；
三个 C11 参考插件（spark-affairs / spark-verify-hoa / spark-threshold-vouch）
打回**——它们按 C9 落地前的「计划接口」编写，与已落地 SDK 面全面错位，
且其中两个插件的签名主体存在概念性错误。阻塞项全部集中在插件目录，
修复不触动 SDK/壳层任何已通过的结论。

## 2. 逐项发现

### 2.1 SDK / 壳层 / 权限（通过面）

- **§7.2 接口面逐字落地**：sdk.affairs = 关注/取关/列出已关注/提交操作/读日志/
  读决议/阶梯账龄（client.ts:501-512），sdk.credentials = 读持有凭证/呈现
  holderProof/查询验证人、**无签发接口**（client.ts:515-521），sdk.policy =
  读草稿/提交草稿（client.ts:524-528）——与 §7.2 表逐行一致。✅
- **权限三处逐字对齐**：桥 dispatcher `CALL_PERMISSIONS`（bridge-dispatcher.ts:
  94-105）、market/permissions.rs `PLUGIN_PERMISSIONS`/`ADVANCED_PERMISSIONS`
  （permissions.rs:29-33、60-64）、§7.2 注记（五位全高级）三方一致；
  `affairs.follow/unfollow/submitOp` 归写位、`readLog/readResolution/
  ladderStatus/listFollowed` 归读位，与 §7.2「关注/取关/提交操作 = 写」
  分派吻合。✅
- **fail-closed 到位**：dispatcher 未知调用一律 `Access denied`（bridge-
  dispatcher.ts:406-408）；未授权不落入实现；grantedPermissions 读取失败按
  空清单最小授权（:208-214）。内核 presentHolderProof 校验「域身份公钥 ==
  凭证 holder 公钥」，防为别人的凭证出具持有证明（core/src/kernel/
  credential_ops.rs:64-72）；held 凭证静态校验失败拒绝签名（:61-62）。✅
- **签名域不自报**：presentHolderProof 的 pluginDomain 由桥绑定身份注入
  （sdk-browser.ts:188-195、api/index.ts:407-411、credentials.rs:53-69
  三跳均不透传插件自报值）。✅
- **命令层结构合规**：三文件均为 `*_inner(&mut Kernel)` 可单测 + `#[tauri::command]`
  薄壳 + lib.rs:322-333 注册（commands/affairs.rs、credentials.rs、policy.rs）；
  测试用 tempdir 起真内核直调 inner（affairs 3 用例、credentials 2、policy 2），
  不 mock。✅
- **信封纪律**：protocol.ts v:1 不变、新模块仅扩展 module 面（protocol.ts:
  76-77 注释列全 12 模块）；parseBridgeMessage 对未知 type 返回 null 丢弃
  （:273-274）。✅
- **边界约定**：三插件仅经相对路径依赖 `packages/plugin-sdk/src`（含
  vue/element-plus 自包含打进 bundle），不 import 壳层模块；反向全仓搜壳层
  import 插件模块零命中。QuickJS 后台运行时的 `capability_permission`
  不含 affairs/credentials/policy，与 SDK 类型上「仅 iframe 桥模式可用」
  注释自洽（后台插件调不到、也不会被静默放行）。✅
- **api 三域**：types.ts:6-18 直接 re-export plugin-sdk 类型（单一事实源，
  跨进程 DTO 不重复定义）；command-map.ts:149-161/288-300 channel 映射与
  形参表齐全。✅
- **C7 删除面**（见 §2.3 专节）：删净，无功能性残留。✅

### 2.2 三个参考插件（打回面）

**阻塞 1：manifest 权限名非法，安装时静默过滤 → 插件全功能被权限层封死。**
spark-affairs 的 spark-plugin.json:14 与 manifest.json:14 声明
`"affair:read"` / `"affair:write"`（单数）；spark-verify-hoa 的
spark-plugin.json:15 声明 `"credential:verify"` / `"credential:present"`。
合法位是 `affairs:read` / `affairs:write` / `credentials:read`
（permissions.rs:29-31）。`normalize_declared_permissions` 静默过滤非法项
（permissions.rs:72-80），安装照常成功但 granted 里永远没有这些位——
桥 dispatcher 逐调用拒绝（bridge-dispatcher.ts:417-420）。用户看到的是
「装好了但任何操作都 Access denied」，无任何提示。附带：sdk-affairs.ts:11
注释「affair:read（基础）」与 §7.2「五位全高级」也相悖，说明插件写的是
旧版权限设想。

**阻塞 2：插件接口面与已落地 C9 SDK 全面错位（运行时必炸，且被静默吞）。**
spark-affairs 自定义 `AffairsModule`（sdk-affairs.ts:29-54）要求
`create / follow(affairId) / listMine / listWall / get / appendOperation /
listOperations / subscribe / getLadderState / getResolution`，已落地 SDK 是
`follow(genesis) / unfollow / listFollowed / submitOp / readLog /
readResolution / ladderStatus`。`requireAffairsModule` 只做存在性检查
（sdk-affairs.ts:61-67），sdk.affairs 存在即放行，随后
`this.affairs.create(...)` 到桥层才炸「unknown SDK call affairs.create」
（service.ts:100、114、133、147）。spark-verify-hoa 同病：
`CredentialsModule.present/verify/isRevoked`（sdk-credentials.ts:15-22）
对落地 SDK 的 `listHeld/presentHolderProof/queryVerifiers`。
更糟的是错误吞噬路径：verify-hoa `presentCredential` 以错误文案是否含
「尚未提供 sdk.credentials」区分模块缺失与权限降级（service.ts:220-232），
落地后实际错误是 unknown-SDK-call，走静默 `return false`——出示失败被
当成「权限降级」如实呈现，错位被完全掩盖。三个插件的全部测试都 mock
自己定义的接口（affairs.service.test.ts 等），钉住的是不存在的契约，
对本错位零防护。

**阻塞 3：验证/担保插件的签名主体概念性错误——identity:sign 签的是插件域
身份，不是验证人/担保人身份。**
插件内 `sdk.identity.sign` 一律以**插件域身份**（plugin:spark-verify-hoa
的域私钥）签名（dispatcher → identitySign(payload, pluginDomain)，
bridge-dispatcher.ts:254-257；确认弹窗文案亦写明「签名以该应用域身份出具」）。
后果：spark-verify-hoa 中任何验证人签发的凭证，签名公钥都是同一把插件域
钥匙（service.ts:179-180），凭证无法绑定验证人个人身份——信任声明
（credential.md §4）、按验证人的注销链（§3）、既往不咎时间线（§6 第 4 步
「issuer ∈ trustDecl」）全部无从成立；`issuerRootId: verifierRootId`
（service.ts:167）只是自报文本，密码学上不证明任何东西。
spark-threshold-vouch 同病：所有担保与组装签名共用插件域钥匙
（service.ts:121、157），`voucherRootId` 为明文自报，恶意用户可为任意
担保人伪造担保且验签通过——「任何节点可验」验的只是插件钥匙。
参考插件示范的是错误范式，必须以某种用户身份签名路径重做（或明确降级
为演示级并在 UI/文档中如实标注不证明个人身份）。

**阻塞 4：spark-verify-hoa 的凭证线形不是协议凭证。**
其 `HoaCredential`（model.ts，credentialId/subjectRootId/issuerRootId/
unitNo/signature.payload 自定义拼接）与 credential.md §2 线形
（credV/credType/issuer/holder/subjectDomain/claims/method/linkRef/
issuedAt/sig，credId = sha256hex(canonical 剔除 sig)）完全不同：签发产物
进不了 `cred:held:` 键域、过不了内核验证链（结构→credId 复算→验签→
信任匹配→注销检查），与 C2 内核凭证体系零互操作。作为「验证插件参考
实现」，这示范了一条死路。

### 建议（不阻塞）

1. spark-affairs model.ts 客户端上限（title 80 / summary 500 / tags 8）严于
   协议（affair.md §2.1：120 / 1024 / 16）——客户端更严本身合法，但参考
   实现应注释注明「协议上限 120/1024/16，此处客户端收紧」，防后人把 80
   当协议线。
2. spark-affairs `sortOperations`（model.ts:228-235）按 anchoredAt 排序且注释
   称「任何副本排出同一顺序」——anchoredAt 是本机存证锚定时刻，各副本随
   到达时间不同而不可复现；affair.md §8 的确定性键是 opHash 字典序。
   展示层排序可以锚定时间优先，但注释的确定性声明不成立，应改写（或
   计数/判定场景一律 opHash 键）。
3. spark-affairs 的插件级 `signOperation`（service.ts:83-92）签名人同样是
   插件域身份，`author` 为明文自报——在 submitOp 已由内核 actor 签名背书
   的落地模型下这层「防抵赖」签名不增加证明力，属误导性装饰，建议移除或
   注明仅为演示。
4. core 侧两处注释引用已退役记录作口径说明（`credential/trust.rs:74`、
   `credential/types.rs:207`「同 org:acl 口径」）——规则本身已写全
   （seq 大者胜、同 seq 比 updatedAt），引用 org:acl 徒增考古成本，建议
   改成自描述。

### 提示（nit）

- 三个插件的 `newId` 用 `Date.now + Math.random`（verify-hoa service.ts:47-49、
  vouch service.ts:36-38）——演示可接受，正式数据 id 建议内容寻址或
  单调序号。
- bridge-dispatcher.ts:136-144 `VIEW_ALLOWED_CALLS` 中 background 视图
  标 null（全量），注释说类型保留仅为兼容历史清单解析——与「后台视图已
  下线」的注释自洽，但 message-card 白名单不含 affairs 只读（卡片视图无法
  渲染议题摘要），若未来有卡片只读需求需扩表，届时记得同步
  CALL_PERMISSIONS。
- 三插件 manifest `id` 用短名（`spark-affairs`），spark-plugin.json 注释
  已声明待分发模型迁移改仓库地址——与 plugin_system 分发设计对齐，提醒
  迁移时三处（pluginId 存储键/会话 bot 前缀/已安装状态）同步改。

### 2.3 C7 删除面专项（通过）

- 全仓 `code/` 搜 `orgkey|org:acl|grantAccess|revokeAccess|listAccess|
  grant_access|AclRecord|orgkey_deliver`：tauri 命令、桥 dispatcher、
  plugin-sdk、前端 api **零命中**；kernel 侧命中 17 处**全部为注释型
  C7 注记**（`sync/orgsync/access.rs:4-5` 头注、「随 encrypted 轴退役移除」
  系列注记），无功能性引用——编译器已收尸，与设计 §5.2 处置表逐行吻合。✅
- 声明轴：前端 `encrypted|confidentiality|readers` 零命中（`app/src`），
  收缩为单值 filtered 在壳层无残留。✅
- crypto_box 机械层保留（epoch/mod.rs、access.rs）符合「M3 复用同一层」
  的既定决策，非残留。✅
- 唯一改进点见 §2.2 建议 4（注释引用 org:acl 口径），不阻塞。

## 3. 遗漏覆盖清单

| 缺口 | 位置 | 说明 |
|---|---|---|
| 插件→真宿主无端到端测试 | code/plugins/*/tests | 全部 mock 插件自定义接口，既没发现接口错位（阻塞 2），也没发现权限名非法（阻塞 1）；建议至少一条「真 connectPluginBridge + createPluginBridgeDispatcher」链路测试或 contracts 核对脚本 |
| 权限名合法性无安装面断言 | market/permissions.rs | normalize 静默过滤非法权限，无测试/日志暴露被过滤项——建议在 normalize 时记日志或给安装侧提示，并把三插件 manifest 权限名校验补成测试 |
| market/permissions.rs 无单测 | permissions.rs | normalize/resolve 纯函数易测（现 98 行零 #[cfg(test)]），至少钉「非法项过滤、高级须声明才授予」两条 |
| C7 残留无守卫测试 | 全仓 | 本次靠评审人工 grep 确认删净；建议加一个 grep 型测试/CI 检查（禁 `org:acl:`/`orgkey:`/`grant_access` 出现在非注释上下文），防回潮 |
| dispatcher 三新域权限矩阵 | bridge-dispatcher.ts | CALL_PERMISSIONS 新五行未见独立 vitest（本次未跑前端测试，未验证是否已有）；若无，补「未授权拒绝/授权放行」矩阵用例 |
| 签名主体范式无文档兜底 | plugin_system / community-affairs | 阻塞 3 的根因是「插件拿不出用户身份签名」这一能力缺口本身——SDK 只有插件域签名。需在 plugin_system 或 §7.3 明确「验证/担保类插件如何绑定用户身份」（能力需求或诚实降级口径），否则下一批业务插件会重蹈 |

## 4. 验证

- 只读评审，未改代码；未跑构建/测试（前轮 community-affair-review /
  community-credential-policy-review 已分别跑过 core 全量并绿，本区域
  的壳层测试随前轮或 CI 覆盖，建议合并前补跑 src-tauri 测试与前端
  vitest 确认本区域无回归）。
- 关键证据均带 文件:行号；接口错位与权限名问题经四文件交叉核对
  （插件 manifest ↔ permissions.rs ↔ dispatcher CALL_PERMISSIONS ↔
  plugin-sdk client.ts）。

## 5. 处置建议

- SDK/壳层/权限/C7：维持现状，可直接随主干走。
- 三个参考插件：打回作者重做对接——① 权限名改 `affairs:*` /
  `credentials:read`；② 按落地 SDK 面重写 service 对接层（creation 语义
  需与内核 affair_follow(genesis) 对齐：创建 = 本地构造创世记录→follow→
  submitOp）；③ 验证/担保签名主体问题需先在设计层拍板（见 §3 末条）；
  ④ spark-verify-hoa 凭证改发协议线形或明示为不互操作演示。
