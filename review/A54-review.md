# A54 评审

> 评审日期：2026-10-09 ｜ 评审角色：代码评审（只评审，未改代码）
> 被评审改动：`app/src/plugin/bridge-dispatcher.ts`、`app/src/components/plugin/PluginIframeHost.vue`、
> `app/src/tests/renderer/plugin-iframe-host-events.test.ts`、`docs/dev/plugin-development-guide.md`（git diff 工作区未提交改动）。
> 背景：sdk.affairs.create 已全链路存在（`packages/plugin-sdk/src/bridge/client.ts:639-655`，内核
> `core/src/kernel/affair_ops.rs:397` 校验），本次补齐的是 AffairChanged 订阅事件的 affairs:read 权限门控缺口。

## 结论

**通过**（无硬伤）。门控方向正确、fail-closed、与桥 dispatcher 权限口径同源同模式；事件载荷不含事务内容，
泄露面收敛到位；测试正反用例齐全且实测 8/8 通过；文档与 SDK 签名核对基本一致。有 3 条「不合理」均为注释/
文档口径问题，建议随本次一并修复；另有 §7.2 接口表待更新事项（按要求只指出，未改）。

## 问题清单

### 硬伤

无。

已逐项核实的关键点（均 ✅）：

1. **门控方向与默认值（fail-closed）**：`PluginIframeHost.vue:509` `if (!grantedPermissions.value.has('affairs:read')) return;`
   ——`grantedPermissions` 默认空集（:221），市场安装状态读取失败置空集（:368-370），即无权限/读取失败一律不推。
   listener 注册（:505）在授权清单加载（:361-373）之后，且闭包在事件时读 `.value`，无时序窗口。
2. **与 dispatcher 三重过滤的一致性**：事件订阅本就不经 call 表（`bridge-dispatcher.ts:166-169` 注释已如实说明），
   门控落在转发点是唯一可强制位；授权数据源与 dispatcher 第一重过滤同为市场安装状态 `grantedPermissions`
   （内核持久化，渲染进程不可自报），与既有 FeedReceived(feed:read)/ChatReceived(messages:read)/
   ContactsSynced(contacts:read) 门控逐行同模式。权限位与 `app/src-tauri/src/market/permissions.rs:31-32,70-71` 逐字对齐。
3. **事件转发面/泄露**：AffairChanged 载荷 = affairId（公共身份哈希）+ change 类别 + submitted 时 opHash/status、
   replicated 时 accepted/drained 计数（`core/src/kernel/affair_ops.rs:416-419,431-434,495-500`、
   `core/src/kernel/inbound_dm/affairsync.rs:113-118`）——无任何事务内容，opHash 为哈希不可还原内容。
   事件粒度（轻量通知 + 插件重读 readLog 收敛）与 PluginDataChanged 同口径，合理。门控后无 affairs:read 的插件
   连 affairId 存在性也收不到，与读面同权限位。全仓 AffairChanged 向插件的转发仅此一处
   （`sdk-browser.ts:259` 注释确认 QuickJS/background 面无 affairs 模块），无绕过路径。
4. **测试覆盖**：正例（授权收 submitted 与 replicated 两种载荷形状）+ 反例（重挂无权限插件收不到）齐全；
   实测 `npx vitest run src/tests/renderer/plugin-iframe-host-events.test.ts` 8/8 通过。
5. **文档签名核对**（guide §5.1 vs `client.ts:639-655`/`index.ts`）：create 入参
   {type,title,summary,tags,rules,extra} 与 `AffairGenesisInput`（affair-wire.ts:190-202）一致（refs 可选未示例，不算错）；
   返回 { affairId, genesis } 与 index.ts:1001 一致；onChange 事件形状与 `AffairChangeEvent`（index.ts:708-718）
   逐字一致；「仅 iframe 桥模式」与 index.ts:991 一致；「affairId 自认证复算，插件不传不猜」与 affair_ops.rs:397-399 一致。

### 不合理

1. **「载荷仅 affairId+变更类别」注释口径不准**（本次 diff 恰好改到这两处注释却保留了错误描述）：
   `bridge-dispatcher.ts:168` 与 `PluginIframeHost.vue:206` 均称事件载荷「仅/只含 affairId 与变更类别」，
   实际内核载荷还含 opHash/status（submitted）与 accepted/drained（replicated）（affair_ops.rs:495-500、
   affairsync.rs:113-118；SDK 类型 `AffairChangeEvent` index.ts:708-718 亦如实列出）。无安全实质（均为哈希/计数），
   但注释误导后续评审者——本次测试数据与指南 §5.1 都已按真实载荷书写，唯独这两处注释没跟上。
2. **指南「创建事务须 affairs:write」遗漏 identity:sign 依赖**：`sdk.affairs.create` 是桥 client 侧组合，
   内部两次 `identity.sign`（client.ts:640,649），dispatcher 对 `identity.sign` 强制 `identity:sign` 权限
   （使用时询问，`bridge-dispatcher.ts:71`）。只有 affairs:write 而未授权 identity:sign 的插件，create 会在签名步被拒。
   指南 §5.1 只写「创建事务（affairs:write）」（SDK index.ts:995 的 JSDoc 同样只写 affairs:write，文档与 SDK 注释一致遗漏），
   开发者按指南只声明 affairs:write 会踩坑。
3. **指南 submitOp 示例返回值不完整**：`const { opHash, status } = await sdk.affairs!.submitOp(signedOp)`，
   实际返回 `{ affairId, opHash, status }`（client.ts:660、index.ts:1009）。子集解构可运行，属不完整而非错误，
   但「逐字核对」口径下应补 affairId 或在文中说明可省略。

### 建议

1. **补「读写位分离」反例测试**：现反例是「零权限收不到」，未钉「仅 affairs:write 无 affairs:read → 不收事件」
   （§7.2 读写位分离口径，`CALL_PERMISSIONS` 中 readLog 等也只认 affairs:read）。一行 mockGranted(['affairs:write']) 即可。
2. **community-affairs §7.2 需更新（只指出，未改）**：`wiki/architecture/community-affairs.md:178-179` 的
   「未落地项」仍列「创建事务内嵌 UI 流、订阅变更事件」——create（SDK 组合承载）与订阅变更事件（本次门控转发）
   均已落地；§7.2 sdk.affairs 接口表（:170）未列 create / publicProfile / onChange，权限表注（:176-179）也未记录
   onChange → affairs:read 的归属拍板。建议下一波文档任务一并回写。
3. **视图裁剪维度留痕**：事件门控不区分 view type（message-card 视图插件若授了 affairs:read 也会收 onChange）。
   onChange 属读面能力，与 dispatcher 第二重过滤「message-card 仅只读」口径不冲突，且与既有全部事件门控同模式，
   可接受；如后续要严格化，宜对所有事件统一加 view 裁剪而非单独改 affairs。
4. **提交范围提醒（给主账号）**：当前工作区混有非 A54 范围改动（`docs/protocol/plugins/plugin-dist.md`、
   `plugins/package.json`、`plugins/scripts/build-plugin-package.mjs`、未跟踪目录 `packages/spark-plugin-cli/`），
   提交时应与 A54 的四个文件分批，避免评审边界混淆。

## 建议修复方案

1. 注释口径修正（两处，各改半行）：
   - `bridge-dispatcher.ts:168`：「事件载荷仅 affairId+变更类别」→「事件载荷仅 affairId+变更类别+opHash/status
     或 accepted/drained 计数（无事务内容）」；
   - `PluginIframeHost.vue:206`：同步改法。
2. 指南 §5.1 创建段补一句：「create 内部经两次 identity.sign 完成插件域身份签名，故除 affairs:write 外还须
   identity:sign（使用时询问）权限」；可同时回写 `index.ts:995` 的 create JSDoc（同源遗漏）。
3. 指南 submitOp 示例补 affairId：`const { affairId: aId, opHash, status } = ...` 或加注「返回还含 affairId」。
4. 测试补一条反例：`mockGranted(['affairs:write'])` 挂独立插件 → fire AffairChanged → 断言不推
   （复用现有「重挂独立插件」骨架）。
5. §7.2 回写单列任务处理：接口表 sdk.affairs 行补 create/publicProfile/onChange，删「未落地项」中已落地两条，
   权限表注补「onChange 订阅归 affairs:read」。
