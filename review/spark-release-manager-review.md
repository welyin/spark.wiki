# spark-release-manager 插件评审

> 2026-10-09 ｜ 对象：code/plugins/spark-release-manager/（MVP，工作区未提交）｜ 基准：wiki/product/bootstrap-plugins/release-management.md v0.2 + 同目录 decisions.md（档一-2 / 档一-6 / 档二-8 / 档二-11 / 档三-23/24/25/26）

实跑复核：48 测试全绿（`cd app && node node_modules/vitest/vitest.mjs run spark-release-manager`，2 文件 48/48）、vue-tsc typecheck 干净、vite build 通过（dist 三视图 + lib 产物齐全）。

## 结论

无硬伤，3 条不合理修复后可合入。红线核查通过：插件内无任何私钥读取/包签名逻辑（只验不签成立）；发布单 `release_releases` 与事件 `release_events` 均声明 `{syncStrategy:'append-only', governance:true}`，内核 schema 层强制 governance→append-only+存证链（core/src/schema/mod.rs:231-250，降级声明抛错、网络来源声明永不写入），「包哈希随发布单入存证链」真实成立，非注释宣称。拍板口径逐项落实：档一-2 唯一推送源（announcement 侧确认只做手动公告、无自动推卡）、档一-6 本机导入复算、档三-23/24/25/26 全部落位。

## 问题清单

### 硬伤

无。

### 不合理

1. **伪造状态事件可驱动全员版本卡片（事件派生 fail-open）**。`deriveReleaseState`（model.ts:494）折叠事件流不校验操作者是否在发布权集合；成员侧 `notifyNewReleases`（service.ts:898-925）与 ReleaseCard.vue:99 直接据此派生「已发布/已撤回」。发布权校验只在写路径服务层（`canPublishRelease`），改客户端/库形态直调 `sdk.docs.put` 即可写入伪造 `published` 事件 → 全员设备下次打开插件即本地生成版本卡片。与 spark-announcement 已修的「卡片侧撤回派生 fail-open」同类，但此处后果更重（ announcement 只是盖错章，这里是自动推卡片）。依据：decisions.md 档一-2「本插件唯一推送源」前提是事件流可信；spark-announcement-review.md 不合理-1 的修复范式（读 config.publisherRootIds 过滤，配置不可得宁可不标）可直接复用。
2. **资产清单可含多条 kind='package' 资产，第二条及之后永不参与复算比对**。`validateArtifacts`（model.ts:295-326）只要求「至少一条 package」，不查 fileName 重复与 package 唯一性；`compareReleasePackage`（model.ts:411）只 `find` 第一条 package 资产与内核复算值比对；`parseUpdateManifest`（model.ts:366）对缺省 kind 静默回落 `'package'` 放大此面。手工录入路径（无 updateManifest，服务层 `artifacts` 入参支持）下，攻击者（或被诱导的发布者）可登记「第一条真哈希 + 第二条任意哈希」的包资产，核验照过而发布单钉进存证链的第二条哈希从未被验证——「登记值钉进存证链供事后比对」的防伪造语义出现豁口。
3. **高危权限 network:fetch 未使用却声明，且授权层无平台门控**。manifest.json:16/27 与 spark-plugin.json:14 均声明 `network:fetch`，但全插件代码无任何 `sys.fetch` 调用（MVP 核验 = 本机导入复算，档一-6 明确在线抓取非验收要件；设计 §6 草案权限单亦无此项，§7 在线核验排档二-8 后的后续迭代）。内核 permissions.rs:64-95 对 network:fetch 只按「声明+安装授权」授予，无 desktop 限定——移动端安装同样获得该高危授权，与档二-8「桌面限定」字面相悖。`requires.capabilities` 内核本期宽进不强制（market/sideload.rs:82-92），不构成约束。

### 建议

1. **登记幂等键是 check-then-act，竞态/跨设备未同步时可重复登记**（service.ts:402-405 先查后写，id 随机生成）。同（组织，插件，版本）重复登记 → 两个 releaseRef → 双卡片，档一-2 唯一性在竞态下不成立。建议发布单 id 改为确定性派生（如 `rel_${sha256(orgId:pluginId:version)}`），让 append-only 存储层拒重把幂等从「尽力而为」升级为硬约束。
2. **移动端「只做登记」降级未落服务层**。`verifyRelease` 的降级判定是 `!this.sdk.market`（service.ts:529-531），但桥 client.ts:714 恒构造 market 面（权限由 dispatcher 按调用门控），移动端 `sdk.market` 恒真——降级实际只靠视图层 `isMobile` 隐藏入口（ReleaseManagerView.vue:479-480），库形态组合者直调服务层可绕过。服务层报错文案「移动端或桌面限定能力未授权」与桥实际行为亦不符。建议服务层接 platform 上下文或按调用失败如实降级。
3. **「核验通过」语义易被误读为「签名已验」**。MVP 核验证据 = 哈希三方比对 + `sigMaterialDeclared` 布尔；内核 `inspect_local_package`（market/sideload.rs:226）本身不验签（侧载预览明示绕过签名信任链），真实验签在内核市场安装/更新链路（内置目录签名链路）。trustNote（service.ts:134-137）诚实标注且随证据入链，符合档一-6；但列表/详情的「核验通过」标签无此提示，仅时间线详情小字可见。建议状态标签旁常驻提示或改称「哈希核验通过」。
4. **登记向导主路径登记不到签名材料资产**。CI `build-plugin-package.mjs` 的 update-manifest assets 只含 package(+sbom)，`.sig`/`.pub.pem`/checksums 不在其中；向导只有「粘贴 manifest 解析」一条路（视图无手工资产编辑入口，服务层 `artifacts` 入参无 UI 可达），`sigMaterialDeclared` 恒 false。验收①「发布单含全部资产 sha256/size 与验签结果」实跑时需注意此缺口。建议向导补「追加 sig/pubkey/checksums 资产」手工录入区（服务层校验已就位）。
5. **版本上报 trust 为自由字符串**：视图枚举四值，服务层只查非空（service.ts:766-769），任意值可污染分布视图。建议服务层收敛到 `signed/repo-anchored/sideloaded/builtin` 枚举（或原样入库但分布视图归为「其他」，当前 `deriveVersionDistribution` 已是后者，仅服务层校验口径需写明）。
6. **查询上限截断**：releases 1000 / events 2000 / reports 2000 硬上限无分页（service.ts:435/456/788），超量后状态派生与补发基于截断数据。MVP 可接受，建议在视图层标注或后续接分页。

## 建议修复方案

1. 不合理-1：派生侧加操作者过滤——`loadEvents` 后按 `config.publisherRootIds ∪ 名册 admin` 过滤事件再入 `deriveReleaseState`/`notifyNewReleases`/ReleaseCard；配置不可得时宁可不派生（announcement 同范式），详情页保留原始时间线并标注「未过滤」。
2. 不合理-2：`validateArtifacts` 增「fileName 唯一 + kind='package' 恰好一条」；`parseUpdateManifest` 缺省 kind 不回落 package（缺 kind 报错或按扩展名推断且仅 `.spkg` 可推断为 package）；补多 package 资产伪造用例。
3. 不合理-3：MVP 摘除 manifest/spark-plugin.json 的 `network:fetch` 与 `requires.capabilities`（`requires.platforms` 保留）；在线核验迭代落地时按档二-8 重新申请并补桌面限定线形。
4. 建议-1：发布单 id 确定性派生，append-only 拒重即幂等。
5. 建议-2：服务构造接受 platform 参数（库形态由组合者注入），`verifyRelease` 在移动端直接报「只做登记」。

## 遗留确认

- **验收编号口径错位**：decisions.md 档一-6/档二-11 的「验收③/验收④」与设计 §8 列表编号不对应（§8 ③是「用户收到更新」、④是「渠道可追责」，而档二-11「验收④走内置目录链路」指向前者）。实现按决策语义落地无误，建议主账号统一编号以免后续验收扯皮。
- **「插件加载时补发」实为「用户打开插件视图时」**（notifyNewReleases 由 loadData 触发，ReleaseManagerView.vue:579）——未打开过插件的成员不生成卡片，与公告插件同口径，验收按「已装且打开过插件的成员」执行。
- **验签不校验 publicKey 与发布者域身份绑定**（域身份目录前置），identity:sign 被拒时发布单可无签名入链（无「已签名」徽标兜底）——均与插件群同姿态。
- **签名载荷压缩用 FNV-1a 32bit**（model.ts:701，与 forum/kanban 有意同实现）：防抵赖强度由 Ed25519 域签名 + append-only 链兜底，32bit 碰撞面知情接受。
- **manifest `package.updateManifestUrl` 指向 GitHub latest 链**，随仓库锚定分发迁移再调（公告插件同遗留）。
- **档二-11 落点**：插件只提供「当前版本→最新版本」对照视图（`checkMarketUpdates` 内置目录链路原样展示），更新安装本身是内核市场行为——验收④的实机流量观测需在集成验收时做，插件单测覆盖不到。

---

> 勘误（2026-10-09）：decisions.md 档一-6/档二-11 所引「验收③/验收④」与设计 §8 列表编号错位——§8 的 ③ 是「用户收到更新」、④ 是「渠道可追责」，而档二-11「验收④走内置目录链路」实指 §8 ③。实现按决策语义落地无误，decisions.md 编号本次不改，后续验收统一以设计 §8 编号为准。
