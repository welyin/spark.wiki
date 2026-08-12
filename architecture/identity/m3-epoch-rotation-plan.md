# M3 实施方案：device epoch 选择性密钥轮换

> 状态：设计定稿（2026-08-12，决策点已拍板：契约公式修正采分发模式 / G0 即时补发默认、G1 延迟开关待接入 / 自设备 DM 快照本期缓做 / 首次 unlock 初始化 epoch1 / sensitivity 默认 Normal）。
> 契约：[device-revocation-and-recovery-contracts](device-revocation-and-recovery-contracts) §2.3（选择性密钥轮换）。
> 关联：[m1-m2-implementation-plan](m1-m2-implementation-plan)（M2 授权集+断连，本文机制的前置）、[spaces-and-plugins §6.4](../plugins/spaces-and-plugins)（敏感度分类定稿来源）、[personal-data-sync](../sync/personal-data-sync)（pdsync 反熵管道）、[device-trust-and-biometric](device-trust-and-biometric)、org-orgsync §20.6（orgkey-deliver/crypto_box 机械层先例）、[coding-standards](../../review/coding-standards)。

## 1. 问题定义与范围

**要解决**：M2 的撤销只在传输层生效（黑名单拦连接/DM）。M3 把「撤销/改密」提升为**密码学事件**——epoch 递增、身份级数据密钥轮换，使：

- 被撤销设备即使绕过传输层黑名单（不知情设备转发、老版本盲区、未来回归 bug），也因**没有新 epoch 密钥**而解不开新同步数据（纵深防御）；
- 改密作为「用户声明安全事件」的动作，同步轮换数据密钥面；
- 轮换是**选择性的**：只加密新同步的数据，旧数据不重加密、旧 epoch 密钥保留可读（契约「避免全量重加密」）。

**不解决（如实标注，详见 §6）**：

- **持根私钥换新 peerId 重配对**：重配对设备经自动接受成为授权设备，默认会被补发密钥（G0 语义）——此口的硬关闭归 M5（pair_new_device 延迟+否决通道）。M3 提供可选的延迟补发开关（G1，决策点 2）。
- **物理提取**：sled 数据本体、epoch 密钥表均以明文落盘（理由见 §5.2）；持身份文件副本+弱口令者可离线爆破出 seed。物理安全边界同契约 §2.2。
- **改密不轮换 seed**：seed 即身份，改密只重封身份文件口令封装。持「旧口令+旧身份文件副本」者仍可解出 seed。epoch 轮换与之正交，不放大改密的安全叙事（§4 冲突点 C）。
- 跨身份 DM（朋友聊天）加密、自设备 DM 快照通道加密、blob 附件加密——分别属于 E2EE 课题、决策点 3、后续增强。

## 2. 现状（已验证的代码锚点，2026-08-12 核）

- **身份根秘密**：BIP39 seed（`[u8; 64]`），解锁态存 `kernel/mod.rs::UnlockedIdentity.seed`，`lock` 时随 `unlocked` 整体清除（无 zeroize，与 password 同生命周期口径）。落盘形态仅身份文件 payload（scrypt(N=32768,r=8,p=1) + AES-256-GCM，`identity/crypto.rs`、`identity/file.rs`）。
- **改密触发点**：`kernel/identity/profile.rs::Kernel::change_password`（~L37）——验旧口令 → `identity::change_password` 重封（新 salt/iv）→ `set_unlocked` 刷新会话。壳层命令 `root_change_password` 已存在（`commands/identity.rs`），**M3 壳层零改动**。
- **撤销触发点**：`kernel/device_ops.rs::Kernel::revoke_device`（L107）——io_lock 串行化、本机双重保护、`mark_revoked`、FriendRecord heal、PriorityPeerStore 移除、安全日志两条、快照广播、即时断连。
- **设备级密钥材料**：每台设备独立 libp2p Ed25519 keypair（`p2p/identity_store.rs`，`p2p:identity:privateKey`，与根身份无关）。**这是设备级 DH 的支点**：`sync/orgsync/access.rs` 已有 Ed25519↔X25519 转换（`ed_pk_to_x25519`/`ed_sk_to_x25519`）与 crypto_box 机械层（`box_epoch_key`/`unbox_epoch_key`，X25519 DH + H1a 低阶点拒绝 + H1b 域分隔 `sha256(shared‖domain)` 派生 box 密钥 + AES-256-GCM），orgsync 组织集合 epoch 密钥（`AclRecord.epoch` + `orgkey:` 表）即此套机制——**M3 复用同一机械层，零新依赖**（aes-gcm/sha2/curve25519-dalek/rand 均在 Cargo.toml）。
- **pdsync 管道**：category 注册表 `sync/pdsync.rs::CATEGORIES`（13 类；`ldoc:`/`p2p:*` 不同步）；hello body 已携带 `deviceClass` 并经 `pdsync:devclass:{peer}` 持久化（`build_hello` L320 / `parse_device_class` L353）——epoch 宣告同型扩展。data 发送统一出口 `kernel/inbound_dm/pdsync.rs::push_category_data`（hello 的 LocalAhead/Concurrent 与 need 响应共用）；接收入口 `handle_pdsync_data`（L285）：白名单校验 → 逐条分支（msg:conv 合并、device: 撤销粘性、msg:item/msg:app 窗口 append、通用 `apply_personal_remote`）。值现状 = 明文 JSON，`PdsyncRecord{key,value,meta,dseq}`。
- **插件声明模型**：`plugindata/mod.rs::CollectionDeclaration`——`confidentiality`（filtered/encrypted）**仅 org scope**（personal scope 忽略，L121 注释）；personal 数据 `pdoc:{name}@v{ver}:{key}`，声明 `pdecl:` 明文先行。
- **消息**：`msg:item:personal:`/`msg:app:` 明文 `MessageRecord` JSON，走 §6.2 窗口协议，与 pdsync-data 同管道（records 按前缀另行匹配）。
- **安全日志**：`DeviceService::append_security_log`（键 `security:log:{ts}:{kind}:{deviceId}`，本地 append-only，已有 `security_log_list` 读取口）。
- **锁定态**：`Kernel::lock` → `stop_p2p` + 清会话——pdsync 仅解锁态运行，密钥表内存缓存随 lock 清除。
- **组织级 epoch**（`AclRecord.epoch`/`orgkey:`）：组织内 revoke 驱动的集合密钥轮换，已存在，与本文身份级 epoch **正交不动**。

## 3. 根源约束与契约冲突点

设计前必须说清三个「契约字面 vs 密码学现实」的冲突——方案按现实修正，修正点即决策点 1。

### 冲突 A：`KDF(identity_secret, epoch)` 与「收不到」语义互斥

契约公式 `key_epoch = KDF(identity_secret, epoch)`。identity_secret 的唯一现实候选是根 seed（所有配对设备共享，最坏结果与助记词泄露等价，契约 §3.4 已声明）。但**被撤销设备也持有 seed**——KDF 是确定性公开算法，epoch 是整数，被撤销设备可**自行派生任意 epoch 的密钥**，无需「收到」。字面方案下「被撤销设备收不到新 epoch 密钥 → 解不开新数据」不成立，轮换形同虚设。

**修正**：epoch 密钥 = **随机 32B 生成**（`generate_epoch_key` 同型），经**设备级 DH（crypto_box）逐设备包裹分发**；KDF 仅用于 DH 共享 → box 密钥的域分隔派生（复用 access.rs H1b）。「收不到」由「不为它写包裹 + 设备私钥不在它手上」双重保证——这是密码学排除，不依赖传输层。

### 冲突 B：「重配对后仍解不开新数据」在 G0 语义下不成立

任务口径「新 epoch 密钥不发给被撤销设备 → 其重配对后仍解不开新数据」有个隐含断点：换新 peerId 重配对的设备是**全新授权设备**（自动接受只验根签名），默认会作为新设备被补发密钥。要让它「仍解不开」，必须让「新设备获得密钥」变成一个需要确认的事件——G1（延迟补发，给 M1 红旗通知留出用户撤销窗口）或 G2（M5 延迟通道）。M3 默认 G0（授权即补发，对齐 M2 语义），**重配对口的硬关闭明确归 M5**，不在本文模糊承诺。G1 延迟补发开关待前端设置透传通道后接入（决策点 2），本期默认即时补发。

### 冲突 C：改密不轮换 seed

改密 = 身份文件换口令重封（新 salt/iv），seed 不变。攻击者已持有 seed（解开过任一份旧身份文件副本）则改密后一切如旧。改密触发 epoch+1 的真实收益 = 「用户声明安全事件 → 数据密钥面自此刻前移」，配合撤销排除收敛暴露；**不声称**改密能挽回已泄露的 seed。文档与 UI 文案按此口径。（2026-08-12 team-lead 确认采纳此口径，UI 文案后续按此。）

## 4. 方案总览

```
                 ┌─────────────── 身份级 epoch 状态 ───────────────┐
 epoch:state     │ {current, rotatedAt, rotatedBy, reason}         │ ← pdsync 单记录 LWW（并发递增收敛）
 （同步，明文）  └──────────────────────────────────────────────────┘
 ikey:{epoch}:{writerPeer}:{recipientPeer}                          ← pdsync 扩散，逐设备 DH 包裹（值=密文）
 （同步，密文）  = {box, nonce}
 p2p:epoch:key:{N} / p2p:epoch:effective                            ← 本地键：已解出密钥表 / 本机生效 epoch
 （本地，明文）
```

- **递增**：撤销/改密/初始化 → 本机视图 current=N → 生成随机 ikey(N+1) → 写 epoch:state → 逐授权设备写包裹 → 安全日志。
- **分发**：包裹值随 pdsync 反熵自然扩散（离线补偿免费——复用反熵而非新建 pending 重投机制）；键带 writer 维度，多设备并发补写不竞争；被撤销设备无其包裹，收到别人的包裹也解不开（设备私钥 DH）。
- **加密**：pdsync 发送侧按「min(本机 effective, 对端 hello 宣告 epoch)」选密钥，>0 则把 value 包成密文信封；接收侧解不开 → **跳过该条且不推进 pmeta/dseq**（镜像 M2 §4.2-② 解析失败语义）→ 下轮反熵自动重发，密钥到位后自愈。
- **分类**：内建 category 全加密（关键系统数据）；`pdoc:` 按插件声明 sensitivity 轴（新增，personal scope 专有）；`pdecl:`/`epoch:`/`ikey:` 明文豁免（自举与策略面）。

## 5. 设计细节（精确到文件/函数/存储键）

### 5.1 epoch 存储模型

| 键 | 域 | 内容 | 说明 |
|---|---|---|---|
| `epoch:state` | pdsync 新 category `"epoch"`（前缀 `epoch:`、`ikey:`） | `{current: u64, rotatedAt: ms, rotatedBy: writerPeerId, reason: "init"\|"revoke"\|"password_change"}` | 账号级裁决状态。普通 `put_personal`/`apply_personal_remote`（vv LWW）承载并发收敛；**明文**（元数据级，且自举需要，见 §5.6） |
| `ikey:{epoch}:{writerPeer}:{recipientPeer}` | 同属 `"epoch"` category（前缀 `ikey:`） | `{box: b64, nonce: b64}` | 逐设备包裹。多源（writer）并存不竞争；某源落败后其包裹成孤儿（量小，GC 列为增强） |
| `p2p:epoch:key:{N}` | 本地（`p2p:` 前缀不同步） | base64(32B) | 本机已解出的密钥表，全历史保留（旧 epoch 数据可读的前提） |
| `p2p:epoch:effective` | 本地 | u64 | 本机生效 epoch = 已解出密钥的 max epoch；缺省 0（=明文常态） |
| `pdsync:epoch:{peer}` | 本地 | u64 | 对端 hello 宣告的 epoch（`pdsync:devclass:{peer}` 同型；need body 不带 epoch，以此为准） |

**DeviceRecord 加字段**（`device/mod.rs`）：`device_pub_key: Option<String>`（camelCase `devicePubKey`，`#[serde(default, skip_serializing_if = "Option::is_none")]`——老版本忽略、缺省 None，同 `revoked_at` 先例）。采集：`p2p/identity_store.rs` 加只读 `load_libp2p_pub_key(storage) -> Option<String>`（镜像 `load_peer_id`；protobuf 解码取 public bytes base64）；`DeviceService::upsert_self` 加参传入；`device_ops.rs` 兜底采集点同步。**DeviceView 不加**（前端无消费）。契约「设备快照携带当前 epoch」修正为「**pdsync-hello 携带当前 epoch**」——hello 是活协商（每轮反熵刷新），快照是陈旧值；DeviceRecord 不混入身份级 epoch 字段。

### 5.2 密钥派生与生命周期

- **生成**：`rand` 32B 随机（access.rs `generate_epoch_key` 同型）。**全 epoch 统一随机生成**——不做「epoch1 = KDF(seed)」特殊化（曾考虑用于并发初始化收敛，但 epoch:state LWW + writer 维度包裹已覆盖收敛，且 KDF(seed) 对持 seed 的被撤销设备无条件可算，初始密钥也不例外地要避免「可从公开量推导」）。
- **包裹/解包**：复用 `sync/orgsync/access.rs` 机械层——`ed_sk_to_x25519`/`ed_pk_to_x25519` + X25519 DH + H1a 低阶点拒绝 + 域分隔派生（新域串：`ikey-box\0{rootId}\0{epoch}\0{writerPeer}\0{recipientPeer}`，`box_domain_info` 同构函数）+ AES-256-GCM（nonce 24B 随机，前 12B 作 GCM nonce）。接收方按包裹键的 writerPeer 查 `DeviceRecord.devicePubKey` 得 sender 公钥解包。
- **包裹值不内嵌签名**（与 orgkey-deliver 的差异，有意为之）：orgkey-deliver 跨账号（owner→reader 不同 rootId）需逐条组织身份签名；ikey 包裹在自设备管道（from==to==rootId），pdsync-data 信封的根签名 + 白名单已覆盖篡改面；同身份攻击者（持根私钥）伪造包裹的增益仅为拒绝服务（接收方解不开即跳过），无保密性收益。
- **生命周期**：密钥表落盘明文 + 解锁态内存缓存；`lock` 清内存缓存（与 password/seed 同口径，无 zeroize 依赖——kernel/mod.rs L126 既有口径）。**不做 at-rest 封装**（如用 session_key 加密密钥表）：数据本体（sled 各 category 值）本就明文落库，封装密钥表是安慰剂且引入「锁定后历史数据不可读」的 UX 回归风险；物理提取边界契约 §2.2 已声明。
- **新旧密钥并存**：全历史密钥表常驻——「只加密新同步，旧数据不重加密」要求旧 epoch 密钥长期可用（不知情设备以旧 epoch 加密的滞后数据、老版本回退窗口）。

### 5.3 加密面盘点与分类标准

发送侧分类函数 `should_encrypt(key) -> bool`（纯逻辑，`epoch` 模块）：

| 面 | 现状 | M3 处置 | 分类依据 |
|---|---|---|---|
| 身份文件 payload | scrypt+AES-GCM（口令封装） | **不动** | 与设备 epoch 正交；改密重封即契约「根身份加密密钥轮换」的既有承载 |
| 内存 seed/会话 | lock 清除 | 不动 | 契约「身份凭证」既有承载 |
| 设备授权令牌 | 无独立实体（授权 = DeviceRecord 未 revoked + 根签名自动接受） | epoch 密钥包裹即「授权令牌」的实体化：有包裹=有授权 | 契约概念到代码现实的映射，写入文档 |
| `ct:friend/ct:req/ct:tag/ct:group/ct:blocked`（通讯录） | 明文 | **加密** | 社交图谱，关键系统数据 |
| `device:`（设备清单） | 明文 | **加密**（pdsync 通道）；device-sync DM 快照通道**保持明文** | pdsync 密文扩散无碍自举（既有设备本就有密钥）；DM 快照明文是新设备 devicePubKey 的自举来源（内容敏感度低：设备名/OS/MAC），决策点 3 |
| `profile:self`（完整资料含隐私字段） | 明文 | **加密** | 关键系统数据 |
| `msg:conv:`（会话元数据含草稿） | 明文 | **加密** | 草稿是用户内容 |
| `msg:item/msg:app`（消息窗口） | 明文 | **加密** | 内容本体 |
| `org:meta/ct:org/org:inv`（组织元数据/成员/邀请） | 明文 | **加密** | 组织成员资格=社交图谱 |
| `orgkey:`（组织集合密钥表） | 明文 32B base64 | **加密** | 密钥的密钥，分类之首 |
| `pdecl:`（插件声明） | 明文 | **明文豁免** | 策略面非秘密；声明先行语义保持简单（对端合入数据前必已可读声明） |
| `pdoc:`（插件 personal 数据） | 明文 | **按声明**：新增 sensitivity 轴（§5.7） | 契约「可选/延迟轮换」的承载 |
| `epoch:`/`ikey:` | —（新增） | **明文豁免** | 自举面：epoch:state 是协商前提，包裹值本身已是密文 |
| 跨身份 DM（chat 等） | 签名+noise 传输，应用层明文 | **不动** | 朋友间 E2EE 是独立课题，超出身份级轮换范围 |
| 自设备 DM 快照（contact-sync/conv-sync/profile-sync） | 明文 | **本期不动**（决策点 3） | 与 pdsync 同源；黑名单拦直接投递，残余泄露面=不知情转发窗口（与 pdsync 窗口同构） |
| blob 附件（attachment-resp） | 明文 | **本期不动** | 后续增强 |
| org encrypted 集合（`orgd:` 值） | 集合级 epoch（AclRecord.epoch，组织内 revoke 驱动） | **不动** | 组织级机制已存在，与身份级正交 |

**分类标准一句话**：同步元数据与自举面（pdecl/epoch/ikey/pmeta/dlog）明文；内建内容面全加密；插件内容面按声明。

### 5.4 epoch 递增触发

统一入口 `EpochService::rotate`（纯逻辑）+ kernel 编排（`kernel/epoch_ops.rs` 新文件）：

```
rotate(storage, node_id, my_peer_id, my_device_sk, reason, now_ms):
  1. 读 epoch:state → 本机视图 current = N（缺省 0）
  2. ikey ← rand(32B)；写 epoch:state {current: N+1, rotatedAt: now, rotatedBy: my_peer_id, reason}
     （put_personal，bump pmeta——并发递增由 pdsync vv LWW + 值裁决收敛，见下）
  3. 本机密钥表 p2p:epoch:key:{N+1} 写入；p2p:epoch:effective = N+1
  4. 逐「未 revoked 且 devicePubKey 非空且非本机」的设备写包裹
     ikey:{N+1}:{myPeer}:{recipientPeer} = box(ikey, recipientPub, mySk)
  5. 安全日志 epoch_rotated {epoch: N+1, reason, rotatedBy: my_peer_id}
```

挂点（kernel 门面，均处既有 io_lock 内）：

- **撤销**：`Kernel::revoke_device`（device_ops.rs L210 快照广播后）——`reason: "revoke"`。本机设备私钥：p2p 运行时取 keypair，未运行则 `identity_store::get_or_create_libp2p_keypair`（已存在即只读）→ `try_into_ed25519` 取 32B seed（实施时核实 libp2p API 细节）。
- **改密**：`Kernel::change_password`（profile.rs L55 set_unlocked 后）——`reason: "password_change"`。
- **初始化**：unlock/p2p start 完成后检测 `epoch:state` 缺失且 `p2p:epoch:effective` 缺失 → `reason: "init"`。挂点 `kernel/p2p_ops.rs::start_p2p` 成功尾段（此时 devicePubKey 已随 upsert_self 落库，快照广播前）。多设备并发初始化 → 下方收敛规则。**已定（决策点 4，2026-08-12 拍板）：采此默认行为**。

**并发递增收敛**：A 撤销 B（N+1, rotatedBy=A）与 C 改密（N+1, rotatedBy=C）并发 → 两条 epoch:state 写入经 pdsync vv 并发裁决留一值（复用 `apply_personal_remote` 既有 tiebreak）→ 全账号收敛到同一 rotatedBy 源。包裹键带 writer 维度天然不竞争；败者源包裹成孤儿。败者已发出的旧 epoch 密文：接收方无对应密钥 → 不推进 → 重发时按新状态加密——**无数据丢失，有重发开销**，极端同毫秒并发才触发，接受。

### 5.5 密钥分发、消费与新设备补发

- **接收方生效**（`handle_pdsync_data` 批处理尾段，`profile_applied` 同型钩子）：本批合入 `epoch:`/`ikey:` 记录后 → 读 epoch:state（current=N）→ 若 effective < N：扫 `ikey:N:*:{myPeer}`（storage scan 前缀 `ikey:{N}:`，后缀匹配本机 peerId）→ 逐 writer 试 unbox（writer 公钥查 DeviceRecord；DeviceRecord 缺 devicePubKey 的老设备写的包裹不存在——老设备不是 writer，无碍）→ 成功即写密钥表、effective=N、安全日志 `epoch_key_activated {epoch, writerPeer}`；全失败不报错（包裹可能在途），下轮反熵重试。
- **新设备补发**：新设备记录落库的三条通道（`handle_device_sync` apply_remote、pdsync device: 粘性分支、`upsert_self` 漂移替换）之后，统一钩子：`effective>0` 且该设备未 revoked 且 devicePubKey 非空且 `ikey:{effective}:*:{newPeer}` 扫描为空 → 以本机为 writer 补写一条包裹。任一在线持钥设备都可补（DH 是它与新设备的设备级通道，包裹的是同一 ikey）；多设备并发补写键不同不竞争。
- **被撤销设备的排除是双保险**：①写包裹的目标集合显式排除 revoked；②传输层黑名单拦 DM/pdsync。即使①②皆被绕过（不知情设备 D 把包裹值反熵转发给它），包裹是**目标设备公钥的 DH 密文**，它用自己的设备私钥解不开——第三重密码学保险。它换 keypair 重配对后 = 新设备走补发流程（G0 语义，冲突 B）。

### 5.6 pdsync 加密收发

**线形变更**（先协议规格与 golden vectors，规格落点 `wiki/protocol/p2p/personal-data-sync.md` 新节 + `code/spec/vectors/` 新 vector 文件）：

1. hello body 加 `"epoch": <u64>`（本机 effective；缺省 = 0 = 无能力/明文）。`build_hello`（pdsync.rs L320）装配；`handle_pdsync_hello`（inbound_dm/pdsync.rs L51 deviceClass 旁）解析 + 持久化 `pdsync:epoch:{peer}`。
2. 密文值线形（records 逐条 value 位）：

```json
{ "$enc": "ikey", "epoch": 2, "nonce": "<b64 12B>", "ct": "<b64>" }
```

- 算法 AES-256-GCM；密钥 = `p2p:epoch:key:{epoch}`；**AAD = 记录完整存储键**（防密文跨键/跨集合搬迁，access.rs `encrypt_value` 同型）；明文 = 原 value 的紧凑 JSON UTF-8。
- **判别规则**（接收侧）：value 为 object 且 `$enc == "ikey"` 且 epoch(u64)/nonce/ct 类型齐全 → 密文；否则按明文走既有分支。误判（插件值巧合同形）→ 解密必失败 → 该条跳过不推进（同步停滞而非数据损坏；概率≈0，写明）。
3. `epoch:`/`ikey:` 注册进 `CATEGORIES` 为单一 `"epoch"` category（前缀 `epoch:` 与 `ikey:`）；明文豁免由 `should_encrypt` 保证，不入加密出口。

**发送侧**（`push_category_data` 与 need 响应共用 `encrypt_records_for_push`）：

```
enc_epoch = min(p2p:epoch:effective, pdsync:epoch:{peer} ?? 0)
逐条 record：classify_for_push(key) == Encrypt && enc_epoch > 0
  → value = wrap(value, key=密钥表[enc_epoch], aad=record.key)
```

- `classify_for_push` 返回 `Plain` 时原样推、`Skip` 时跳过不推（声明缺失）。
- `min` 策略兼容落后对端（它只有低 epoch 密钥）；对端跟上后下轮反熵自动升档。
- **降级面如实写**：对端宣告低 epoch 即获低密钥加密（重配对 B' 宣告 epoch1 的利用见冲突 B；不知情窗口内 B 收旧密钥密文可解——与 M2 撤销传播窗口同构）。

**接收侧**（`handle_pdsync_data` 循环开头，`value_str` 计算前）：密文 → 查密钥表 → 解开（AAD 校验）→ 以明文 value 续走既有全部分支（msg:conv 合并/device: 粘性/窗口 append/通用 apply——**本地落库形态不变，读路径零改动**）。**解不开（无该 epoch 密钥 / AEAD 失败）→ `continue` 跳过：不写值、不推进 pmeta、该条 dseq 不计入 max_dseq**（否则删除墓碑永久丢失——dseq 跳过则 seen 不推进、对方下轮重发）。密钥到位后下轮反熵自愈。

### 5.7 插件敏感度声明（对齐 spaces-and-plugins §6.4）

`CollectionDeclaration` 加 personal scope 专有轴（org scope 忽略，与 org 的 `confidentiality` 正交不混用——org 的 encrypted = 密文仓库+数据账号不执行钩子，语义不同，不复用同名值）：

```rust
pub enum Sensitivity { #[default] Normal, Sensitive }  // serde: "normal" | "sensitive"
```

- `#[serde(default)]` 兼容存量 pdecl；代际内策略冻结的既有规则不变（声明不可变更）。
- 消费点唯一：`should_encrypt` 对 `pdoc:{name}@v{ver}:...` 键查对应 `pdecl:{name}@v{ver}` 声明，`Sensitive` → 加密。声明缺失（损坏态）→ **跳过不推**（镜像 `trim_records_by_residency` 的「宁可少推不泄露」口径）。
- **默认 Normal**（决策点 5，已定）：存量插件数据不静默变密文；「关键系统数据」已由内建 category 加密覆盖，插件数据遵循契约「可选」定位。
- SDK/插件开发文档的敏感度声明指引归实施 S6 同步更新（插件 manifest/declareCollection 参数透传）。

### 5.8 迁移与兼容

- **epoch0 语义**：`effective` 缺省 = 0 = 明文常态（现状）。全部历史数据无加密标记，读取路径零改动。
- **老版本对端**：hello 无 epoch 字段 → 视为 0 → 明文回退（老版本收发一切照旧）；`epoch:`/`ikey:` 不在其编译期 CATEGORIES → 不参与 diff，老版本收不到包裹/状态记录，无破坏。老版本设备与被撤销设备同步照旧泄露——M2「老版本盲区」同型，全端升级前语义不闭拢，写入协议文档。
- **serde 兼容**：DeviceRecord.devicePubKey、hello.epoch、pdecl.sensitivity 全部可选缺省；密文值只在「对端宣告 >0」时出现，老版本永远不会收到。
- **跨版本混用矩阵**（协议文档写全）：新↔新（effective 协商加密）、新↔老（明文）、老↔老（明文现状）。

### 5.9 安全日志事件（`DeviceService::append_security_log` 复用）

| kind | 字段 | 时机 |
|---|---|---|
| `epoch_rotated` | `{epoch, reason, rotatedBy: writerPeerId}`（deviceId 空，键无尾段） | rotate 完成 |
| `epoch_key_activated` | `{epoch, writerPeer}` | 本机解出新密钥生效 |
| `epoch_key_unwrap_failed` | `{epoch, writerPeer}` | 单条包裹解包失败（异常证据；重试会重复记，量小接受） |
| `epoch_key_granted` | `{epoch, recipientPeer, delay_hours}` | 新设备/晚到设备获得补发包裹 |

读取口沿用既有 `security_log_list`（壳层/前端收敛点已就绪，M3 零改动）。


## 6. 边界与取舍（做不到/不做，如实清单）

| 点 | 结论 |
|---|---|
| 持根私钥换新 peerId 重配对 | **M3 默认不关闭**：重配对=新授权设备，G0 即时补发密钥（对齐 M2 授权语义）。G1 延迟补发开关待前端设置透传通道后接入（内核目前不读 `spark.settings.*`，已删除死代码，默认即时补发）；硬关闭归 M5b pair_new_device 延迟+否决通道（契约 §3）。 |
| 契约 KDF 公式 | 修正为「随机密钥 + 设备 DH 分发」（冲突 A：持 seed 者可自派生，KDF 字面方案不满足「收不到」语义）。决策点 1。 |
| 改密的真实收益 | 不轮换 seed；已泄露 seed 不可挽回（冲突 C）。收益 = 数据密钥面前移 + 配合撤销收敛。 |
| 物理提取 | sled 数据本体 + 密钥表 + 身份文件均在本地；密钥表明文落盘（§5.2 理由）。物理安全边界同契约 §2.2。 |
| 传播窗口泄露 | 不知情设备（未学到新 epoch）以旧密钥/明文与被撤销设备同步——与 M2 撤销传播窗口同构；「min 协商」放大此窗口（对端宣告低即降档），接受。 |
| 老版本盲区 | 老版本无 epoch 能力（明文回退）、收不到 `epoch:`/`ikey:` 类别；其与被撤销设备同步照旧。 |
| 并发递增 | epoch:state LWW 收敛；败者已发密文不可读 → 不推进 → 按新状态重发。无丢失，有重发开销。 |
| 跨身份聊天加密 | 不做（E2EE 独立课题）。 |
| 自设备 DM 快照通道 | 本期明文（决策点 3）；device-sync 必须明文（devicePubKey 自举）。 |
| blob 附件 | 本期明文（后续增强）。 |
| 旧数据重加密 | 不做（契约「避免全量重加密」）；后台渐进重加密列为后续增强。 |
| 同身份设备互害 | 已授权设备写错误包裹/错误密钥 → 仅拒绝服务（接收方跳过），无保密性收益；接受。 |
| 孤儿包裹 GC | 落败源包裹残留（量小）；GC 列为增强。 |

## 7. 测试点清单（内核为主，`code/core/tests/` 新增 `kernel_epoch.rs` + 既有文件扩面）

**纯逻辑（epoch 模块单测）**：
1. box/unbox 往返：设备 A→B 包裹，B 解出同一 32B；设备 C（错误私钥）解不开；低阶点拒绝（H1a 镜像用例）。
2. 值 wrap/unwrap 往返 + AAD 绑定：改键后解密失败；`$enc` 判别（正判/明文不误判/同形误判走跳过）。
3. `should_encrypt` 分类矩阵：内建 category 全 true；pdecl/epoch/ikey false；pdoc 按声明 true/false；声明缺失不推。

**epoch 状态机**：
4. rotate 正常流：epoch:state 写入、密钥表写入、effective 推进、包裹逐授权设备（排除 revoked/无 devicePubKey/本机）、安全日志字段完整。
5. 触发挂点：`revoke_device` 后 epoch+1；`change_password` 后 epoch+1；start_p2p 初始化（缺失时 epoch1，幂等——已有 state 不再 init）。
6. 并发递增收敛：两存储各 rotate 到同 epoch（不同 rotatedBy）→ 互灌 epoch:state → 收敛同一值；双源包裹并存互不覆盖。
7. 接收方生效：合入 epoch:state + 本机包裹 → unbox → 密钥表/effective 推进 + `epoch_key_activated`；包裹未到/解不开 → effective 不动、下轮重试。
8. 新设备补发：新 DeviceRecord（带 devicePubKey）落库 → 任一持钥设备补写包裹 → 新设备解出当前 ikey；revoked 设备不补。

**pdsync 收发面**：
9. 协商：对端宣告 0/缺省 → 明文；宣告 < 本机 → 按对端值加密；≥ 本机 → 按本机 effective。
10. 端到端解密合入：密文值 → 解开 → msg:conv 合并/device: 粘性/窗口 append/通用 apply 各分支行为与明文一致。
11. **不解不推进**：无密钥密文 → 跳过、pmeta 不推进、dseq 不计 → 下轮反熵重发（补发密钥后合入成功）。
12. **被撤销设备解不开新数据**（端到端核心用例）：A/B/C 三设备 epoch1 → A 撤销 B（epoch2）→ A 新数据经 C 转发给 B（模拟不知情转发）→ B 解不开（无 ikey2 包裹）→ B 库中该记录不存在。
13. 老数据可读：epoch0 明文直读；旧 epoch 密文用密钥表旧密钥可解（全历史密钥保留）。
14. serde 兼容：旧 hello/DeviceRecord/pdecl JSON 反序列化缺省；golden vectors（`code/spec/vectors/` 新文件：box/unbox 往返、密文值、epoch:state 样例）。

**壳层**：15. `root_change_password` 成功后安全日志含 `epoch_rotated{reason:"password_change"}`（经既有 `security_log_list` 断言）。

## 8. 实施拆分（可独立提交/立项）

| 步 | 内容 | 层级 | 依赖 |
|---|---|---|---|
| S1 | 协议规格（personal-data-sync.md 新节：hello.epoch / 密文值线形 / epoch:state / ikey 键 / DeviceRecord.devicePubKey / pdecl.sensitivity）+ golden vectors | wiki/protocol + code/spec | 无（先行）；决策点已定稿 |
| S2 | 纯逻辑新模块 `core/src/epoch/mod.rs`：EpochState 读写、密钥表、effective、rotate、box/unbox（复用 access.rs 转换函数，domain 串新）、值 wrap/unwrap、should_encrypt | core/epoch（纯逻辑） | S1 |
| S3 | DeviceRecord.devicePubKey：identity_store 只读公钥、upsert_self 加参、device_ops 兜底点、快照/清单透传 | core/device + core/p2p(identity_store) | S1 |
| S4 | 递增编排 `kernel/epoch_ops.rs` + revoke_device/change_password 挂点 + start_p2p 初始化 + 安全日志 | core/kernel 门面 | S2、S3 |
| S5 | pdsync 收发面：hello epoch 宣告（build/parse/持久化）、push_category_data 加密出口、handle_pdsync_data 解密入口（不解不推进）、epoch/ikey category 注册、密钥表刷新钩子、新设备补发钩子 | core/kernel(inbound_dm/pdsync) + core/sync(pdsync) | S2、S4 |
| S6 | 插件声明 sensitivity 轴（plugindata 声明模型 + should_encrypt 消费 + SDK/文档透传） | core/plugindata + 插件 SDK 文档 | S2、S5 |
| S7 | 测试落地（§7 全单） | code/core/tests + app 壳层测试 | S2–S6 |

S3 与 S2 可并行；S6 与 S5 可并行。**p2p 层零改动**（黑名单四拦截点 M2 已就位）；**壳层/前端零改动**（改密/撤销命令与 `security_log_list` 既有；UI 文案「数据密钥已轮换」提示列为 ui-dev 可选跟进，不阻塞内核交付）。

## 9. 决策点（已定，2026-08-12 team-lead 拍板）

1. **契约公式修正：采**。`KDF(identity_secret, epoch)` → 随机 32B 密钥 + 设备 DH 包裹分发；理由：持 seed 设备（含被撤销设备）对 KDF 结果可自派生，「收不到」语义只有分发模式成立（§3 冲突 A）。契约 §2.3 已回写修正原因。
2. **新设备补发策略：G0 即时补发为默认；G1 延迟开关待前端设置透传通道后接入**（内核当前不读 `spark.settings.*`，默认即时补发）。重配对硬关闭归 M5b（pair_new_device 延迟通道）。
3. **自设备 DM 快照通道：本期缓做**（contact-sync/conv-sync/profile-sync 与 pdsync 同源，黑名单拦直接投递，残余面=不知情转发窗口同构；device-sync 必须明文自举）。
4. **初始 epoch：采「首次 unlock 即初始化 epoch1」**——常态加密生效，密钥预分发使撤销瞬时生效。
5. **pdoc sensitivity 默认 Normal：采**——存量插件数据不静默变密文；契约「关键系统数据」由内建 category 加密覆盖。
