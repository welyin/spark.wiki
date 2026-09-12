# 备份二维码载荷压缩改造

> 状态：设计定稿（2026-08-13，架构师；经协议守护线形核对 + 方向决策修订——确认三处线形共用 → 独立紧凑结构体路线；p2p 指针式备选方案否决，见附录 A）。
> 关联：`identity 协议规格`（已迁 code 仓库 docs/protocol/foundation/） §5（身份文件存储格式 + 二维码备份载荷）、[密码变更传播](password-change-propagation)（QR-F1/F2/F4 的 pwv 注入链路）、[个人数据同步](../sync/personal-data-sync)（恢复后资料经 profile-sync 找回）。代码现状见 `code/core/src/identity/file.rs`、`code/core/src/kernel/identity/login.rs`。
> 归属：系统设计（备份码载荷字节格式属协议线形边界，本文定稿后需协议守护更新 `identity.md`（已迁 code 仓库 docs/protocol/foundation/） §5/§7 与 [password-change-propagation.md](password-change-propagation) §13.8 QR-F3，见 §8.2）。

## 1. 问题定义与范围

**要解决**：备份二维码载荷体积过大、模块密度过高，手机难以对焦识别。目标是通过载荷级改造缩小体积，可扫性提升。

**不解决（如实标注）**：
- **磁盘 `IdentityFile` 格式不变**。所有已登录设备的 `{rootId}.json` 保持现有 hex + `publicKeyHex` 必填格式，本次零迁移、零风险（理由见 §2）。
- **完整文件备份载荷（`backup_payload`）不变**。它走的是「恢复至同构设备」链路，无 QR 密度约束，保持 `IdentityFile.to_json()` 原样。
- **不引入二维码分块/多码拼装**。那是另一条复杂度更高的工程（重组顺序、断码重扫），本次只做单码载荷瘦身，先看纯压缩能否达标，不达标再议分块。
- **payload 明文结构不变**。`mnemonic/path/version/wordlist/createdAt` 一个不减——这些是身份恢复的实质内容，压缩只作用于外层编码与冗余字段。

## 2. 现状（已验证的代码锚点，2026-08-13 核）

### 2.1 备份码载荷结构

`backup_payload_qr`（`core/src/kernel/identity/login.rs:302`）产出两种形态：
- **P2P 运行时**：顶层 `{v:1, i:<紧凑 IdentityFile JSON>, p:<peerId>, a:[地址], pwv?:{...}}`。`i` 是 `seal_compact_backup`（`file.rs:487`）产出的紧凑 `IdentityFile` JSON 对象。
- **无 P2P**：直接返回紧凑 `IdentityFile` JSON 本身（顶层无 `v/i/p/a/w`，旧版兼容路径，login.rs:345）。

**线形共用（协议守护核对确认）**：`i` 由 `serde_json::to_value(&compact)` 序列化（login.rs:310），`compact` 是 `seal_compact_backup` 返回的 `IdentityFile`。因此**磁盘 `{rootId}.json`、完整备份 `backup_payload`、QR 备份码 `i` 三者共用同一 `IdentityFile` Serialize 派生路径（无分叉）**——任何改动 `IdentityFile` 字段都会同时改三处。这正是 §3 引入独立紧凑结构体（而非改字段）的根因。

当前紧凑 `IdentityFile` 的裁剪规则（`seal_compact_backup` + `backup_payload_qr`）：
- payload 内与文件外层的 `avatar` 一律剔除；
- payload 内的 `gender/region/signature` 剔除；
- 保留 `mnemonic/derivationPath/version/wordlist/createdAt/nickname`；文件外层保留 `nickname`；
- 文件外层保留 `salt/iv/data/authTag/publicKeyHex/rootId/createdAt/updatedAt(0)/kdf/version`（**仍是完整 IdentityFile 结构，字段一个没少，只裁了资料大字段**）。

### 2.2 恢复端链路

`recover_backup`（login.rs:394）：
1. 解包顶层取 `i` → `IdentityFile::from_json`（**`public_key_hex` 必填，无 `#[serde(default)]`，file.rs:96-97**）；
2. `unlock_identity_and_key`（file.rs:248）——**只读 `salt/iv/data/authTag/kdf/version`**，密文解出 `mnemonic+path` 后 `derive_identity_at_path` 重新派生身份；
3. 校验 `identity.id() != file.root_id` 拒绝（login.rs:465）；
4. `IdentityFile{nickname, avatar, ..file}` 结构更新 + `write_identity_file` 落盘（login.rs:479-484）。

**`public_key_hex` 全链路冗余已确认**：解锁不读它；`identity.id()`（`derive.rs:41`）从派生公钥算 sha256；profile.rs:120 只是原样透传重封；file.rs:283/502/530 重封/迁移时原样复制。没有任何一处用文件头的 `publicKeyHex` 做验证/解密/派生。

### 2.3 golden vectors 现状

`code/spec/vectors/identity.json` 已含 `publicKeyBase64/saltBase64/ivBase64/ciphertextBase64/authTagBase64`（rootIdentityChinese/domainIdentities/scryptV2/pbkdf2V1，TS 侧 base64 铺垫已存在），**改造后可直接复用为 v2 紧凑格式的 base64 线形基准**。但**没有备份码/QR 载荷向量的专门条目**——备份码目前只由命令层集成测试 `backup_payload_qr_roundtrip`（commands/identity/tests.rs:151，断言 `<1024B`）覆盖往返，无字节级 golden vector（本次需补，见 §8.1）。

## 3. 改造边界决策

**结论：新增独立的备份码紧凑结构体 `CompactBackupFile`，其 Serialize/Deserialize 完全独立于 `IdentityFile`；磁盘 `IdentityFile` 格式与字段、以及 `backup_payload` 的 Serialize 路径，一律不动。**

**先澄清一处易误判的事实（协议守护已确认）**：磁盘 `{rootId}.json`、完整备份 `backup_payload`、QR 备份码 `i` **三者当前共用同一 `IdentityFile` Serialize 派生路径**。因此**任何「改动 `IdentityFile` 字段」的路线都会同时改三处**——例如直接给 `publicKeyHex` 加 `#[serde(default)]`、或把 `salt/iv` 改 base64，都会波及磁盘与完整备份。**这条路线不可取**（协议守护的核对是对的）。

**但本设计不走「改 `IdentityFile` 字段」路线，而是「新增独立紧凑结构体」**：
- 引入 `struct CompactBackupFile { v, kdf, salt, iv, data, authTag, rootId, nickname?, createdAt, updatedAt }`（不含 publicKey，§5 砍掉可选 pk），自带独立 `Serialize`/`Deserialize`，**与 `IdentityFile` 的结构体和序列化完全解耦**。
- `seal_compact_backup` 改返回 `CompactBackupFile`（而非 `IdentityFile`）；`backup_payload_qr` 的 `i` 用 `CompactBackupFile` 序列化。
- 磁盘 `IdentityFile` 的字段、`#[serde]` 属性、`to_json`/`from_json` 全部原样保留 → **磁盘与完整备份的线形零改动，所有已登录设备无迁移、无风险**。

这样既满足协议守护「不得隐式改磁盘」的约束（磁盘真的没动），又达成备份码瘦身。恢复端是唯一消费新结构体的入口（`recover_backup` 的 v2 分支），中间态完全自洽。

因此：新增**备份码专用紧凑格式**（独立结构体），`i` 不再等于磁盘 `IdentityFile` 的 JSON，而是它的一份压缩表示。恢复端负责压缩表示 → 磁盘 IdentityFile 的转换（补全 `publicKeyHex`、hex 化）。

## 4. 备份码紧凑格式 v2 设计

### 4.1 编码判别：bump 顶层 `v` = 2

现状顶层 `v` 语义是「封装格式版本」，当前 = 1。本次 bump 到 2：

- **`v:1`（旧）**：`i` = 磁盘格式 IdentityFile JSON（hex + publicKeyHex 必填），恢复端走现有 `IdentityFile::from_json`。
- **`v:2`（新）**：`i` = 紧凑格式（见 §4.2），恢复端走新解析函数。

判别用顶层 `v`，**不用字段前缀或值域启发**：
- 值域启发（hex 只含 `[0-9a-f]`，base64 含大写/`+`/`=`）脆弱——data 密文随机字节转 hex 时可能出现字母，启发式易误判；`v` 是显式契约，无歧义。
- 顶层 `v` 已有先例（`v:1` 已用于判断是否有 `p/a`），语义扩展顺滑。

### 4.2 `i` 紧凑格式：独立结构体 `CompactBackupFile`

```
struct CompactBackupFile {
  v: 2,                  // 内层格式版本（与顶层 v 对齐，独立字段便于单测）
  kdf: "scrypt",
  salt: "<b64>",         // 16B
  iv: "<b64>",           // 12B
  data: "<b64>",         // 密文
  authTag: "<b64>",      // 16B
  rootId: "<hex>",       // 64 chars，保留作防篡改校验锚点
  nickname: "..."?,      // 保留（恢复后直接有昵称，体验）
  createdAt: <ms>,       // 保留（profile-sync LWW 时间戳锚点）
  updatedAt: 0,          // 同 seal_compact_backup 语义：资料状态未知
  // 不携带 publicKey（§5 已砍掉可选 pk）：恢复端从助记词派生公钥即可
}
```

**关键**：这是**独立结构体**，不是 `IdentityFile` 的变体或子集。它自带独立 `Serialize`/`Deserialize`，与 `IdentityFile` 的 serde 属性完全无关。因此：
- 磁盘 `IdentityFile` 的 `publicKeyHex`（必填）、`salt/iv/authTag/data`（hex）、`version` 全部**原样保留**；
- 紧凑格式与磁盘格式是两套并行的结构体，互不干扰、互不继承。

**紧凑格式相对磁盘格式的取舍**（只存在于新结构体，不回写磁盘）：
- **删除**：`publicKeyHex`（64 字符 hex）、`version`（内层格式版本由 `v` 承担）。
- **保留**：`kdf`、`salt/iv/data/authTag`（但**编码改为 base64**）、`rootId`、`nickname`、`createdAt`、`updatedAt`。
- **不携带 publicKey**：恢复端从助记词派生（§5 砍掉可选 `pk`）。

### 4.3 hex → base64（仅紧凑结构体，磁盘不动）

对紧凑结构体的 `salt/iv/authTag/data` 四字段：内部存的是字节数组，在**紧凑结构体的 Serialize/Deserialize** 中用 `BASE64.encode`/`decode`（`base64::engine::general_purpose::STANDARD`，`derive.rs:9` 已有同款）。**磁盘 `IdentityFile` 的 hex 编码原样保留**——两个结构体各自维护自己的编码，互不牵连。

**新增编码转换层**，位于 `file.rs`（纯逻辑层，符合分层）：
- 导出：`build_compact_backup(identity, payload, ...)` 直接构造 `CompactBackupFile`（不入 `IdentityFile`）。
- 恢复：`decode_compact_backup` 把 `CompactBackupFile` → 磁盘 `IdentityFile`，补全 `publicKeyHex`（**从派生公钥 hex 化**，`identity.public_key_hex()`）、把 base64 字段回 hex、补 `version:2`。

恢复端重建磁盘文件时**补全 `publicKeyHex`**：新备份码不带它，但落盘文件 `public_key_hex` 必填 → 恢复端用 `identity.public_key_hex()`（从助记词派生）补上。**磁盘格式对外不变，旧版软件仍能读恢复出来的文件。**

### 4.4 `seal_v2` 系列签名：磁盘路径不动，紧凑路径独立

`seal_v2` / `seal_v2_and_key` / `seal_v2_with_key`（file.rs:544/575/613）**签名与实现全部不变**——它们继续接收 `public_key_hex` 与 `root_id` 参数、继续产磁盘 `IdentityFile`（`publicKeyHex` 仍必填落盘）。理由：磁盘/完整备份/改密/重封路径仍需 publicKeyHex 落盘，动它们就是动磁盘线形（协议守护约束）。

`seal_compact_backup`（file.rs:487）则**改走独立紧凑路径**：
- 当前它调用 `seal_v2` 产 `IdentityFile` 再序列化。改为：直接 `build_compact_backup(...)` 构造 `CompactBackupFile`，**不经过 `seal_v2`**。
- 公钥来源：不再从 `file.public_key_hex.clone()` 取（那是磁盘字段），而是**从 `identity` 派生**（`identity.public_key()` / `identity.public_key_hex()`，`derive.rs:32/36`）。`seal_compact_backup` 需新增一个 `identity: &Identity`（或派生值）参数——调用方 `backup_payload_qr`（login.rs:307）当前已持有 `decrypt_payload` 解出的 payload，可在 kernel 层补 `unlock` 得 identity 后传入，或在函数内从 payload 派生。
- `root_id`：紧凑结构体仍需 rootId 作校验锚点，从 `identity.id()` 或 file.root_id 取（两者等价，因 rootId=sha256hex(publicKey)）。

> 依赖：`build_compact_backup` 需要能派生出公钥/rootId。建议 `backup_payload_qr` 把 `decrypt_payload` 升级为 `unlock_identity`（一次 KDF 兼得 payload + identity，见 §2.2 现有 `unlock_identity_and_key`），再传入 `build_compact_backup`。

## 5. `pk`（publicKey）字段：**砍掉**（最终决策建议）

去掉 `publicKeyHex`（hex 64 字符）是确定的（恢复端可从助记词+path 重新派生公钥，校验 rootId 用派生值即可，login.rs:465 的 `identity.id() == rootId` 校验不依赖文件头公钥）。

**最终建议：不保留 `pk`（publicKey base64，32B → 44 字符）**，理由（2026-08-13 决策点定稿前核实）：

1. **当前恢复主流程无消费点**：`recover_backup`（login.rs:455）**必然先 `unlock_identity_and_key` 解密**才能拿助记词+path 派生身份、校验 rootId、写盘——KDF 解密是必经步骤，`pk` 的「不解密先确认身份」钩子在该链路里没有任何实际调用方。
2. **恢复端永远能派生公钥**：`identity.public_key()`（derive.rs:32）从助记词算出，`pk` 是纯冗余；校验锚点是派生 `identity.id()`，与 `pk` 无关。
3. **体积目标优先**：本方案目标就是瘦身，为一个当前零消费者的字段 +44 字符（约 4%）与目标相悖。
4. **可演进回加**：若未来确需「扫码后不解密先确认身份」（确认 UI / 离线去重），可再以协议演进（顶层 `v` 再 bump）加回 `pk`——不留 dead weight 更干净，也不锁死。

> 原「保留」倾向基于「不解密确认身份」的设想，但经核实该设想在当前架构（恢复必解密）下无落地路径，故推翻。此点列入决策点（§10.1）交用户最终拍板，本文默认按「砍掉」推进。

## 6. 兼容策略：版本升级（非双读）

**结论：选「版本升级」——顶层 `v` 1→2 + 独立紧凑结构体，不接受旧版解析新码。不做「双读兼容」。**

两种候选策略对比：

| 策略 | 做法 | 代价/风险 | 是否推荐 |
|---|---|---|---|
| **版本升级**（推荐） | 顶层 `v` 1→2；v1 走 `IdentityFile::from_json`，v2 走 `CompactBackupFile` 解析 | 新码旧读 fail-closed；需恢复端按 v 分派 | ✅ |
| **双读兼容** | `IdentityFile` 的 Deserialize 同时接受 hex/base64 + 字段 `#[serde(default)]` 可选 | **改 `IdentityFile` 字段必改磁盘线形**（三处共用，协议守护约束）；Deserialize 引入 hex/base64 分支 + 可选字段，复杂且削弱磁盘格式严格性；旧码仍需保 hex 分支 | ❌ |

选版本升级的理由：
1. **双读 = 改 `IdentityFile` 字段 = 动磁盘线形**，违反协议守护的三处共用约束；版本升级走独立结构体，磁盘零改动。
2. 版本升级判别**显式无歧义**（顶层 `v`），双读靠值域启发（hex vs base64 值域可能重叠，脆弱）。
3. 新码旧读 fail-closed（明确报「备份数据无效或已损坏」，绝不静默错恢复），比「新码旧读尝试猜测解析」安全得多——猜测失败照样报错，多猜只是增加误恢复风险。

### 兼容性矩阵

| 生成端 | 恢复端 | 行为 |
|---|---|---|
| 新（v2 码） | 新 | 顶层 `v:2` → `CompactBackupFile` 解析，正常恢复 |
| 新（v2 码） | 旧（只懂 v1） | **顶层 `v` 旧版不认识 → 走非 v1 兜底**：旧版 `recover_backup` 把整个 payload_json 当 IdentityFile 解析（login.rs:449 `Ok(_) | Err(_)` 分支），因 `i` 结构不是磁盘 IdentityFile（缺 `publicKeyHex` 等字段）→ 反序列化失败 → 报「备份数据无效或已损坏」。**降级 = 明确失败**，不误恢复。 |
| 旧（v1 码） | 新 | 顶层 `v:1` → 走现有 `IdentityFile::from_json`，正常恢复。向后兼容无条件成立。 |

**关键结论**：新码旧读 = 明确报错（fail-closed，绝不静默错恢复）；旧码新读 = 完全兼容。方向安全。

> **无 P2P 形态的判别机制（2026-08-13 实现核对澄清）**：无 P2P 时 `backup_payload_qr` 返回**纯 compact JSON**（顶层无封装 `v`/`i`，但含 compact 结构体**内层 `v:2` 字段**）。恢复端按顶层 `w.get("v")==Some(2)` 判别的 v2 分支，因内层 `v` 与封装 `v` 数值重合自动命中，`i` 缺省时回退解析整个 payload 为 `CompactBackupFile`（login.rs:452/459）→ 无 P2P 的 compact 码也能正确恢复。命令层 `backup_payload_qr_roundtrip`（`p2p:None`）实测通过验证。
>
> **依赖的巧合（诚实标注，脆弱点）**：无 P2P 恢复依赖「内层 compact `v` == 封装 `v`」数值重合。若未来 compact 内层版本≠封装版本（如 compact v3 而封装仍 v2），无 P2P 码将落空落入 `IdentityFile::from_json` 兜底 → 失败。当前 v2 无此问题；若演进内层版本，须同步调整封装判别或显式给无 P2P 的 compact 加封装 `v` 字段。

## 7. 体积收益量化

以 golden vectors 的 scryptV2 真实密文（`ciphertextHex` 216 字节 hex）为基准测算：

| 改动 | 改动前 | 改动后 | 节省 |
|---|---|---|---|
| 删 `publicKeyHex` | 64 hex + JSON key 约 80 | 0 | **~80** |
| `salt` hex→b64 | 32 | 24 | 8 |
| `iv` hex→b64 | 24 | 16 | 8 |
| `authTag` hex→b64 | 32 | 24 | 8 |
| `data` hex→b64 | 288（216B×4/3） | ~216 | **~72** |
| **小计（无 pk）** | | | **~176 字符** |

> 说明：设计原考虑可选 `pk`（+44 字符），§5 最终建议**砍掉**（无消费点），故不计入收益。

实测参考：QR-F1 注入 pwv 后无头像载荷实测 **1165B**（2026-08-13 验证记录，架构师预算 `<3KB`）。v2 改造后预计降至 **~900B**（砍掉 `pk` 后），较现状再降约 22%。QR 版本与模块密度随内容长度下降，可扫性提升显著。

> 量化前提：`data` 密文长度由 payload 明文决定（`mnemonic + path`），本改造不改 payload 明文，故 data 密文长度不变，仅编码省 1/3。nickname 等资料字段不压缩（避免引入 UTF-8/占比复杂度，收益小）。

## 8. golden vectors 与规格回写清单

### 8.1 golden vectors（协议守护）

现有 `code/spec/vectors/identity.json` 已含 `publicKeyBase64`/`saltBase64`/`ivBase64`/`ciphertextBase64`/`authTagBase64`（rootIdentityChinese/domainIdentities/scryptV2/pbkdf2V1），**可直接复用为 v2 紧凑格式的 base64 线形基准**。需新增：

- **备份码 v2 载荷向量**：固定 mnemonic + password + 固定随机 salt/iv → 固定 `CompactBackupFile` JSON（v2，base64 + 无 publicKeyHex）。落 `identity.json` 新条目 + `code/core/tests/identity_vectors.rs`。
- **新旧互读向量**：
  - v1 码（hex + publicKeyHex）→ 新恢复端还原磁盘 IdentityFile 字节级一致；
  - v2 码 → 重建磁盘 IdentityFile 的 publicKeyHex 补全正确性。
- **编码往返**：`CompactBackupFile` base64 字段与 `IdentityFile` hex 字段同源字节往返一致（可与现有 scryptV2 ciphertextBase64 对照）。

> 协议守护关注点：字节级权威；所有向量确定性（随机值硬编码为常量，沿用现有 vectors 风格）。

### 8.2 规格回写（协议守护）

- **`protocol/identity.md`（已迁 code 仓库 docs/protocol/foundation/） §5**：
  - 「身份文件存储格式」——明确磁盘 `IdentityFile` **不改**（仍 hex + publicKeyHex 必填）；
  - 「二维码备份载荷」——新增 v2 紧凑格式字段集、独立结构体、base64 编码规则、顶层 `v` 1→2 判别、兼容矩阵。
- **`protocol/identity.md`（已迁 code 仓库 docs/protocol/foundation/） §7 验收向量**：新增 §8.1 的三类向量条目说明。
- **[password-change-propagation.md](password-change-propagation) §13.8 QR-F3**：确认 pwv 注入链路（顶层 `pwv` 字段）在 v2 紧凑格式下**不受影响**——pwv 是顶层字段，`i` 内部格式改变不触及它；QR-F1/F4 的 v1 封装语义保持，仅 `i` 内容升级为紧凑格式。

## 9. 实施拆分

按可独立提交/立项拆分，每步标注层级与前置：

- **S1（纯逻辑层）**：`file.rs` 新增 `CompactBackupFile` 结构体（独立 Serialize/Deserialize，base64）+ `build_compact_backup` / `decode_compact_backup` 编码转换层。前置：无。交付：结构体 + 转换函数 + 单元测试（往返 + 损坏输入 fail-closed）。
- **S2（纯逻辑层）**：`seal_compact_backup` 改返回 `CompactBackupFile`（不再走 `seal_v2`，公钥从 identity 派生，见 §4.4）；`login.rs::backup_payload_qr` 改产 `v:2` 紧凑格式；`recover_backup` 增加 `v:2` 分支解析 + 重建磁盘 IdentityFile（补全 publicKeyHex）。前置：S1。
- **S3（协议守护）**：更新 `protocol/identity.md`（已迁 code 仓库 docs/protocol/foundation/） §5（磁盘不动声明 + v2 紧凑格式）+ §7 + [password-change-propagation.md](password-change-propagation) §13.8 QR-F3。前置：S1/S2 定稿。
- **S4（协议守护）**：新增备份码 golden vectors（§8.1 清单），落 `code/spec/vectors/identity.json` + `code/core/tests/identity_vectors.rs`。前置：S3。**协议字节级权威 + golden vectors（协议守护关注）。**
- **S5（命令层/前端收敛点）**：确认 `root_backup_payload_qr`/`root_recover_backup` 契约不变（载荷是 opaque string），前端无改动。前置：S2。
- **S6（测试）**：命令层 `backup_payload_qr_roundtrip` 更新体积断言（<1000B，无 pk），新增新码旧读 fail、旧码新读兼容用例。前置：S2。

## 10. 决策点

1. **是否保留可选 `pk`（publicKey base64）字段**：架构师最终建议**砍掉**（§5：当前恢复主流程必解密，`pk` 无消费点；恢复端永远能派生公钥；体积优先）。交用户最终拍板——若砍掉则体积净收益 176 字符、v2 约 900B；若保留则 -48 字符、约 950B。
2. **`v` 语义**：顶层 `v` 从 1 → 2，是否影响无 P2P 遗留形态的解析（它无 `v`，走非 v1 兜底，不受影响，确认即可）。
3. **兼容策略已定「版本升级」**（§6，因双读必然动磁盘线形），无需再拍，仅记录。

---

## 附录 A：备选方案评估——p2p 指针式备份（否决，不替代自包含）

> 团队提出的方向性思路：二维码只携带寻址信息（peerId + 地址 + 一次性令牌/资源标识），扫码后经 p2p 通道从生成端下载备份数据。本文正文的「自包含压缩」为**已定稿方案**；本附录记录对指针式的评估结论，供未来决策参考。

### A.1 评估结论

**否决指针式作为备份二维码的主方案。维持自包含 hex→base64 压缩（正文方案 A）。** 指针式的致命缺陷在于它**违背备份的核心语义**。

### A.2 致命矛盾：备份语义 = 离线可恢复 vs 指针式 = 源在线

| 维度 | 自包含（正文方案） | p2p 指针式 |
|---|---|---|
| **核心场景「设备丢失后恢复」** | ✅ 扫码在、数据在，一次性完成 | ❌ 源设备永不上线 → 指针永远指向空，**备份失效** |
| **离线恢复** | ✅ 扫描设备离线也能恢复（数据在码里） | ❌ 必须源在线 + 扫设备能连 p2p |
| **中继-only / 无地址设备** | ✅ 不依赖网络面 | ❌ 生成端无直达地址则不可达（需 announce/DHT 兜底，非必然成功） |
| 数据体积 | ~950-1000B（v2 压缩后） | ~100 字符 |
| 协议改动 | 纯编码替换，不加原语 | **新增一次性令牌 + 非朋友拉取原语** |

**核心矛盾（致命）**：备份的首要价值是「源设备不可用时的逃生门」——设备丢失/损坏/重装，正是自包含载荷存在的理由。指针式把恢复依赖建立在「源设备此刻在线可达」上，等于把备份退化成「在线迁移」，丢失了备份防丢失的本质。这个矛盾不是工程复杂度问题，而是**语义错配**，无法通过优化指针式自身解决。

### A.3 协议面评估（协议守护已核，与本文一致）

- **鉴权悖论**：现有拉取原语（feed-blob / pdsync-attachment）的鉴权都建立在「已建立身份关系」（is_friend / 自设备）之上；而**指针式恰好发生在身份关系建立之前**（自包含是先解密拿 seed → 恢复身份 → 才配对成朋友）。因此指针式**无法复用现有拉取原语鉴权**，必须新增「一次性令牌 + 非朋友拉取」协议原语——DM kind + 令牌授权表 + 信封升级，协议面显著扩大。
- **安全降级点**：
  - 自包含 = 口令 scrypt 静态密码学保证（**无网络面授权，口令永不泄露**，安全性不依赖任何在线实体）；
  - 指针式 = 一次性令牌 + 服务端在线时态（令牌须高熵一次性 + 短时效防转发泄露，且服务端须在线）。从「纯本地静态保证」降级为「网络时态 + 令牌生命周期管理」。

### A.4 指针式真正适配的场景（与备份无关）

指针式适合**「多设备在线迁移」**而非「单设备丢失备份」：
- 新设备加入时，有多台已在线设备可下载身份/密钥（e.g. M5 免密配对的投递通道，见 [m4-m5-mobile-plan](m4-m5-mobile-plan) 的 M5b 后续包）；
- 同局域网物理相邻的设备间快速迁移，双方都在线。

但即便在这些场景，指针式也**与自包含互补而非替代**：它解决的是「完整数据（含头像等大字段）在线传递」，自包含解决「最小可恢复子集离线携带」。若未来要做指针式，建议定位为**「自包含压到最小 + 可选 p2p 下载完整数据」的补充能力**，而非替换备份二维码。

### A.5 结论与建议

1. **主方案不变**：维持正文的自包含 hex→base64 压缩（版本升级 + 独立 `CompactBackupFile`）。它是备份语义的正确实现。
2. **指针式不替代**：作为备份主通道否决（致命矛盾 + 鉴权原语缺口 + 安全降级）。
3. **互补通道列为未来项**：若产品后续确有多设备在线迁移诉求，另行立项「p2p 完整数据下载」能力，与自包含并行——但这是独立工程，不在本次载荷压缩范围内，**不阻塞当前 v2 方案的推进**。
4. **实施不受影响**：正文 §9 的 S1-S6 照常推进，执行开发 Agent 可启动。
