# A42 评审

> 2026-10-09 ｜ 对象：code 仓 A42「组织管理 + 文件两界面插件化」（P#17 五界面收尾）未提交改动（13 修改文件 + plugins/spark-org-admin/、plugins/spark-files/ 新增 + org-settings-gray.e2e 新增）。基准：wiki/architecture/todo.md A42 行；范式对照 plugins/spark-market（A34）；A34 评审教训（接线覆盖、Error 前缀判定、blob 域隔离纪律）逐条对照。

复核实跑：app vitest 146 文件 1366 全绿（含新增 org-settings-gray e2e 4 项、dispatcher org 域 5 组 22 断言）；app typecheck（vue-tsc）干净；两插件自身测试 25/25（org-store 16 + files-store 9）；两插件 vue-tsc 各自干净；两插件 vite build 复验成功，dist/manifest.json 与源逐字一致，5 件 .spkg（含新增两件）已打入 app/src-tauri/resources/builtin-plugins/。

## 结论

需修复（2 项合并前处理；无阻断性硬伤）。权限位设计、空间门控、灰度接线、域边界、内核最小性、测试质量均核验通过。

## 问题清单

### 不合理

1. **org.listMine 与 runtime.listMineOrganizations 空间门禁口径自相矛盾**（bridge-dispatcher.ts:337 vs :347-361 注释）：老面 `runtime.listMineOrganizations` 在 ORG_SPACE_CALLS 内、personal 空间一律拒绝（理由注「无 org 实参可校验」）；新面 `org.listMine` 同为 org:read 基础位（全插件默认授予）却两空间放行，且 personal 放行有测试钉住。老面门禁由此被架空——任何插件在 personal 空间经 sdk.org.listMine 即可枚举本机全部组织名册（成员 rootId/角色/昵称），正是老面拒绝的场景。产品动因成立（spark-org-admin personal 空间「我的组织」视图，OrgAdminApp.vue:97），但须合并前决议并统一：或同步放开老面并在 ORG_SPACE_CALLS 注释记录决议，或 listMine 收 org 空间、插件 personal 视图改由壳层注入。现状是同一数据两套门禁，后来读者无所适从。
2. **spark-files 核心动作「下载」在沙箱下存疑**（PluginIframeHost.vue:14 `sandbox="allow-scripts"`，无 allow-downloads；FilesApp.vue:213-216 Blob 锚点下载）：Chromium 系对无 allow-downloads 的沙箱 iframe 静默拦截锚点下载，各 WebView 口径不一。插件头注已自声明「待真机验证」，但下载是该插件两个主动作之一，合并前须真机验证通过，或改走壳层代存通路（同 sdk.org.exportData / market.pickSpkg 的壳层对话框先例）。

### 建议

3. SettingsPage 两处接线（mobile/desktop 两模板分支，SettingsPage.vue:165、:311）无测试——org-settings-gray e2e 只覆盖 SpaceSettingsDialog 路径，同 A34 教训 #5 重现；建议补 SettingsPage 分支的灰度切换/回退用例。
4. OrgInfoPanel 保存 logo 不写壳层 org-avatars localStorage 展示缓存（内置版 OrgSettingsPanel.vue:428 写）：插件内视图即时正确，壳层空间列表等处的组织头像要等下次 refreshOrganizations 水合回填（org-membership.ts:33-37）才更新。灰度期可接受，建议记录。
5. 插件版移动端系统回退键不接壳层 overlay-stack（iframe 沙箱无该通路，OrgAdminApp 以自足 media query + 返回栏替代 MobileBackBar）：Android 回退不逐层关闭插件内 section。已声明，建议列入遗留清单正式确认。
6. policy.read/publish 桥面无 orgId 空间门控（OrgPolicyPanel 以当前空间 orgId 调用，但 dispatcher 不强制 == 绑定空间）：既有面非本期改动（policy:write 高级位 + 内核名册服务端校验兜底），借本期 OrgPolicyPanel 接入备注，后续可与 ORG_ID_SCOPED_CALLS 同口径补齐。
7. 工作区混入非 A42 内容：plugins/spark-release-manager/（未跟踪目录）与 plugins/package.json 的 build:release-manager 行，提交时应拆分到对应任务，勿随 A42 合入。

## 已核验通过

- **权限位设计**：org:write 高级位三处对齐（permissions.rs PLUGIN_PERMISSIONS/ADVANCED_PERMISSIONS、dispatcher CALL_PERMISSIONS 22 条逐字映射、apps-store.ts 展示标签）；读面归基础位 org:read 沿用既有口径；exportData 归读位有 market.pickSpkg 先例（壳层代开对话框、用户主动行为）；purgeExecute 写位 + 服务端管理员校验纵深。
- **桥 dispatcher fail-closed**：未知 call 拒绝、grantedPermissions 内核持久化读取失败按空清单、message-card 视图 org 域整域拒绝（有测试）、space 类型校验在权限校验后独立一层。
- **空间门控正确性**：ORG_ID_SCOPED_CALLS 13 调用 + makeNodeCard 带实参，personal 整组拒绝、org 空间强制 orgId === 绑定空间 id；sendInvite 的 input.orgId 提取正确（缺省/非字符串即不等即拒，fail-closed）；空间无关面（create/acceptInvite/resolveAddress/searchKnown/respondInvite/importNodeCard/exportData/无参名片）两空间放行为身份级动作，注释与测试一致。
- **功能对等性（11 组件迁移对照）**：OrgSettingsPanel 五节（info/recover/purge/public/discover）逐面板迁移且判定逻辑同语义（OrgPurgePanel↔PurgeDataPanel 逐行一致：水位 00:00、K 副本充足门禁、导出确认勾；DiscoverOrgsPanel/PublicOrgPanel 等语义）；名册节复刻 InviteMemberDialog 主流程（预录 addMember → 定向 sendInvite 同顺序）；策略节复用既有 sdk.policy 桥面；创建/加入表单语义对齐 CreateOrgDialog/JoinOrgDialog。未迁项均有声明：jsQR 二维码图片解码、空间切换动作（桥无通道，提示手动切换）、org-avatars 缓存（内核 OrgView.avatar 持久化替代）、OrgInviteDrawer/MembershipDialogs 壳层入口（ChatView/通讯录通路并存，不在灰度面）。
- **spark-files 域边界**：元数据 sdk.data 集合 spark-files:files（集合名前缀 == 插件 id 约定；桥按绑定身份注入 boundOrgId/boundSpaceKey，bridge-dispatcher.ts:441-444，个人/组织各走各的域，插件不判断空间）；本体 sdk.content 内容寻址（保存即登记归属 plugin:spark-files 域，守 A34 blob 簿记纪律；unpinRoot 后进 GC 宽限期）；聊天文件消息不互通是域隔离的正确结果而非缺陷；全文件无越域调用、无直连壳层/内核。
- **灰度接线一致性**：三处挂载点（SpaceSettingsDialog、SettingsPage mobile/desktop）同一 tab-id 'org'、同一 BuiltinAppHost 通路、同一回退（close → setBuiltinImpl('org','legacy') 写回持久化）；开关 UI 在 SystemSettingsPanel 与聊天/市场同口径；注册表 builtin-apps.ts 单一事实源、默认 legacy；`:key` 含 space.id，切空间重建实例；SpaceSettingsDialog 原有的 `:key="orgId"` 语义由宿主层保留。
- **内核改动最小性**：permissions.rs 仅 +1 权限位（两数组各一行 + 注释），纯增量、既有安装记录与旧插件零影响；builtin.rs 目录扫描预装无需改动；TS 侧无第二份权限清单需同步（标签面已加）。
- **沙箱纪律**：两插件 iframe 桥同构 spark-market（connectPluginBridge 握手、sdk-host 适配层、无 allow-same-origin）；manifest 权限最小（org-admin：org:read/org:write/policy:read/policy:write；files：storage:read/write，content.* 映射该两位无需新增权限）。
- **测试质量**：新增断言均真约束行为（权限拒/放、参数透传 toHaveBeenCalledWith、越域拒、personal 拒、视图裁剪拒、灰度切换与回退持久化）；A34 的 Error 前缀判定教训本期无对应面（org 后端纯透传不加工错误）。

## 遗留缺口确认

jsQR 图片解码未迁移（认可）；插件内创建/加入后无空间切换（认可，壳层 MembershipDialogs 通路并存）；OrgInviteDrawer 邀请确认留 ChatView（认可，sdk.org.respondInvite 保留 API 完整性）；聊天文件消息与 spark-files 不互通（认可，域隔离结果）；移动端系统回退不接 overlay-stack（建议项 5 待确认）；spark-files 沙箱下载真机验证（问题 2 合并前处理）。
