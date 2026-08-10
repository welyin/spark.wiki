# 个人数据同步——分期、迁移与插件 API

> 关联：核心设计见 [personal-data-sync](personal-data-sync)；消息窗口见 [personal-data-sync-windows](personal-data-sync-windows)。[组织数据同步](org-data-sync)、[插件数据 API](../plugins/plugin-data-api)。
> 实施状态：P1–P5 已完成并联调通过；P6 personal scope 已落地（2026-08-10，见 §4.6）。

## 1. 与现有机制的关系

| 现有机制 | 去向 |
| --- | --- |
| `contact-sync` / `conv-sync` / `profile-sync`（自设备方向） | **废弃**，由 pdsync 统一承载 |
| `profile-sync`（朋友互推方向） | **保留**——朋友间资料推送是社交协议，不属于个人域 |
| `device-sync` | 废弃，设备清单并入 pdsync |
| org-pull / org-share | **保留**，但自设备候选逻辑可简化 |
| `ct:sync-meta` 整域版本号 | 废弃 |
| 自设备保活（`maintain_self_device_link`） | 保留并简化：断→连跳变时改发 `pdsync-hello` |

### 1.1 收尾（灰度清理）决策

P1–P5 全部落地后，旧通道按"**能力探测驱动**"清理：

- **出站简化**：`send_self_snapshots` 只发 `pdsync-hello`；
- **能力探测**：保活维护"对端是否支持 pdsync"标记。收到对端回发的 `pdsync-need`/`pdsync-data` 即置为 `支持`；若某自设备从未回应 pdsync（旧版本），回退为其发旧快照；
- **入站保留旧 kind 处理**：`pdsync-*` 与旧快照入站分支**全部保留**——跨版本安全：旧设备发来的旧信封仍可正常合入。清理只针对**出站主动推送**，入站兼容不动。

## 2. 分期计划

| 阶段 | 内容 |
| --- | --- |
| P1 | 存储层：`pmeta:` 元数据 + `put_personal` / `apply_personal_remote`；联系人四域 + 设备清单迁入，废弃 contact-sync / device-sync |
| P2 | 个人资料 `profile:self` + 会话元数据 `msg:conv` 迁入 pdsync；废弃 conv-sync / profile-sync（自设备方向） |
| P3 | pdsync 三信封协议 + 摘要反熵（category 注册表 / hello 折叠 / need→data 增量 / 灰度回退）；保活改发 hello |
| P4 | 消息窗口同步（append-only + 撤回传播 + byid 索引重建），含 `msg:item:*` 和 `msg:app:*` |
| P5 | 组织数据迁入 pdsync：记录型逐条 `put_personal` 同步；集合型（tags/tree）整域单记录同步；org-pull 自设备候选简化 |
| P6 | 插件数据声明式 API：`declareCollection`（scope/accounts/devices/merge）+ `save`/`delete` 统一入口 + 内建 blob（内容哈希寻址）。**personal scope 已落地（2026-08-10）**，org 轴随 orgsync O2 启用 |

每阶段保持新旧通道**并存一个版本**，对端不支持 pdsync 时回退旧信封，灰度完成后移除旧通道。

## 3. 已定决策

- ~~窗口参数是否每设备可配~~ → **可配**，设置页提供选项，握手经 `msgWindow` 声明；
- ~~附件本体如何同步~~ → **按设备策略**：PC `eager` 全量拉取，手机 `lazy` 点击时才下载；
- ~~tombstone 保留期~~ → **已被删除日志取代**：墓碑 pmeta **永久保留**（防复活）；清理对象是删除日志条目，规则为"全员确认"严格 GC。无 90 天过期语义；
- ~~大组织记录是否流式化~~ → **P5 只做按条分批**；`pdsync-data` 预留分片字段但不实现，待实际出现超 dm 信封体积上限的单条组织记录时再补充。

## 4. 插件数据的声明式存储与同步（P6 定稿）

> 动机：插件数据的两个天然维度（个人/组织 × PC/手机）基本决定其同步策略，
> 但让插件作者逐条理解两条同步通道是不可接受的。P6 将存储与同步封装为
> 声明式 API——**插件只声明一次数据集策略，之后只关心数据本身**。
> 面向插件开发者的接口权威说明见 [插件数据 API](../plugins/plugin-data-api)。

### 4.1 模型：策略是声明，不是调用参数

```ts
declareCollection({
  name: "ai-chat:conversations",
  scope: "sync",              // sync（缺省）/ local
  devices: "all",             // all（缺省）/ pc-backup / pc-only / mobile-only
  merge: "lww-record",        // lww-record / append-only / whole
  version: "1.0.0",           // 集合代际标签
});
save(collection, key, value);      // 版本化/墓碑/删除日志/触发全自动
del(collection, key);
const hash = saveBlob(bytes);      // 大文件内建处理
readBlob(hash);
```

同步参数不进 `save` 的原因：同一份数据的两个写入点传了不同策略，收敛即损坏——策略必须跟着数据集走，不能跟着调用点走。

### 4.2 策略轴定义

- **scope**：`sync`（缺省）/ `local`——插件只表达同步/不同步；同步语义由**内核按运行空间处理**，插件不感知；
- **accounts**（org scope 专有；personal scope 隐含=自有账号）——驻留到哪些账号（详见 [组织数据同步](org-data-sync) §3）：
  - `data-accounts`（缺省）——**仅数据账号**全量驻留；
  - `all-members`——组织内**所有成员账号**全量驻留，须显式声明；
- **devices**（两个 scope 通用）——约束每个持有账号内部驻留到哪类设备：
  - `all`（缺省）——所有设备全副本；
  - `pc-backup`——PC eager 全量拉取做备份点，手机 lazy 按需取；
  - `pc-only`——只驻留 PC 类设备；
  - `mobile-only`——只驻留手机类设备；
  - **驻留 ≠ 访问**：未驻留的设备经查询通道临时取；
- **merge**：`lww-record`（默认）/ `append-only` / `whole`。三档封顶，不开放自定义合并函数。

### 4.3 大文件：内建 blob，全局单策略

- `saveBlob(bytes) → hash`：内容哈希寻址，记录中以 `{hash, name, size, mime}` 引用；
- **全内核唯一一套 blob 同步策略**，插件不可配：PC eager 全量拉取（备份点），手机 lazy 点击下载；无持有设备在线时返回"暂不可用"；
- blob 的驻留跟随所属集合的 devices 轴；
- 附件消息设计即本策略的既有实例，P6 将其泛化为公共能力。

### 4.4 声明的生命周期

- **声明先行**：集合声明作为系统类记录经 pdsync 同步——对端合入数据前必须已知其策略；
- **代际内不可变更，升级 = 同名新代际**：同 name 同 version 策略冻结；改策略时以新版本号重新声明，框架按 `name@v{version}` 管理独立命名空间；迁移期插件显式读旧代际自行搬运，迁移完成 `dropVersion` 清理旧代际——详见 [插件数据 API](../plugins/plugin-data-api) §6；
- **撤回**：插件卸载时集合声明与数据的清理策略随插件生命周期设计定。

### 4.5 与架构收敛的关系

```
插件/功能代码：declareCollection（一次）+ save/del/saveBlob
    ↓
存储中间件：put/delete 自动版本化、墓碑、删除日志
    ↓
category 注册表：按声明查 merge 规则与事件
    ↓
pdsync（personal 账号内 / org 账号间复制组）：通道对插件不可见
```

存量 category 逐项改写为注册表声明项，行为不变、路径统一；新增一类数据 = 注册一行声明。org scope 的复制组划分与权限钩子见 [组织数据同步](org-data-sync)。

### 4.6 P6 personal scope 实施记录（2026-08-10，已落地）

三笔提交（`d51e4c5` / `40db8fb` / `7e4ca1f`），核心测试全绿：

- **声明注册表**（`core/src/plugindata/`）：五轴声明（scope/devices/merge/version
  代际/name 校验）、代际内不可变更、`name@v{version}` 独立命名空间、缺省解析
  最新代际（按声明时间）、`dropVersion` 整代际清理；12 单测；
- **键前缀编码同步意图**：`pdecl:`（声明先行）/`pdoc:`（sync 数据）入 pdsync
  category，反熵/墓碑/删除日志/入站白名单自动获得；`ldoc:`（local）不在任何
  category，永不离开本机；`managed()` 保持纯静态；
- **驻留裁剪**：hello 携带 `deviceClass`，发送侧按声明 devices 轴过滤 pdoc
  记录（pc-only 不上手机），接入 hello 推送/need 响应/Equal 墓碑补推三路径；
- **内建 blob**：SHA-256 内容寻址；`pdsync-attachment-req/resp` 信封按需拉取
  （240KiB 分块 base64 追加拼接，收齐尺寸+哈希双校验提升）；触发三路径——
  data 合入热切（PC eager）/ hello 调和（PC 扫引用 ∪ want）/ readBlob 未命中
  置 want（lazy）；GC 两段式宽限（无引用首见标记 → 7 天回收，重引用清标记），
  挂 PC 侧 hello 调和；7 单测；
- **变更通知**：`P2pEvent::PluginDataChanged`（合入 pdoc/pdecl 时按集合聚合，
  本地写不触发）；QuickJS 经插件路由任务投递 `spark.data.onChange`，iframe
  经 PluginIframeHost 桥 pushEvent + SDK `data.onChange` 封装；
- **双通路 API**：QuickJS host capability `data.*`（prelude `spark.data.*`）+
  iframe 桥全链（SDK 类型 → dispatcher 权限 → Tauri 八命令 → 内核门面
  `data_ops`，跨插件访问归属校验）；
- **未做（尾巴）**：sdk.docs 旧 API → declareCollection 迁移 + Stage 2 注册表
  收敛（推迟到 O2 一并：org 轴落地时注册表扩 accounts/confidentiality 后
  一次迁移到位）。
