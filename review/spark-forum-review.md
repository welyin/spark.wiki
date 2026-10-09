# spark-forum 插件评审

> 2026-10-09 ｜ 对象：code/plugins/spark-forum/（MVP 实现，由 spark-example 演化）｜ 基准：wiki/product/bootstrap-plugins/forum.md v0.2 + decisions.md

实跑复核：38 测试全绿（修复后 44/44）、typecheck 干净、构建通过。

## 结论

通过（无硬伤）；2 个不合理项已按建议即时修复后合入。

## 复用评估兑现度抽查（属实）

直接复用 10/11（未兑现 1 项 = background 回声 Bot，系拍板 MVP 不用后台）；需改造 8/8（权限反转、长度参数化、三层结构、摘要带板块名、forum_* 新集合、默认板块播种、卡片回调、supportedSpaces 收敛 org）；需新增 4/7（未做 3 项均为设计稿明示的后续项，口径诚实）。

## 问题与处置

### 不合理（已修）

1. **supersedesId 抢链缺口**：读侧谱系解析未校验链上 authorRootId 一致性，恶意成员可抢占他人主题头部。已修：回溯/前推遇作者变更即断链独立成谱系 + 正反测试。
2. **治理事件读侧无鉴权**：deriveTopicState 原不校验 operatorRootId，恶意成员可伪造 close 事件篡改全员视图。已修：派生时校验名册管理员集合（空集合 fail-closed），事件留痕不受影响；排序平局加 event.id 二次排序保证跨设备确定性。

### 建议（部分已修）

已修：补 package.json 三件套、服务层拦截已归档板块/已关闭主题。留后续：板块名超长时摘要 200 字符边缘缺口、查询上限静默截断提示、通知台账双轮并发瑕疵、回复验签入口。

## 核验通过要点

签名载荷四元绑定 + 重算后比对验签（篡改/替换作者攻击用例覆盖）、纯文本口径无 XSS 面（无 v-html/innerHTML）、manifest 两处 category=foundation、权限六项与 spark-example 对齐、集合策略与设计 §3 逐条一致。

## 遗留确认

- Vue 组件层无组件测试（延续「只测 model/service」口径）。
- `updateManifestUrl` 锚定 github.com/welyin/spark（随分发仓库锚定迁移再调）。
- publicKey 与 authorRootId 绑定校验缺（域身份目录的前置，与基线同姿态）。
