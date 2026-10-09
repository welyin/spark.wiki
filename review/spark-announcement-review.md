# spark-announcement 插件评审

> 2026-10-09 ｜ 对象：code/plugins/spark-announcement/（MVP）｜ 基准：wiki/product/bootstrap-plugins/announcement.md v0.2 + decisions.md

实跑复核：35 测试全绿（修复后 42/42）、typecheck 干净、构建通过。

## 结论

1 硬伤修复后合入（已修）。拍板口径逐项一致：公告本体走同步数据、本机生成卡片（无红线违反）、档一-2 只手动公告、发布权 fail-closed、append-only 撤回、限流中止。

## 问题与处置

### 硬伤（已修）

1. **送达幂等台账 localStorage 恒不持久**：沙箱 iframe 为 opaque origin（sandbox="allow-scripts"），localStorage 必抛 SecurityError，iframe 随标签切换销毁重建 → 每次打开插件重发全部历史卡片，验收④实机不成立。**已修**：台账迁 sdk.data scope:'local' 集合（localStorage 仅兜底），补「无 localStorage」用例。**系统性提醒**：localStorage 台账范式在 spark-forum/spark-moments/spark-example 同样存在，已立 A61 统一迁移。

### 不合理（已修）

1. 卡片侧撤回派生 fail-open（任何成员可伪造撤回盖「已撤回」章）——已改为读 config 的 publisherRootIds 过滤，配置不可得宁可不标，详情页权威兜底。
2. 服务层不校验内容长度（视图层单点把关）——已补服务层校验 fail-closed。

### 建议（部分已修）

已修：补发并发 mutex、summary 截断码点安全。留后续：撤回验签 UI 入口、orgId 复核防御、撤回弹窗带标题。

## 遗留确认

- 「插件加载时补发」实为「用户打开插件视图时」——未打开过插件的成员不生成卡片，验收按「已装且打开过插件的成员」口径执行（档二-10 缓解）。
- manifest `package` 字段 GitHub latest 链随仓库锚定分发迁移再调。
- 验签未校验 publicKey 与发布者绑定（域身份目录前置，与插件群同姿态）。
