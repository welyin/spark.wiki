# spark-kanban 插件评审

> 2026-10-09 ｜ 对象：code/plugins/spark-kanban/（MVP）｜ 基准：wiki/product/bootstrap-plugins/kanban.md v0.2 + decisions.md

实跑复核：46 测试全绿（修复后 54/54）、typecheck 干净、构建 + 库包冒烟通过（lib.js 纯导出可 node 直引）。

## 结论

3 硬伤修复后合入（已修）。工程素养高，终态/公示期诚实呈现、绑定聚合、权限最小化均核验通过。

## 问题与处置

### 硬伤（已修）

1. **状态操作排序消费 declaredAt**（违反事务协议 §7.2-4「declaredAt 自报文本永不进入判定」红线，恶意成员可用未来日期伪造永久赢排序）——已修：改因果序（prevOpHash 祖先闭包 + opHash 字典序 tie-break，与内核 ancestor_op_hashes 同构），补伪造不赢排序测试。
2. **读侧不过滤写权集合**（档三-19 fail-closed 只拦诚实客户端，伪造 kanban.status 操作全副本照收）——已修：deriveStatusKeyFromLog 增 writeSet 过滤（空集=全部不算），对齐 spark-git-repo derivePrState 先例，补 model+service 两层伪造测试。
3. **库包形态集合前缀硬编码 spark-kanban:**（内核强制前缀==调用方插件 id，组合后写路径必拒）——已修：KanbanService 增 namespace 参数 + kanbanCollections(ns) 工厂，补组合域声明测试。

### 不合理（已修）

manifest 补 org:sync（与视图层调用一致）；freshCount 计入未 move 新原生卡片（对齐设计 §4）；拖回 triage 只记本地排序不再合成状态操作。顺带修复 bind/unbind 同毫秒 id 随机后缀的测试 flaky（改进程内单调计数）。

### 建议（留后续）

statusKey 判重、listAffairCards O(N) 全日志读（提 SDK backlog：readGenesis/创世摘要出口）、submitStatusOp 双 readLog 合并、绑定键分隔符、多终态列映射、排序冗余简化。

## 遗留确认

- **maintainers 登记口径需跨插件对齐**：状态操作 actor = 插件域身份（非个人 rootId），议题规则 maintainers 须登记插件域身份 id；spark-git-repo 同约定，spark-project 创建议题时必须同口径初始化（已在 decisions 补录）。
- 两节点同步实测与真实壳层拖拽手测留验收阶段。
