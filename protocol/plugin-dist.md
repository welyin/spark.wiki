# 插件分发规格（仓库锚定安装 + 镜像中转）

> 来源：设计文档 [插件体系·分发与信任](../design/plugin_system) 的协议化落地。
> 本文档为字节级权威：插件 id 语法、仓库声明文件（spark-plugin.json）字段、
> 验证算法、镜像展开顺序、安装包清单校验与错误码，实现必须逐条对齐。
> 广播索引（plugin-announce topic、PoW/TTL、relay 资历制、懒惰核查）见 §8。

## 1. 插件 id（仓库地址）

### 1.1 语法

```
id = host "/" owner "/" repo [ "/" sub-path ]
```

- `host` ∈ { `github.com`, `gitlab.com`, `gitee.com` }，其余一律拒绝；
- `owner` / `repo`：单段，字符集 `[a-z0-9._-]`，长度 1–100；
- `sub-path`：可选，1–8 段，每段字符集 `[a-z0-9._-]`，长度 1–64（monorepo 子目录）；
- 每段不得为 `.` / `..`，不得含 `\`、`%`、空白、查询串与 fragment；
- id 总长度 ≤ 256 字节（UTF-8）。

### 1.2 规范化（parse 必做，比较与缓存键一律用规范化结果）

按序执行：

1. 去首尾空白；剥掉一次 `https://` / `http://` 前缀（大小写不敏感；仅作输入容忍，不参与任何抓取）；
2. 去末尾 `/`（重复执行至无尾斜杠）；`repo` 段去 `.git` 后缀（一次）；
3. 全串转小写（`to_lowercase`）；
4. 按 §1.1 校验，失败即拒。

示例：`HTTPS://GitHub.com/Owner/Repo.git/` → `github.com/owner/repo`。
规范化后等长的两个输入视为同一插件。

## 2. 仓库声明文件 spark-plugin.json（信任锚点）

放置位置：id 指向的目录（仓库根或 sub-path 子目录）下，文件名固定 `spark-plugin.json`；
同内容同时作为 release 资产发布（获取顺序见 §3.2）。

### 2.1 字段定义

| 字段 | 类型 | 必填 | 定义 |
| --- | --- | --- | --- |
| `id` | string | 是 | 插件 id，**规范化后必须等于声明文件所在仓库地址**（§4.1） |
| `name` | string | 是 | 显示名，1–64 字符 |
| `icon` | string | 否 | `data:` base64 图片（≤ 20 KB）或 https URL；空串 = 无图标 |
| `summary` | string | 是 | 简介，1–256 字符 |
| `category` | string | 是 | `"ai-assistant"` \| `"social"` \| `"tool"` \| `"game"` \| `"foundation"`（其余值按 `"tool"` 展示） |
| `requires` | object | 否 | 运行时平台约束。`requires.platforms` 为字符串数组，可选值 `"desktop"` / `"mobile"`；缺省全平台可用。安装时校验，当前平台不在列表中即拒 |
| `version` | string | 是 | 当前发布版本，semver 三段（`x.y.z`，可带预发布后缀与 `+build` 元数据） |
| `releaseAssetPattern` | string | 是 | 包资产命名模板，必须包含一次 `<version>` 占位且以 `.spkg` 结尾；派生规则见 §2.2 |
| `permissions` | string[] | 是 | 声明权限（伞权限字符串集；非法项忽略，可为空数组） |
| `mirrors` | string[] | 否 | 镜像仓库 id 列表（§1.1 语法，host 不限于原 host），≤ 8 条；空/缺省 = 无声明镜像 |
| `sdkVersion` | string | 是 | 构建所用 SDK 协议版本（如 `1.0.0`）；壳层不兼容即拒载 |
| `supportedSpaces` | string[] | 否 | 插件支持的空间类型（`personal` / `org` 子集，非空；其余值即拒）；缺省按 `["org"]` 处理（spaces-and-plugins §4），市场按当前空间过滤展示 |

未知字段忽略（前向兼容）。声明文件整体 ≤ 64 KiB（UTF-8 字节），超限即拒。

### 2.2 由 releaseAssetPattern 派生命名（字节级规则）

设 `pattern = releaseAssetPattern`，`version` 为 §2.1 的 version：

- 包资产名 = `pattern` 中 `<version>` 替换为 `version`；
- 更新清单资产名 = `pattern` 中 `<version>` 替换为 `manifest`，再去掉结尾 `.spkg` 换成 `.json`；
- 签名资产名 = 同上，换成 `.sig`（可选资产，见 §4.3）；
- release tag：无 sub-path 时 `v<version>`；有 sub-path 时 `<sub-path 最后一段>-v<version>`。

例：`spark-plugin-spark-example-<version>.spkg`，version `0.1.0` →
包 `spark-plugin-spark-example-0.1.0.spkg`，清单 `spark-plugin-spark-example-manifest.json`，
签名 `spark-plugin-spark-example-manifest.sig`，tag `v0.1.0`。

## 3. URL 模板与镜像展开

### 3.1 原始源（origin）URL 模板

声明文件（`{dir}` = sub-path 段加 `/` 或空串；`{declAsset}` = 无 sub-path 时
`spark-plugin.json`，有 sub-path 时 `<sub-path 最后一段>-spark-plugin.json`）：

| host | 模板 |
| --- | --- |
| github.com | release 资产（latest 指针）：`https://github.com/{owner}/{repo}/releases/latest/download/{declAsset}`；raw：`https://raw.githubusercontent.com/{owner}/{repo}/HEAD/{dir}spark-plugin.json` |
| gitlab.com | release 资产：`https://gitlab.com/{owner}/{repo}/-/releases/permalink/latest/downloads/{declAsset}`；raw：`https://gitlab.com/{owner}/{repo}/-/raw/{branch}/{dir}spark-plugin.json`（`{branch}` 依次试 `main`、`master`） |
| gitee.com | release 资产：`https://gitee.com/{owner}/{repo}/releases/latest/download/{declAsset}`；raw：`https://gitee.com/{owner}/{repo}/raw/{branch}/{dir}spark-plugin.json`（同上） |

release 资产（`{tag}` 见 §2.2，`{asset}` 为派生资产名）：

| host | 模板 |
| --- | --- |
| github.com | `https://github.com/{owner}/{repo}/releases/download/{tag}/{asset}` |
| gitlab.com | `https://gitlab.com/{owner}/{repo}/-/releases/{tag}/downloads/{asset}` |
| gitee.com | `https://gitee.com/{owner}/{repo}/releases/download/{tag}/{asset}` |

### 3.2 获取顺序（任一文件）

1. 声明文件**优先以 release 资产（latest 指针）取**（KB 级，与发布内容原子一致）；
   取不到再按同顺序试 raw 形式；
2. 源顺序：**origin 直连 → 声明文件 `mirrors[]` 按列表序 → 内置公共镜像回退**。
   `mirrors[]` 条目只取 host/owner/repo 三段，sub-path 沿用原 id。
   注意：`mirrors[]` 本身来自声明文件，故首轮取声明文件时只有 origin + 内置公共镜像
   两族源；拿到声明文件后，其 `mirrors[]` 才加入后续文件（清单/包）的源列表；
3. `http://` 一律拒绝；所有抓取仅 https（系统信任库），连接超时 5 s、整体超时 30 s。
   重定向拒绝 https→http 降级（最多 5 跳，响应最终 URL 再校验一次 scheme）；
   响应体有界读取（Content-Length 超限即断、流式截断兜底；声明文件 > 64 KiB 即拒）；
4. 远程获取的更新清单中，包资产 `url` 仅允许 https；`file://` 仅属内置目录
   本地 bundle 链路，远程清单指向本地文件一律拒绝。

### 3.3 内置公共镜像（仅 github.com origin 适用；不可信，仅作通路）

对任一 origin URL `U`（raw 或 release 资产），按序追加：

1. `https://mirror.ghproxy.com/{U}`
2. `https://gh-proxy.com/{U}`
3. jsDelivr（仅已知 tag 的仓库文件）：`https://cdn.jsdelivr.net/gh/{owner}/{repo}@{tag}/{dir}<文件>`。
   首波实现暂不消费（清单/包为 release 资产，jsDelivr 不承载），为后续按 tag 固定
   声明文件交叉比对预留。

镜像列表为协议常量，实现可按可达性追加实例，但不得置于 origin 之前。

### 3.4 双源交叉规则

- 声明文件与「无签名的更新清单」**必须双源交叉**：按 §3.2 顺序取到第一份后，
  继续从**与该源不同族**（origin / 声明镜像 / 内置公共镜像互为异族）的源取第二份；
  两份字节不一致 → 拒绝（`E_DECL_CROSS_MISMATCH`）；
- 仅一族源可达时允许单源降级继续（记 `source=single`），但声明文件单源降级
  仅当该源为 origin 时允许——声明文件是信任锚，镜像单源不得单独作数；
- 带合法签名的更新清单免交叉（签名层已覆盖，见 §4.3）；
- `.spkg` 包体不交叉：sha256 逐字节校验（§5）已覆盖，镜像最坏导致「下不到」。

## 4. 验证算法

### 4.1 id 一致性（展示/安装前必过）

1. 规范化输入 id（§1.2），失败 → `E_ID_INVALID`；
2. 按 §3.2/§3.4 取声明文件；
3. 解析并校验字段与大小限制（§2.1），失败 → `E_DECL_INVALID`；
4. `normalize(declaration.id) == normalize(输入 id)`，不等 → `E_DECL_ID_MISMATCH`。

包内 manifest（.spkg 内 manifest.json）自证**不作数**，不得替代上述任一步。

### 4.2 安装流程（installFromRepo）

1. id 一致性校验（§4.1）通过，得声明文件 `D`；
2. 由 `D.version` + `D.releaseAssetPattern` 派生 tag 与三资产名（§2.2）；
3. 按 §3.2 取更新清单资产：
   - 同时存在签名资产：取 `.sig`，验签（Ed25519 detached，信任公钥沿用现有市场
     信任链配置），失败 → `E_MANIFEST_SIG`；通过 → `trust = "signed"`；
   - 签名资产不存在（404）：按 §3.4 双源交叉取清单 → `trust = "repo-anchored"`；
4. 校验清单：`pluginId == 规范化 id`（不等 → `E_MANIFEST_ID_MISMATCH`）、
   `version == D.version`（不等 → `E_MANIFEST_VERSION_MISMATCH`）；
5. 定位 `kind == "package"` 资产，下载 `.spkg`，逐字节校验 sha256 与 size（§5）；
6. 落安装状态：`grantedPermissions = 基础权限 ∪ (声明 ∩ 高级权限)`，
   `trust` 按第 3 步标记持久化。

### 4.3 签名层（可选增强）

签名为**可选**：有 `.sig` 必验（验不过即拒），无 `.sig` 走纯哈希 + 交叉并标记
`trust = "repo-anchored"`。签名验证算法、公钥配置（内置默认 +
`SPARK_PLUGIN_UPDATE_PUBLIC_KEY_PEM` 环境覆盖）与现有市场信任链完全一致。

### 4.4 声明文件缓存

- 键：`plugin:repo:<规范化 id>`；值：JSON `{ "fetchedAt": <ms>, "text": <声明文件原文> }`；
- 内存 TTL **10 分钟**；sled 持久化副本无 TTL（离线可用），
  内存未命中时读 sled 回填内存；网络取到新副本即双写；
- 缓存内容使用前仍须过 §4.1 第 3–4 步（字段校验与 id 一致性不省）。

## 5. 安装包清单（update-manifest.json）

| 字段 | 类型 | 定义 |
| --- | --- | --- |
| `pluginId` | string | 仓库锚定安装时必须等于规范化 id（§4.2-4） |
| `domain` | string | 插件域身份，约定 `plugin:<规范化 id>` |
| `manifestVersion` | number | 清单格式版本（当前 1；不消费，忽略） |
| `version` | string | 发布版本，必须等于声明文件 version |
| `releaseTime` | string | ISO8601（不消费，忽略） |
| `permissions` | string[] | 可选；缺省用声明文件 permissions |
| `assets[]` | object[] | `{ kind, fileName, url, sha256, size }`；`kind == "package"` 为包资产 |

校验：包资产下载后整文件 sha256（hex 小写）必须等于 `assets[].sha256`，
文件字节数必须等于 `size`；不等即拒，不留残留状态（不落 installed、不留包文件）。
`fileName` 必须是单段文件名（拒绝 `/`、`\`、绝对路径、`.`/`..` 段与盘符），
落盘路径恒为 `<packages_root>/<id>/packages/<fileName>`，防任意路径写盘与
跨插件覆盖。

## 6. 错误码

与现有市场错误风格一致（英文短句 + 冒号详情），仓库锚定链路统一 `Repo plugin` 前缀：

| 码 | 错误字符串模板 |
| --- | --- |
| `E_ID_INVALID` | `Repo plugin id invalid: {input}` |
| `E_DECL_FETCH` | `Repo plugin declaration fetch failed: {id}` |
| `E_DECL_INVALID` | `Repo plugin declaration invalid: {id}: {reason}` |
| `E_DECL_ID_MISMATCH` | `Repo plugin declaration id mismatch: expected {id}, got {declared}` |
| `E_DECL_CROSS_MISMATCH` | `Repo plugin declaration cross-check mismatch: {id}` |
| `E_MANIFEST_FETCH` | `Repo plugin manifest fetch failed: {id}` |
| `E_MANIFEST_INVALID` | `Repo plugin manifest invalid: {id}: {reason}` |
| `E_MANIFEST_CROSS_MISMATCH` | `Repo plugin manifest cross-check mismatch: {id}` |
| `E_MANIFEST_SIG` | `Repo plugin manifest signature verification failed: {id}` |
| `E_MANIFEST_ID_MISMATCH` | `Repo plugin manifest id mismatch: expected {id}, got {actual}` |
| `E_MANIFEST_VERSION_MISMATCH` | `Repo plugin manifest version mismatch: expected {declared}, got {actual}` |
| `E_PACKAGE_HASH` | 沿用现有：`Plugin package sha256 mismatch for {id}` / `Plugin package size mismatch for {id}` |

## 7. 波次 2 接口预留（广播索引）

广播索引已落地（§8，`/spark/plugin-announce/1.0.0` topic）。索引条目只携带 id 与
展示摘要，**验证锚仍是本规格**：消费侧对每条索引执行 §4.1（可直接复用 §4.4 缓存），
通过后才进入市场视图。安装入口复用 §4.2，索引层不得绕过。

## 8. 广播索引（plugin-announce topic）

> 设计依据：[插件体系·分发与信任](../design/plugin_system)「市场 = 广播索引」与
> 「垃圾洪泛防线（五层）」。本章为字节级权威：声明消息结构、规范序列化、PoW、
> TTL、relay 资历制、逐 peer 限流、本地索引与懒惰核查，实现必须逐条对齐。
>
> 索引是提示层，不可信也不需要可信：任何字段（名称/图标/简介/版本/releaseUrl）
> 都不得在展示或安装前被当作事实，消费侧以 §4.1 仓库锚定核查为准（§8.8）。

### 8.1 topic 与消息总大小

- gossipsub topic：**`/spark/plugin-announce/1.0.0`**（独立 topic，与 spark-overlay /
  spark-sync 并列；节点启动即订阅，永不退订）；
- 消息体为单段紧凑 JSON（UTF-8，无长度前缀，即 gossipsub message data）；
- **消息总大小上限 48 KiB**（49 152 字节，按 UTF-8 字节数计），超限即拒。
  依据：icon data:base64 上限（§8.2）约 27 308 字符 + 其余字段上限合计约 2 KB +
  签名/PoW/键名开销，48 KiB 留约一倍余量；同时低于 gossipsub 默认传输上限（64 KiB）。

### 8.2 声明消息结构

```json
{ "type": "spark-plugin-announce",
  "id": "github.com/owner/repo",
  "name": "待办",
  "icon": "data:image/png;base64,...",
  "summary": "一句话简介",
  "category": "business",
  "version": "0.2.0",
  "releaseUrl": "https://github.com/owner/repo/releases/tag/v0.2.0",
  "timestamp": 1720000000000,
  "ttl": 2592000000,
  "publisher": "<rootId，64 位小写 hex>",
  "pubKey": "<base64，ed25519 公钥原始 32 字节>",
  "pow": { "bits": 20, "nonce": 1234567 },
  "signature": "<base64，ed25519 签名 64 字节>" }
```

| 字段 | 类型 | 定义 |
| --- | --- | --- |
| `type` | string | 固定 `spark-plugin-announce`，否则按结构非法 |
| `id` | string | 插件 id，**必须符合 §1.1 语法**（实现按 §1.2 规范化后比较/索引；消息中的 id 必须已是规范化线形，含大写/scheme/尾斜杠/`.git` 尾缀即结构非法） |
| `name` | string | 显示名，1–64 字符（对齐 §2.1） |
| `icon` | string | `data:` base64 图片（≤ 20 KB 二进制，base64 字符数 ≤ 28 672）或 https URL（≤ 512 字符）；空串 = 无图标 |
| `summary` | string | 简介，1–256 字符（对齐 §2.1） |
| `category` | string | `"ai-assistant"` \| `"social"` \| `"tool"` \| `"game"` \| `"foundation"`，其余值结构非法 |
| `version` | string | 插件当前发布版本，1–32 字符，semver 三段（`x.y.z`，可带预发布后缀与 `+build` 元数据） |
| `releaseUrl` | string | release 页面 https URL，≤ 512 字符；空串 = 未提供 |
| `timestamp` | number | 发布时间，Unix 毫秒整数 |
| `ttl` | number | 生存期毫秒数，**本版固定 2592000000（30 天）**，其他值结构非法 |
| `publisher` | string | 发布者 rootId（64 位小写 hex）；必须等于 `sha256hex( pubKey )`（rootId 定义，同 p2p-messages.md §19.1） |
| `pubKey` | string | 发布者根身份 ed25519 公钥原始 32 字节的 base64 |
| `pow` | object | `{ bits, nonce }`：bits 为声明难度（bit 数，整数），nonce 为非负整数（< 2^63） |
| `signature` | string | 发布者根私钥对规范载荷的 ed25519 签名，base64 |

未知字段忽略（前向兼容）。

publisher 签名的语义：**标识发布者身份、绑定消息不可抵赖**，供举报/降权与未来的
web-of-trust 信号使用；它**不**证明发布者对仓库的写权限——信任锚仍是 §4.1 的
仓库声明文件（任何人都可以广播任何 id，核查在 §8.8 收敛）。

### 8.3 规范序列化（签名与 PoW 的输入）

规范载荷 = **固定键序紧凑 JSON**（无空白、键序如下、不含 pow 与 signature）：

```
{"type":...,"id":...,"name":...,"icon":...,"summary":...,"category":...,
 "version":...,"releaseUrl":...,"timestamp":...,"ttl":...,"publisher":...,"pubKey":...}
```

- 字符串原样 JSON 转义；timestamp/ttl 为整数原样；键序与上表逐字节一致
  （同 node-announce 的固定键序紧凑 JSON 口径，p2p-messages.md §5）；
- 签名：`ed25519_sign(规范载荷 UTF-8 字节)`，验签公钥取 `pubKey` 字段；
- 验签前必须满足 `sha256hex(decode_base64(pubKey)) == publisher`，否则按签名非法。

### 8.4 PoW（hashcash）

- 计算：`digest = sha256(规范载荷 UTF-8 字节 || decimal(nonce))`——nonce 以
  **十进制 ASCII**（无前导零）直接拼接在载荷字节之后；发布者从 0 起递增 nonce
  直至 `leading_zero_bits(digest) >= bits`；
- 校验：重新计算上式，前导零 bit 数必须 **≥ max(pow.bits, MIN_POW_BITS)**；
  pow.bits 缺失/非整数/小于 MIN_POW_BITS 即结构非法；
- **MIN_POW_BITS = 20**（本 topic 版本的网络常量）。依据：2^20 ≈ 100 万次 sha256，
  中档手机（JS/WASM 约 0.5–2 M/s）秒级完成，桌面 Rust 实现亚秒级；接收侧校验
  仅需一次哈希，成本可忽略。洪泛者每灌一条须付出一次秒级算力，速率被线性压扁；
- **自适应调整规则**：难度是反垃圾参数而非共识参数——网络洪泛加剧时，客户端
  新版本提高 MIN_POW_BITS（接收方只认 ≥ 新下限的消息），旧客户端消息自然失效；
  发布者可自愿使用更高 bits（接收方按实际哈希校验，报高做低按 PoW 非法拒绝）。
  调整以客户端发布节奏推进，不做在线协商；重大调整可随 topic 版本号演进
  （`/spark/plugin-announce/1.1.0`）；
- **续期必须重算 PoW**：timestamp 变动即改变规范载荷，旧 nonce 不复用。

### 8.5 TTL 与新鲜度

- 声明有效期 = `timestamp + ttl`（30 天）；**已过期**（now > timestamp + ttl）即拒；
- 防重放/远未来：`timestamp` 不得早于 `now - ttl`（与过期等价），不得晚于
  `now + 10 min`（时钟偏差窗口，对齐 node-announce ±10 min 口径）；
- 续期：开发者定期以更新 timestamp 重新广播（重算 PoW 与签名）；死插件不再
  续期，30 天后从各节点索引自然淡出；
- 单 id 只保留 timestamp 最新一条（§8.7）：旧 timestamp 的同 id 声明到达时
  不入索引（但仍要求全部校验通过才不被扣分——否则任何人可用旧声明打击对手
  的中继评分）。

### 8.6 中继防线（转发前校验，廉价优先）

节点收到该 topic 消息后、**转发与入索引前**按序校验，任一失败静默丢弃；
结构/TTL/PoW/签名失败按 gossipsub peer scoring 上报拒绝（Reject，扣传播源
peer 分），**限流失败不上报拒绝**（上报 `Ignore` 不扣分——诚实中继在高频
转发时可能撞限流，扣分误伤诚实中继）：

1. **结构**：JSON 解析、§8.2 字段与长度、消息总大小（§8.1）、id 语法（§1.1）、
   ttl 固定值、pow.bits ≥ MIN_POW_BITS；
2. **逐 peer 限流**：同一传播源 peerId **每小时最多接受 10 条**（滑动窗口，
   内存态，进程重启清零）；超限丢弃（`Ignore`，见上）；限流器容量上限
   1024 个 peer（满时回收过期条目，仍满则整体清空，对齐 p2p-messages.md §19
   限流器口径）；
3. **TTL/新鲜度**：§8.5；
4. **PoW**：§8.4（一次 sha256，廉价）；
5. **签名**：§8.3（pubKey↔publisher 绑定 + ed25519 验签）。

**relay 资历制（greylisting）**：校验通过的消息**一律入本地索引**，但是否继续
转发按传播源 peer 的资历门控——

- 传播源 peer 自当前连接建立起的**连续接入时长 < RELAY_TENURE_MIN** 时，
  **只收不转**（gossipsub 回报 `Ignore`：本地接受、不向 mesh 邻居转发）；
- 接入时长 ≥ RELAY_TENURE_MIN 才回报 `Accept` 获得转发；断连重接资历清零重计；
- **RELAY_TENURE_MIN = 72 小时（3 天）**。依据：诚实开发者首发传播慢几个小时
  至数天可接受（插件发布非时效敏感），spammer 则须为每个 Sybil 身份维持
  3 天连续在线且行为正常才能获得一次转发权，即发即走式洪泛被根除；
- 本机**自发**消息不受资历制约束（发布即转发，flood publish 口径）；资历制只
  门控「替别人转发」；
- 实现注记：rust-libp2p gossipsub `ValidationMode::Strict` 下，消息先入本节点
  处理（入索引），转发由显式上报的 Accept/Ignore 决定，「只收不转」由此实现。

### 8.7 本地索引

- sled 键：`mkt:ann:<规范化 id>`；值为索引条目 JSON：

```json
{ "announce": <§8.2 完整声明消息>,
  "firstSeenAt": 1720000000000,
  "updatedAt": 1720000000000,
  "verified": "pending",
  "verifyError": "",
  "verifiedAt": 0,
  "corrected": { "name": "...", "icon": "...", "summary": "...", "version": "..." } }
```

- `verified` ∈ `pending`（待核查）| `verified`（核查通过）| `failed`（核查失败）；
  `verifyError` 失败原因（`unreachable` / `id-mismatch` / 其他取 §6 错误串）；
  verified 状态随索引持久化；
- `corrected`：核查通过时以仓库声明文件回写的校正展示字段
  （name/icon/summary/version，§8.8）；缺席（pending/failed/未回写）时展示层
  才回落 announce 自报值作占位；**同 id 新声明到达替换条目时重置为缺席**；
- **单 id 只留 timestamp 最新一条**：新声明 timestamp > 现有条目 announce.timestamp
  才替换；替换时 verified 状态重置为 pending（新声明需重新核查）；同 timestamp
  重复到达为空操作（不刷新 updatedAt 之外任何状态，verified/corrected 不重置）；
- **容量上限 10 000 条 + LRU**：插入后总量超限时，按 `updatedAt` 最旧逐出；
  过期条目（§8.5）在插入与列举时惰性清除；
- 10 000 依据：单条索引约 1–2 KB（icon 多为 URL），万条约 10–20 MB 本地存储，
  移动端可承受；生态早期远低于此，LRU 是防洪泛占盘的兜底而非预期路径。

### 8.8 懒惰核查（消费侧验证门槛）

- 仓库侧的拉取核查**不在中继时做**（防中继节点成为请求放大器、防地区可达性
  差异阻断传播）；新声明入索引后，由**本节点后台队列**逐个核查：
  调 §4.1 验证算法（`resolve_repo_plugin`，含 §4.4 缓存）；
- 通过 → `verified = "verified"`，并把仓库声明文件的 name/icon/summary/version
  回写索引条目 `corrected` 字段（展示层以核查结果为准，announce 自报值仅
  corrected 缺席时作占位）；失败 → `verified = "failed"` 并记原因
  （仓库不可达 `unreachable` / 声明 id 不一致 `id-mismatch` / 其他）；
- 终态回写绑定核查时读到的 announce.timestamp：核查期间同 id 新声明到达
  （替换索引条目）则本次结论作废丢弃，防旧结论覆盖新声明；
- **只有 verified 条目进入市场视图**；pending 与 failed 不展示（failed 可随
  同 id 更新声明到达而重试）；核查为尽力而为，仓库暂时不可达的合法插件
  表现为延迟出现而非拒绝（failed(unreachable) 条目每小时低频重扫一次）；
- 核查队列并发 1（逐条）、单条间隔 ≥ 2 s，避免对托管平台与镜像源造成
  请求尖峰；同一 id 的同一 timestamp 条目只核查一次；事件通道 Lagged
  （丢事件）后全量补扫未核查条目。

### 8.9 事件与错误码

- 入站声明入索引 → 内核事件 `PluginAnnounceReceived { id, publisher }`；
- 懒惰核查落终态 → 内核事件 `PluginAnnounceVerified { id, verified, error }`；
- 发布侧（开发者模式）错误串沿用市场风格（英文短句 + 冒号详情），统一
  `Plugin announce` 前缀：

| 场景 | 错误字符串模板 |
| --- | --- |
| id 非法 | `Plugin announce id invalid: {id}` |
| 字段越限 | `Plugin announce field invalid: {field}: {reason}` |
| 身份未解锁 | 沿用内核 `Locked` |
| P2P 未启动 | 沿用 `p2p node not started` |
