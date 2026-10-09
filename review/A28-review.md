# A28 评审

> 对象：`code/plugins/spark-git-repo/`（全新 untracked 目录；model.ts / wire.ts / git.ts / service.ts / RepoView.vue / PrCard.vue / pr-card.ts / index.ts / manifest.json / spark-plugin.json / tests×4 / dist）。
> 基准：`wiki/product/bootstrap-plugins/git-repo.md` v0.2、同目录 decisions.md（档一-3、档一-4、档二-5、档二-6、档三-6/7/8）、`code/docs/architecture/affairs/public-topics.md` §4.3。
> 评审方式：只读评审 + 实跑测试（`cd code/app && npx vitest run ../plugins/spark-git-repo`：**4 文件 80 用例全绿**，1.5s）。

## 结论

**通过（带 1 个硬伤建议修复后合入）**。设计符合度高：数据模型、操作集、三条主流程、manifest 均忠实落地 v0.2 与拍板口径；红线无违反（无独立 Git 协议层，镜像只读分发走 sdk.content blob + 议题内签名事务操作，写路径全部经 sdk.affairs + identity.sign）；测试 80 例全绿且覆盖了 CLI 命令线形与签名载荷。硬伤：**pr.merged / pr.closed 缺写权集合校验**（设计 §3.2 与档一-3 明示要求）；另有一处不合理：发布镜像枚举本地**全部** git 对象（含私有/不可达对象）入内容面做种。

## 与设计稿对照偏差表

| 设计稿条目 | 实现 | 判定 |
| --- | --- | --- |
| §3.1 镜像清单=议题内签名事务操作（档二-5） | `git.mirror.manifest` 操作载荷 + 版本号/opHash tie-break（model.ts:518-608） | ✔ 一致 |
| 档三-6 逐 Git 对象散 blob | 原始字节 saveBlob，cid=SHA-256，清单 sha→cid 映射（service.ts:381-422） | ✔ 一致 |
| 档一-4 导入 commit 写入**创世 extra** | 写入首版清单 `importHead` 字段（账本侧落点，service.ts:409） | △ 载体偏差，语义等价且同为签名面，可接受 |
| §3.2 操作集 pr.open/update/comment/review/merged/closed | 全部实现，载荷形状校验 fail-closed（model.ts:715-840、wire.ts:49-100） | ✔ 一致 |
| §3.2 refs parent → 项目议题 | 创世 refs `[{target, rel:'parent'}]`（service.ts:532、wire.ts:41） | ✔ 一致 |
| §3.2 关闭操作「操作者须 ∈ 写权集合，由议题规则校验」 | **未实现**：任何人提交的 merged/closed 均被 derivePrState 采纳为终态 | ✘ 硬伤（见问题 1） |
| §3.4 「已合并」可验证判据 | verifyMergeReceipt 纯函数 + 视图如实标注未同步（model.ts:847、RepoView.vue:198-206） | ✔ 一致（可加强，见建议 8） |
| 档一-3 单维护者回执即生效 + 禁止非快进 + UI 合并锁提示 | FF 纯函数 + CLI merge-base 双判定、合并纪律提示文案（service.ts:668-671、RepoView.vue:246-249）；同版本冲突清单如实标注 | ✔ 一致 |
| 流程二 bundle 附件 saveBlob + pinRoot(`pr:{affairId}`)、关闭后 unpin | service.ts:543、583、709-723 | ✔ 一致 |
| §4 移动端 isomorphic-git（纯 JS） | 自研纯 JS 对象解析，**不经 isomorphic-git**，桌面/移动同码（model.ts 头注） | △ 实现路径偏差：功能等价、零依赖更轻，manifest 描述已同步改「移动端只读」；建议回写设计稿 §4 表 |
| §4 移动端写入口隐藏 + 「在桌面端继续」引导 | `caps.mobileReadonly/desktopWrite` 门控全部写按钮（RepoView.vue:158-163、240-245） | ✔ 一致（档三-2 移动端整插件只读亦满足） |
| §4 git CLI 缺失如实降级 | detectGitCli + 顶部 alert 指引，浏览不受影响（git.ts:27-38、RepoView.vue:46-48） | ✔ 一致 |
| §6 manifest（id/category/权限/window/views） | 逐项一致；权限恰为草案 7 项无多余 | ✔ 一致 |
| 档二-6 平台裁剪线形随分发规格补 | 先行声明 `requires.mobileReadonly:true` + UA 自查降级，spark-plugin.json 注释如实说明壳层 enforcement 未落地 | ✔ 合理先行 |
| §7 MVP-5 库包双产物（档二-3 libraries 字段） | 未见库包构建产物/双产物配置 | ✘ 缺失（可随 A33 工具链一并补，非本次阻塞） |
| §7 后续项（patch-series/interdiff/行内呈现） | 模型留 `patch-series` 类型位，生产侧只做 bundle | ✔ 符合分期 |

## 问题清单

### 硬伤

1. **终态操作无写权集合校验**（设计 §3.2、档一-3 明示「操作者须 ∈ 写权集合，由议题规则校验」）。`derivePrState`（model.ts:810-836）对**任何 actor** 的首个 pr.merged / pr.closed 即置终态；service.ts 把 `readRules` 列入 REQUIRED_AFFAIRS_METHODS（:90）却全文零调用。后果：任何 PR 参与者可伪造 `pr.closed` 直接关闭他人 PR（无任何核验兜底），或伪造 `pr.merged` 把所有关注者 UI 置为「已合并」并触发卡片（虽有 verifyMergeReceipt 事后独立核验可戳破，但状态面已被污染）。MVP 单维护者口径下也应至少校验「回执 actor == 议题规则写权集合成员」。

### 不合理

2. **发布镜像枚举本地全部对象，泄漏面过大**（service.ts:393 → git.ts:78-94 `cat-file --batch-all-objects`）。口径包含不可达对象、stash、维护者私有分支、历次合并残留的 `refs/spark-pr/*` 提交——维护者本地副本是唯一写点，其**私有对象会被逐字节 saveBlob 并「持有即做种」分发给全体关注者**。应改为只枚举发布分支可达集（`git rev-list --objects <branches>` 口径）。附带：每次合并 publishMirror 全量重 saveBlob + 全量重 pinRoot（:417-419），大仓库 O（全量） 调用，慢且产生冗余 pin 操作。
3. **物化工作区无空目录护栏**（git.ts:282-316）：`git init` + `checkout -f` 作用于用户任选目录，若目录非空且文件名冲突，`-f` 会覆盖已有文件。MVP 至少应在 UI 文案明示「请选择空目录」，或物化前探测目录非空即拒绝。

### 建议

4. **git CLI 参数注入纵深防御**（system:exec 高危面）：主路径 args 数组传递、shQuote 正确，整体合格；但——
   - git.ts:200 `readObjectBase64` sh 路径把 `${type} ${sha}` **未加引号**插入 `sh -c`，且上游 `listAllObjects`（:86-93）不像 `listLocalBranches`（:64）那样做 hex 白名单校验（不一致）；PowerShell 路径还把 sha 插进临时文件路径（:208）。来源虽是本机 git 输出（低危），建议统一 hex 过滤 + shQuote；
   - `resolveRef` / `checkoutBranch` / `mergeFfOnly` 等把分支名作裸 arg，未加 `--` 分隔、未校验分支名线形——以 `-` 开头的名字会被 git 解释为选项（option injection，中低危）。建议统一 `assertValidBranchName`（拒 `-` 开头与 git check-ref-format 非法字符）。
5. **验签口径 ✔ 无需修**：操作签名载荷走 SDK `affair-wire.signPayload`（canonical 剔除 sig），与 spark-moments 修复后、spark-affairs 同口径；「actor=插件域身份、不代表个人」的诚实口径在 wire.ts/service.ts/视图三处注释一致。
6. parseTree 注释自称「hashLen 由对象长度推断」但实现固定默认 20 且无推断（model.ts:160）——SHA-256 仓库 tree 会错解；isGitSha 已接受 64-hex，注释与实现不符。MVP 可接受，建议改注释或补推断。
7. diff 视图缺大文本护栏：`diffLines` Myers 复杂度 O((n+m)·D) 且留存全部轨迹（model.ts:293-367），二进制有 looksBinary 挡住，但数十万行的文本文件会卡死视图。建议 diffOf 前加行数/字节阈值，超限如实标注「diff 过大不展开」。
8. verifyMergeReceipt 只核验「回执 commit ∈ 新镜像历史」（符合设计字面），建议加强为同时核验「PR head ∈ resultCommit 历史」——否则维护者可合入无关提交后拿任意新 commit 开回执。
9. updatePr 未像 openPr 那样校验祖先关系（base head ∈ branch 祖先，service.ts:501-504 有而 :559-590 无），坏修订要到维护者合并时才暴露。
10. mergePr 完成后未清理本地 `refs/spark-pr/*` 临时 ref（git.ts:240 建立后无删除），逐次累积且会被问题 2 的全量枚举带进镜像。
11. git.ts:307-315 materializeRepo 的 finally 兜底清理只走 sh 分支，PowerShell 环境下残留 `spark-mirror-tmp-*`。
12. 库包双产物（§7 MVP-5、档二-3）未实现——随 A33 工具链补，不阻塞本次。
13. 测试质量：80 例覆盖面好（模型纯函数全族、CLI 命令线形 mock 钉死、service 全流程含合并回执核验与降级）；缺：伪造 merged/closed 的负面用例（因逻辑本身缺失）、diff 大文件护栏用例。

## 建议修复方案

1. **（硬伤 1）写权集合校验**：`mergePr`/`closePr` 提交前 `sdk.affairs.readRules(projectAffairId)` 取写权集合，校验当前 actor ∈ 集合，不符即拒；`derivePrState` 增加可选 `writeSet` 参数——提供时只采纳集合内 actor 的 merged/closed，集合外操作保留 timeline 并如实标注「非写权集合成员的终态操作，未采纳」。补负面测试：伪造 merged/closed 不改状态。
2. **（不合理 2）可达集枚举**：`listAllObjects` 换 `git rev-list --objects <branch...>`（或 `--objects --all` 限发布分支），只发布可达对象；publishMirror 对 saveBlob 幂等特性利用 cid 去重缓存（本机已 pin 的跳过重复 pinRoot）。
3. **（不合理 3）物化护栏**：物化前经 exec 探测目标目录非空即报错；UI 文案明示空目录要求。
4. **（建议 4）注入面收口**：`listAllObjects` 加 `/^[0-9a-f]{40,64}$/` 过滤；新增 `assertValidBranchName`（拒 `-` 开头、空格、控制符、`..`），resolveRef/checkout/merge/bundle 全线调用；git 参数统一 `--` 分隔；readObjectBase64 的 sha/type 插值改 shQuote。
5. **（建议 6/7/8/9/10/11）**：parseTree 注释改为「MVP 仅 SHA-1 仓库」或补 hashLen 推断；diffOf 加体积阈值；verifyMergeReceipt 增 PR-head 祖先核验；updatePr 复用 openPr 的祖先校验；mergePr 末尾 `update-ref -d refs/spark-pr/*`；materializeRepo finally 补 PowerShell 分支。
6. **文档回写**：git-repo.md §4 表「移动端 isomorphic-git」改为「纯 JS 对象解析（桌面/移动同码）」；档一-4 落点注明「账本侧 importHead」口径。

---
> 评审：2026-10-09。测试实跑：`npx vitest run ../plugins/spark-git-repo`（code/app）→ Test Files 4 passed，Tests 80 passed。
