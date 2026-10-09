# spark-project 插件评审

> 2026-10-09 ｜ 对象：code/plugins/spark-project/（MVP，自举第一插件/组合件）｜ 基准：wiki/product/bootstrap-plugins/project.md v0.2 + decisions.md

实跑复核：插件 58→69 测试全绿、app 全量 1462/1464 全绿、vue-tsc 干净、CLI lock/verify 实测通过（3 条目）、vendor 与源逐字节一致、dist 自洽扫描通过。

## 结论

无功能性硬伤。组合纪律（档二-3）、publish 双层门控（档二-2 补录）、maintainers 插件域身份口径、因果序+读侧写权过滤（kanban 修复后范式）的执行均为样板。评审后修复 3 项不合理（R1/R2/R3）+ 5 个顺手项后合入。

## 问题与处置

### 不合理（已修）

1. **R1 处置操作绕过内核决议机制**（closeConditions 为空致公示期语义缺失）——**主账号拍板选 (a)**：bug/proposal/通用处置改「动议+决议操作」两步入内核公示期（closeConditions=op-count × project.disposition，内核可判定；PR 维持档一-3 回执即生效）；徽标经 readResolution 真实可达，伪造决议读侧不生效。pubPeriod 死字段变活。
2. **R2 build 脚本缺 dist 收尾**（dist/manifest.json 与 lock 回填漂移）——已串联 copy-plugin-dist 并注明「先 lock 后 build」顺序。
3. **R3 vendor 锁未覆盖寄生 SDK 文件**——lock 增第三条目锚定 plugin-sdk 子树，verify 实测 OK。

### 顺手项（已修）

处置前校验子事务 parent 归属（S1）；createProject 后段失败返回部分成功态（S2）；saveDoc seq 冲突重读重试（S3）；草稿恢复 UI 未接已头注（S4）；通知卡片缺省中性文案（S7）。

## 核验通过要点

affairTypes 四类独占注册（X8，先到先得落空态合规）；publish 双层 fail-closed（视图层+service 层，绕过视图仍被拒）；组合 namespace 纪律（kanban/release-manager 两库件全落 spark-project: 前缀，mock enforce 钉死）；读侧写权过滤+因果序（declaredAt 永不进判定）；无 XSS 面；诚实降级（git-repo 库件缺失时代码视图「未启用」如实呈现）。

## 遗留确认

- **git-repo 库件缺口已当日补齐**（lib.ts + namespace 参数化，commit ec0a6b2），project 侧提升锚定 commit 即可接入代码视图。
- 公开议题的子事务可发现性（子事务不带 publish 位）未见权威口径，留后续拍板。
- PR 处置载荷的合并回执字段待 git-repo 库件接入后回接。
- vendor kanban 副本的台账为旧式 localStorage 主路径（上游已修，提升锚定时自然更新）。
- 两节点实测与真机拖拽属验收阶段事项。
