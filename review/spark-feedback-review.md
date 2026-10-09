# spark-feedback 插件评审

> 2026-10-09 ｜ 对象：code/plugins/spark-feedback/（MVP 实现）｜ 基准：wiki/product/bootstrap-plugins/feedback.md v0.2 + decisions.md

实跑复核：46 测试全绿（修复后 50/50）、typecheck 干净、构建通过。

## 结论

修复一个硬伤后可入库（已修复合入）。

## 问题与处置

### 硬伤（已修）

1. **台账 append-only 与删除互斥**：台账声明 append-only 但 removeLedgerEntry 调 sdk.data.delete，内核 plugindata 对 append-only 集合拒绝删除（AppendOnlyViolation），删除必炸且 pinRoot 解除在 delete 之后永不执行、视图层未捕获；测试 mock 不 enforce 合并规则故全绿掩盖。**修复（主账号拍板）**：台账改 lww-record（台账只是个人侧指针，留痕在事务面子事务），delete 纳入 try 内、视图补 try/catch、测试 mock 改为按声明 merge 规则 enforce；设计稿 §3.2 同步修订为 v0.3。

### 不合理（已修/留痕）

1. 提交身份为插件域身份而非个人身份——平台无个人身份签名面的既定降级（与 affairs/git-repo 同范式），设计稿补注。
2. 公开性确认原仅视图层强制——已加 service.submit 的 confirmedPublic 纵深校验。

### 建议（已修主要项）

extra.feedback 冗余 title、summary trim、spark-plugin.json icon 对齐——已修。测试 mock enforce 合并规则——已修。

## 核验通过要点

create 载荷构造正确（缺省不携带 publish，fail-closed）、pinRoot 草稿期/提交后双根迁移纪律、公开性横幅+独立确认勾选不可绕、权限六项逐项必要无冗余、签名全部走 SDK affair-wire 共享线形无自造。

## 遗留

- `BUILTIN_SPARK_AFFAIR_ID` 占位空串，Spark 自身议题创世后回填（档三-15 内置路生效前提）。
- 公共目录搜索路待 SDK indexer 查询面（档三-15 第二路降级中）。
