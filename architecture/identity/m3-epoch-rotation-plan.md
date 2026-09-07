# M3 实施方案：device epoch 选择性密钥轮换

> 状态：设计定稿（2026-08-12 决策点拍板；2026-08-13 §5.10 补定方案 X；**2026-08-14 定稿方案 Y（主从收敛）取代方案 X 为最终收敛方案**——方案 X 的 `rotated_by` 收敛在真机「两端各自 `rotate(Init)` 且 epoch:state 未互灌前各自提前短路、都不采用对方密钥」而永不收敛，改用主从：单主导设备 init，恢复加入方被动获取。零 wire 变更（恢复标记为本地键）。方案 X 的代码改动按其形态回退/保留，见 §5.11.6）。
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
- **设备级密钥材料**：每台设备独立 libp2p Ed25519 keypair（`p2p/identity_store.rs`，`p2p:identity:privateKey`，与根身份无关）。**这是设备级 DH 的支点**：`sync/orgsync/access.rs` 保留 Ed25519↔X25519 转换（`ed_pk_to_x25519`/`ed_sk_to_x25519`）——原 orgsync 组织集合 crypto_box 机械层（X25519 DH + H1a 低阶点拒绝 + H1b 域分隔 `sha256(shared‖domain)` 派生 box 密钥 + AES-256-GCM）已内化到 epoch/邮箱两个消费方（C7：org 集合级 `AclRecord.epoch` + `orgkey:` 表面已退役）——**M3 复用同一转换原语，零新依赖**（aes-gcm/sha2/curve25519-dalek/rand 均在 Cargo.toml）。
- **pdsync 管道**：category 注册表 `sync/pdsync.rs::CATEGORIES`（13 类；`ldoc:`/`p2p:*` 不同步）；hello body 已携带 `deviceClass` 并经 `pdsync:devclass:{peer}` 持久化（`build_hello` L320 / `parse_device_class` L353）——epoch 宣告同型扩展。data 发送统一出口 `kernel/inbound_dm/pdsync.rs::push_category_data`（hello 的 LocalAhead/Concurrent 与 need 响应共用）；接收入口 `handle_pdsync_data`（L285）：白名单校验 → 逐条分支（msg:conv 合并、device: 撤销粘性、msg:item/msg:app 窗口 append、通用 `apply_personal_remote`）。值现状 = 明文 JSON，`PdsyncRecord{key,value,meta,dseq}`。
- **插件声明模型**：`plugindata/mod.rs::CollectionDeclaration`——`confidentiality` **仅 org scope**、C7 起单值 `filtered`（encrypted 轴已退役，personal scope 忽略，L121 注释）；personal 数据 `pdoc:{name}@v{ver}:{key}`，声明 `pdecl:` 明文先行。
- **消息**：`msg:item:personal:`/`msg:app:` 明文 `MessageRecord` JSON，走 §6.2 窗口协议，与 pdsync-data 同管道（records 按前缀另行匹配）。
- **安全日志**：`DeviceService::append_security_log`（键 `security:log:{ts}:{kind}:{deviceId}`，本地 append-only，已有 `security_log_list` 读取口）。
- **锁定态**：`Kernel::lock` → `stop_p2p` + 清会话——pdsync 仅解锁态运行，密钥表内存缓存随 lock 清除。
- **组织级 epoch**（`AclRecord.epoch`/`orgkey:`）：组织内 revoke 驱动的集合密钥轮换——**已随 C7 退役**（community-affairs §5 决策 3），身份级 epoch 与之正交、不受影响。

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
| `orgkey:`（组织集合密钥表） | 明文 32B base64 | **已退役（C7）**：`orgkey:` 表随 org 集合级 encrypted 轴整体移除（community-affairs §5） | 密钥的密钥，分类之首（退役前口径） |
| `pdecl:`（插件声明） | 明文 | **明文豁免** | 策略面非秘密；声明先行语义保持简单（对端合入数据前必已可读声明） |
| `pdoc:`（插件 personal 数据） | 明文 | **按声明**：新增 sensitivity 轴（§5.7） | 契约「可选/延迟轮换」的承载 |
| `epoch:`/`ikey:` | —（新增） | **明文豁免** | 自举面：epoch:state 是协商前提，包裹值本身已是密文 |
| 跨身份 DM（chat 等） | 签名+noise 传输，应用层明文 | **不动** | 朋友间 E2EE 是独立课题，超出身份级轮换范围 |
| 自设备 DM 快照（contact-sync/conv-sync/profile-sync） | 明文 | **本期不动**（决策点 3） | 与 pdsync 同源；黑名单拦直接投递，残余泄露面=不知情转发窗口（与 pdsync 窗口同构） |
| blob 附件（attachment-resp） | 明文 | **本期不动** | 后续增强 |
| org encrypted 集合（`orgd:` 值） | 集合级 epoch（AclRecord.epoch，组织内 revoke 驱动） | **已退役（C7，community-affairs §5）**——org 集合级 encrypted 轴整体移除，保密边界 = 域边界；机械层原语（Ed25519↔X25519 转换）保留，身份级 epoch 复用 | 组织级机制与身份级正交；轴退役后该面不存在 |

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

**收敛确定性与采用过滤**：epoch:state 是单记录、单元素 vv 的 LWW——任意两设备各自独立写（current 相同、rotatedBy/rotated_at 不同）在 vv 上必为 Concurrent，LWW 按「ts 大者胜、ts 相等按 node_id 字典序兜底」是**全序裁决**，两侧对称应用同一比较函数 → 必收敛到**单一 rotatedBy**（§5.10 逐情形论证）。接收侧 `try_refresh_keys` **只采用 writer == rotatedBy（收敛赢家）的 ikey**，败者 init 包裹被忽略成孤儿——这把「败者包裹成孤儿」从被动残留升级为主动过滤，杜绝「无差别 unbox + 覆盖 → 两端互换密钥而非收敛」的设计不自洽（§5.10）。

### 5.5 密钥分发、消费与新设备补发

- **接收方生效**（`handle_pdsync_data` 批处理尾段，`profile_applied` 同型钩子）：本批合入 `epoch:`/`ikey:` 记录后 → 读 epoch:state（current=N, rotated_by=R）→ 扫 `ikey:N:*:{myPeer}`（storage scan 前缀 `ikey:{N}:`，后缀匹配本机 peerId）→ **只对 `writer == R`（收敛赢家）的包裹试 unbox**（writer 公钥查 DeviceRecord；DeviceRecord 缺 devicePubKey 的老设备写的包裹不存在——老设备不是 writer，无碍）→ 成功即写密钥表、effective=N、安全日志 `epoch_key_activated {epoch, writerPeer}`；全失败不报错（包裹可能在途），下轮反熵重试。**本机若即收敛赢家（myPeer == R），保留自己已生成的密钥，不 unbox 任何对端包裹**（对端包裹是败者源，§5.10 收敛后败者包裹成孤儿）。收敛在 ≤2 轮反熵内达成（§5.10 论证）。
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

`CollectionDeclaration` 加 personal scope 专有轴（org scope 忽略，与 org 的 `confidentiality` 正交不混用——org 原 encrypted 轴 = 密文仓库+数据账号不执行钩子，语义不同且已随 C7 退役，不复用同名值）：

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

### 5.10 多设备并发 init 收敛（方案 X 定稿）

> 状态：定稿（2026-08-13）。解决 §5.4 决策点 4「允许两端各自 init 生成不同密钥」与
> §5.5「假设所有 writer 的 ikey 是同一把密钥」的**设计不自洽**——该假设只在单主导
> 设备场景成立，并发 init 下两端各生成不同密钥，`try_refresh_keys` 无差别 unbox + 覆盖
> 导致**互换而非收敛**（测试 `divergent_init_converges_via_ikey_refresh` 暴露）。
> 采用**方案 X**：`try_refresh_keys` 按 `epoch:state` 收敛后的 `rotated_by` 过滤，只采用
> 收敛赢家源的 ikey，败者 init 包裹成孤儿。

**根因链回顾**：每台设备首次启动都 `rotate(Init)` 到 epoch 1 并各自 `generate_ikey()`
生成不同密钥（keyW/keyK）；`epoch:state` current 同为 1、rotated_by 不同。两端各自
`put_effective` 推进到 1，随后互灌 ikey 后 `try_refresh_keys` 若**无差别 unbox 全部
writer** → 各拿对端密钥覆盖自己 → W 得 keyK、K 得 keyW（互换）→ 仍互解不开 →
`unwrap-value-failed` → 风暴（根因链见文档头）。

#### 5.10.1 epoch:state 收敛的确定性论证

`epoch:state` 是**单记录、单元素 vv** 的 pdsync LWW 记录（`apply_personal_remote` →
`resolve_personal`）。两设备 W、K 各自独立 init 到同一 epoch，各写一次：

| 设备 | epoch:state | pmeta vv | ts |
|---|---|---|---|
| W | {current:1, rotatedBy:peerW} | {nodeW:1} | tW |
| K | {current:1, rotatedBy:peerK} | {nodeK:1} | tK |

`compare_version_vectors`：W 有 nodeW:1（K 无）、K 有 nodeK:1（W 无）→ `local_greater`
与 `remote_greater` 同时为真 → **Concurrent**。LWW 裁决（`resolve_personal` 的
Concurrent 分支）：

- **tW > tK**：W 值胜。W 保留 {rotatedBy:peerW}；K 收到后 **Applied** → 采纳
  {rotatedBy:peerW}，vv={nodeW:1}。再次互同步 vv 相等 → Equal。**收敛到 peerW**。
- **tK > tW**：对称，收敛到 **peerK**。
- **tW == tK**：node_id 字典序兜底（`remote_nid > local_nid` 胜）。W 收 K 与 K 收 W
  做**同一比较**（互补对称）→ 两者收敛到**同一** rotatedBy（字典序大者的源）。

**结论：任意 tW/tK 取值，LWW 必收敛到单一 rotatedBy**。peerId 必然互异，tiebreak
确定性成立。因此 §5.5 的「全账号收敛到同一 rotatedBy」前提**成立**。

**收敛时延**：两端各自 refresh 时若尚未互灌 `epoch:state`，各自视自己为 rotatedBy、
保留自己密钥——此时密钥仍不同；待 `epoch:state` 收敛（第 1 轮反熵）后，败者侧下一轮
refresh（`handle_pdsync_data` 批处理尾段钩子，`epoch:` 记录合入即触发）才按赢家源
unbox → 采用赢家密钥。**收敛在 ≤2 轮反熵内达成**，无风暴（第 2 轮即幂等收敛）。

#### 5.10.2 密钥采用逻辑（`try_refresh_keys` 修改设计）

在 `epoch/mod.rs::try_refresh_keys` 的扫描循环内加**源过滤**：

```
读 epoch:state → (current=N, rotated_by=R)
若缺省/损坏 → 直接返回（无可采用源，下轮重试）
若 my_peer == R：本机即收敛赢家 → 保留自己已生成的 p2p:epoch:key:N，不 unbox 任何对端包裹
    （对端包裹 writer != R，皆为败者源孤儿），直接返回
否则：扫 ikey:N:*:{myPeer}，逐条仅当 parse_ikey_key 得 writer == R 时 unbox
    （writer 公钥查 DeviceRecord；unbox 成功 → put_local_key + effective + epoch_key_activated）
```

`try_activate_key` **不改**（`put_local_key` 无条件覆盖是正确行为——被 unbox 的
已是收敛赢家的密钥，覆盖本机败者密钥正是收敛动作）；源过滤全部收敛到
`try_refresh_keys` 一处。`maybe_grant_epoch_key` 补发路径不涉及采用，亦不改。

**不引入重复密钥竞争**：所有设备的 `epoch:state` 收敛到同一 R 后，`ikey:N:R:*` 的
writer 恒为 R——所有持钥设备看到的 `ikey:N:R:{self}` 都是**同一把密钥的 R 包裹**
（key 带 recipient 维度，值各自独立，但解出的明文密钥相同）。故各方 `put_local_key`
覆盖到的是同一把，不冲突。

#### 5.10.3 安全影响

- **rotated_by 可信**：`epoch:state` 走 pdsync 数据信封，`from` 为根签名 + 白名单
  校验（`handle_pdsync_data` L285）——攻击者无根私钥不能伪造来自其他授权设备的
  `epoch:state` 篡改 rotated_by。**rotated_by 与信封 from 绑定可信**。
- **已授权设备伪装 rotated_by 的风险不新增**：已授权（持根私钥）设备本就可写错误
  `epoch:state` + 错误 ikey 包裹 → 其他设备解不开 → **仅拒绝服务**（接收方跳过），
  无保密性收益——与 §6「同身份设备互害」既有威胁模型一致，**不放大**。
- **败者包裹成孤儿是否安全**：败者（非 rotated_by）的 init 密钥包裹被忽略，其密文
  数据（败者用自己密钥加密、已发出的记录）接收方无密钥 → 不推进 → 下轮按赢家密钥
  重发。**无数据丢失、有重发开销**，与 §5.4 既有语义一致；败者密钥仅存在于其自身
  密钥表，不扩散为账号级事实。**安全不降级**。

#### 5.10.4 方案 X vs 方案 Y

| 维度 | 方案 X（按 rotated_by 过滤） | 方案 Y（单主导设备 init） |
|---|---|---|
| 改动范围 | `try_refresh_keys` 一处局部过滤；`epoch/mod.rs` | 推翻决策点 4；需设计主导设备判定（协议无 created_by 标记），新增协议线形/标记 |
| wire/线形 | **零变更**（rotated_by 与 ikey 键已携带所需信息） | **需变更**（主导设备标记，动协议规格） |
| 风险 | 低；收敛确定性已证明（§5.10.1） | 高；引入排序/选择语义、主导设备离线/撤销时的降级路径 |
| 是否符设计意图 | 符合决策点 4「允许并发 init」+ §5.4「败者包裹成孤儿」；修复了 §5.5 假设 | 违背已拍板决策点 4，回退到用户最初方案 A |
| 安全 | 不降级（rotated_by 信封可信；DoS 已在威胁模型） | 不降级，但复杂度引入新边界 |
| 失败模式 | 极端并发下 ≤2 轮反熵收敛，幂等 | 主导设备缺失时可能阻塞 init/等待 |

**推荐方案 X**：改动最小、零线形变更、符合既有设计文档意图、收敛确定性可证、
安全不降级。

#### 5.10.5 实施落点清单

| 项 | 内容 | 层级 |
|---|---|---|
| 修改 | `core/src/epoch/mod.rs::try_refresh_keys`：读 epoch:state 取 rotated_by；my_peer==R 直接返回；扫描仅 unbox writer==R 的包裹 | 纯逻辑 |
| 不动 | `try_activate_key`（覆盖即收敛，保留）；`rotate`；`maybe_grant_epoch_key`；pdsync 收发面 | — |
| wire | **零变更**（无协议/存储键/线形修改） | — |
| 测试 | 见 §7 新增用例 16–20 | — |

### 5.11 方案 Y（主从收敛）定稿——取代方案 X 为最终收敛方案

> 状态：定稿（2026-08-14，架构师；用户决策从方案 X 转方案 Y）。
> 解决的问题：方案 X 的「并发 init + 按 rotated_by 过滤收敛」在真机时序下不收敛（见下「根因」），
> 导致 pdsync 风暴持续。方案 Y 改为主从：单主导设备 init，恢复加入方被动获取。算法简单，
> 符合用户直觉（「扫描二维码加入的是被动的，主导是推送数据的」）。零 wire 变更。

#### 5.11.1 根因：方案 X 真机为何不收敛

`try_refresh_keys`（§5.10.2）的关键短路是 `if rotated_by == my_peer { return Ok(()) }`——本机认为
自己是收敛赢家时保留自己密钥、不 unbox 对端包裹。问题在于：

- 两设备 A、B 各自首次启动都 `rotate(Init)`，各自写入 `epoch:state{current:1, rotatedBy:自己}`。
- **在 epoch:state 尚未经 pdsync 互灌收敛到单一 rotated_by 之前**，A 看到 `rotatedBy==peerA`（自己），
  B 看到 `rotatedBy==peerB`（自己）——**两端都命中 `rotated_by == my_peer` 短路、都不 unbox 对方 ikey**。
- 于是两端各持自己生成的 epoch 密钥（keyA/keyB）→ 互相加密后对方解不开（`unwrap-value-failed`）
  → 数据静默丢弃 → vv 永不收敛 → 反复推 data → 风暴。

方案 X 的「收敛在 ≤2 轮反熵内达成」依赖 epoch:state 先于 ikey 处理且互灌成功，但真机下两端的
`rotated_by` 各自自指、互不采纳，收敛条件永不满足。方案 X 的「并发 init + LWW 收敛」算法复杂、
真机时序问题多，**弃用**。

#### 5.11.2 方案总览

```
┌─ 主导设备 A（正常创建账号 / unlock）─────────────┐
│  init_identity / unlock → start_p2p →            │
│  maybe_init_epoch_state：本地无 recovered 标记    │
│    → rotate(Init) epoch1，生成 keyA             │
│  B 配对后：maybe_grant_epoch_key →               │
│    box keyA 给 B（ikey:1:A:B）                  │
└──────────────────────────────────────────────────┘
┌─ 恢复加入方 B（扫描备份二维码恢复）──────────────┐
│  recover_backup → 落本地标记 p2p:epoch:recovered │
│    → start_p2p → maybe_init_epoch_state 读到标记 │
│    → 不 init（effective 保持 0 = 明文）          │
│  等主导 A 的 epoch:state + ikey:1:A:B 到达        │
│  try_refresh_keys → unbox → 激活 keyA           │
└──────────────────────────────────────────────────┘
```

- **主导判定** = 「本机是否通过 `recover_backup` 恢复加入」。正常创建账号（`init_identity`）与
  `unlock` 解锁的设备 = 主导，应 init；恢复加入方 = 被动，不 init、等主导 ikey。
- **恢复标记是本地键**（`p2p:` 前缀不进 pdsync），零 wire 变更。
- **主导侧补发 ikey 钩子已存在**（`maybe_grant_epoch_key`，§5.5/§5.7），在 device-sync、
  pdsync `device:`、`start_p2p`、ack 锚定 4 处已挂钩——B 配对后 A 自然补发，无需新增网络原语。
- **被动侧激活路径已存在**（`try_refresh_keys` + `try_activate_key`，§5.5）——B 收到
  `epoch:` + `ikey:` 批（category=epoch）即触发 refresh，unbox 成功即写密钥表 + 推进 effective。
- **方案 Y 的净改动集中在**：① `recover_backup` 落恢复标记；② `maybe_init_epoch_state` 读标记
  决定是否 init；③ `try_refresh_keys` 去掉方案 X 的 `rotated_by == my_peer` 短路（主从下本机
  非主导，无「自己 init 赢家」分支）；④ 双恢复加入方兜底超时。

#### 5.11.3 恢复加入方标记（核心新增）

**存储键**：`p2p:epoch:recovered`（本地键，`p2p:` 前缀不进 pdsync，与 `p2p:epoch:effective`
同域；值 = 十进制时间戳 ms 或空串，语义只需「存在」）。

**写入时机**：`recover_backup`（`kernel/identity/login.rs`）流程内，**在 `ensure_p2p_after_login`
（L537）之前**写。时序关键：`ensure_p2p_after_login` → `start_p2p` → `maybe_init_epoch_state`
（L248）——若恢复标记在 `start_p2p` 之后才落，`maybe_init_epoch_state` 读不到、仍会 init。
故必须在 `recover_backup` 的 `set_unlocked` 后、`ensure_p2p_after_login` 前落键
（`require_storage_mut().raw().put("p2p:epoch:recovered", ...)`）。

**生命周期**：账号内常驻（恢复加入方永远是恢复加入方）。不做「首次激活后清除」——一旦清除，
本机下次 unlock 走 `maybe_init_epoch_state` 会误判为「主导缺失」而 init，破坏主从。
**不随 pdsync 扩散**（本地键），不影响他端。

**读取**：`maybe_init_epoch_state`（`kernel/epoch_ops.rs`）在 `state_missing && effective_missing`
判断前，先读 `p2p:epoch:recovered`：
- 存在 → **跳过 init**（本机是被动加入方，等主导 ikey）；
- 不存在 → 维持现状（`state_missing && effective_missing` 时 init）。

**可靠性的诚实标注**：恢复标记是「本机行为记录」而非「密码学自证」。它是本地键、由
`recover_backup` 这一条受口令+rootId 双重校验的入口写入，无法被远端伪造。它的语义是
「本机是被动加入方，不应自 init」——**不构成安全信任边界**（安全边界仍是 epoch 密钥本身，
见 §5.11.7）。主导/被动分工只影响「谁先产生 epoch」，不影响「谁有权限读明文」——被动方在
拿到 ikey 前读不到主导方的加密数据，这是**更保守**的方向，不降级保密性。

#### 5.11.4 被动方（B）不 init 后的行为：明文降级窗口

B 不 init → B 的 `effective` 保持 0 → B 的 `classify_for_push` 走 `effective==0 → Plain`，
B 只能明文推送自己的本地数据（profile/conv 等），读不到 A 的加密数据（无 keyA）。

**明文降级窗口** = B 从恢复完成到拿到 A 的 `ikey:1:A:B` 之间的时间。该窗口内：

- **B → A 方向**：B 明文推自己的数据，A 有明文读能力（A effective=1 且持 keyA，A 本地数据加密，
  但 A 读明文无碍——接收侧 A 对 B 的明文值按明文分支处理）。**方向安全**：A 能收 B 的明文，不丢数据。
- **A → B 方向**：A 用 keyA 加密 profile:self/device/msg 等 → B 无 keyA 解不开 → `unwrap-value-failed`
  → 该条跳过、vv 不推进 → 下轮反熵重发。**不产生风暴**（风暴根因是「两端各持不同密钥互解不开、
  反复推」，B 是单侧无密钥、A 的加密数据 B 暂时收不到，但 A 不会因 B 收不到而反复重推同一批——
  反熵按 vv 去重，B 的 vv 不推进导致 A 认为 B 落后而持续推，但这是**等待密钥**的正常收敛窗口，
  不是风暴级的反复重推；一旦 ikey 到达即一次性自愈）。

**等待期的 UX 策略**（建议，不阻塞内核）：
- **主导在线**：B 通常在配对后的第 1 轮反熵内（秒级）拿到 ikey，窗口极短，用户无感。
- **主导离线**：B 一直拿不到 ikey，B 数据停留明文态，B 读不到 A 的历史加密数据。此时：
  - **降级明文可用**：B 自己新产生的数据明文存在本机、A 上线后可读——不丢用户操作；
  - **提示**：UI 在 B 端显示「等待主设备同步数据密钥」（`effective==0 && recovered` 时内核
    已可经 `epoch:state` 缺失 + `p2p:epoch:recovered` 存在推出此状态，前端可选消费）。

**兜底（超时本地 init）**：B 恢复后持续 N 秒（建议 30s，可调）未收到任何 `epoch:state`/`ikey`，
判定「主导不可达/主导不存在」（双恢复加入方场景），B 允许本地 `rotate(Init)` 自升为主导。见 §5.11.5。

#### 5.11.5 边界情形

**① 双恢复加入方（C1、C2 都从第三台设备备份恢复，第三台不在线）**：

- 两者都不 init → 都 `effective=0` → 都明文 → **无风暴**（风暴根因是「各持不同密钥互解不开」，
  现在无密钥、明文互解，功能可用、安全降级为明文）。
- **「死锁」不在风暴上，而在「无人加密」上**：双方永等对方的 epoch:state/ikey，epoch 永为 0。
- **兜底**：超时（§5.11.4，30s）后任一方可本地 init 自升为主导，另一方经既有 `maybe_grant_epoch_key`
  补发拿到 key → 收敛到该主导的密钥。超时竞态下两边都可能自升 init → 退化为方案 X 的并发 init
  情形 → 由 §5.10.1 的 LWW 收敛兜底（rare，但收敛确定性已证明）。**方案 Y 不新增该兜底之外的
  并发处理**——把并发 init 从「常态」降级为「兜底极端态」，其收敛靠既有 LWW 即可，不引入新的
  算法复杂度。

**② 主导设备改密/撤销轮换（epoch+1）**：主导 A 轮换到 epoch2，`maybe_grant_epoch_key` /
`rotate` 的逐授权设备包裹循环（§5.4）会给 B 写 `ikey:2:A:B`；B 侧 `try_refresh_keys` 在收到
`epoch:state{current:2, rotatedBy:A}` + `ikey:2:A:B` 后 unbox 激活 → 推进 effective=2。
**与现状完全一致，方案 Y 零新增**（B 是恢复加入方=已授权设备，走既有补发/轮换路径）。

**③ 老设备升级**：存量已 init 过 epoch 的恢复加入方（历史数据，已用自己密钥加密、已持有自己
的 `epoch:state`+effective）：升级后本机无 `p2p:epoch:recovered` 标记（老版本从未写过），
`maybe_init_epoch_state` 读到 `state_missing=false`（已有 state）→ 不重复 init，维持现状密钥。
**需显式迁移**：升级时若检测「本机曾 init 过 epoch 且现在恢复加入」，应**补写 `p2p:epoch:recovered`
标记**，使本机后续转入被动态（等主导 A 的 ikey 重收敛）——否则该老恢复设备会继续自持密钥，
与主导 A 不同 key → 复现方案 X 风暴。**迁移触发**：`recover_backup` 对该 rootId 已存在
`epoch:state`（老数据）时写标记；或升级迁移脚本扫存量恢复设备补标记。见 §5.11.8 实施拆分。

**④ 主导设备本身通过 unlock 而非 init_identity 恢复在线**：主导设备 A 重启后走 `unlock`，
`maybe_init_epoch_state` 读到 `state` 已存在 → 不重复 init，`maybe_grant_epoch_key` 照常补发。
恢复标记对主导不设（主导是「未恢复」方），与被动 B 的标记互斥。**主导判定不依赖启动路径的
init_identity/unlock 区分**——判定只看「是否写了 recovered 标记」。

#### 5.11.6 方案 Y 下 `try_refresh_keys` 最终形态 + 方案 X 改动处置

**方案 X 的两处改动处置**：

1. `try_refresh_keys` 的 `if rotated_by == my_peer { return }` 短路：**移除**。主从下本机非主导
   （被动方），不存在「自己 init 赢家保留密钥」分支；被动方收到合法 ikey 包裹就应 unbox 采用。
   主导 A 侧若自身 `try_refresh_keys` 被触发（收到自己 epoch 的 ikey 批），无本机为 recipient 的
   包裹（rotate 不写自包裹），扫描为空即自然返回——短路移除无害。
2. `if writer != rotated_by { continue }` 源过滤（§5.10.2）：**保留**（但语义重定义）。主从下
   writer 恒为主导 A（唯一 init 者），`rotated_by` 恒为 A，该过滤在常态下是恒真通过；其真正价值
   在**兜底态**（双恢复加入方竞态自升 init、或老恢复设备未迁移）时，防止多 writer 包裹被无差别
   采用而互换。保留成本极低，是方案 Y 对方案 X 的唯一代码继承。

**方案 Y 下 `try_refresh_keys` 最终形态**（`epoch/mod.rs`）：

```
try_refresh_keys(storage, root_id, my_peer, now_ms):
  state = get_epoch_state(storage)?
  # ——移除：if rotated_by == my_peer { return Ok(()) }（方案 X 短路，主从下删）
  self_x25519_priv = load_x25519_private_key(storage)?
  target = state.current
  prefix = "ikey:{target}:"
  for (k, v) in scan(prefix):
    if !k.ends_with(":{my_peer}"): continue
    (epoch, writer, recipient) = parse_ikey_key(k) or continue
    if epoch != target: continue
    if writer != state.rotated_by: continue   # 保留源过滤（兜底防互换）
    record = parse(IkeyRecord, v) or continue
    writer_ed_pk = DeviceService::get(storage, writer).device_pub_key or continue
    writer_x25519_pub = ed_pk_to_x25519(writer_ed_pk) or continue
    try_activate_key(storage, root_id, now_ms, writer, recipient, epoch, record,
                     writer_x25519_pub, self_x25519_priv)
```

**主从下无重复密钥竞争**：唯一 init 者是 A，`ikey:1:A:{B/C}` 都是 keyA 的包裹，各方 unbox 到
同一 keyA → `put_local_key` 覆盖到同一把，不冲突（同 §5.10.2「不引入重复密钥竞争」）。

**与方案 X 的关系小结**：
- 回退：`try_refresh_keys` 的 `rotated_by == my_peer` 短路（删）；
- 保留：`writer != rotated_by` 源过滤（语义重定义为「兜底防互换」）；
- 保留：`maybe_init_epoch_state`、`maybe_grant_epoch_key`、`try_activate_key`、`rotate`、
  pdsync 收发面——全部不动；
- 新增：`p2p:epoch:recovered` 本地标记 + `maybe_init_epoch_state` 读标记 + 超时兜底。

#### 5.11.7 安全分析（主从是否引入恶意恢复加入方风险）

- **恢复标记不可伪造**：本地键，`p2p:` 前缀不进 pdsync，远端无法注入；只由 `recover_backup`
  这一条受「口令 scrypt 解密 + rootId 校验」双因子校验的入口写入。伪造「我是恢复加入方」的唯一
  路径是直接操作本机存储（物理访问边界，契约 §2.2 已声明）。
- **被动方不 init 不降级保密性**：B 不 init → effective=0 → B 只能明文，**读不到 A 的加密数据**
  （无 keyA）——这是比方案 X「两端各自加密互解不开」更保守的方向。攻击者若想用「恢复加入方」
  身份获得明文，它只能拿到**自己明文数据**，A 的密文它照样解不开（须 keyA）。**不放大攻击面**。
- **rotated_by / 主导的可信**：`epoch:state` 走 pdsync 数据信封，`from` 为根签名 + 白名单校验
  （§5.10.3）——攻击者无根私钥不能伪造来自主导 A 的 `epoch:state` 篡改 rotated_by。已授权设备
  （持根私钥）伪装主导写错误包裹 → 其他设备解不开 → **仅拒绝服务**（接收方跳过），无保密性收益，
  与 §6「同身份设备互害」既有威胁模型一致，**不放大**。
- **兜底超时自升 init 的安全**：兜底允许被动方超时后本地 init——若此时真实主导 A 仍在线，
  B 自升 init 生成 keyB、A 也持有 keyA → 并发 init 退化为方案 X 情形 → LWW 收敛 + 源过滤兜底
  （§5.11.5 ①）。仅极端竞态，且收敛确定性已证明，无保密性降级。

#### 5.11.8 实施落点清单（方案 Y 相对方案 X 的增量/回退）

| 项 | 内容 | 层级 |
|---|---|---|
| 新增 | `recover_backup`（`kernel/identity/login.rs`）在 `ensure_p2p_after_login` **前**写本地键 `p2p:epoch:recovered`（常驻） | kernel 门面（login） |
| 修改 | `kernel/epoch_ops.rs::maybe_init_epoch_state`：读 `p2p:epoch:recovered`，存在则跳过 init | kernel 门面（epoch_ops） |
| 修改 | `epoch/mod.rs::try_refresh_keys`：删 `rotated_by == my_peer` 短路；保留 `writer != rotated_by` 过滤（§5.11.6） | 纯逻辑 |
| 新增 | 兜底超时：被动方恢复后 N 秒（建议 30s）未收 epoch:state/ikey → 允许 `rotate(Init)` 自升主导。挂点：`handle_pdsync_data` 批尾 / start_p2p 后的周期检查（纯逻辑 + kernel 编排） | 纯逻辑 + kernel 门面 |
| 新增 | 老设备迁移：升级时检测「已有 epoch:state + 无 recovered 标记 + 实际为恢复加入方」→ 补写标记（或 recover_backup 对已有 state 的 rootId 写标记） | kernel 门面 |
| 不动 | `maybe_grant_epoch_key`、`try_activate_key`、`rotate`、pdsync 收发面、hello 线形、DeviceRecord | — |
| wire | **零变更**（恢复标记为本地键；无协议/线形/存储键修改） | — |
| 测试 | 见 §7 新增用例 21–25 | — |

**回归 §5.10 相关测试**：方案 X 的用例 16–20（并发 init 收敛）在方案 Y 下语义变化——
主从下正常路径不再并发 init，但兜底态（双恢复加入方超时自升）仍可触发，故 **16–20 保留**
（作为兜底态回归），另新增 21–25 覆盖方案 Y 主从路径。

## 6. 边界与取舍（做不到/不做，如实清单）

| 点 | 结论 |
|---|---|
| 持根私钥换新 peerId 重配对 | **M3 默认不关闭**：重配对=新授权设备，G0 即时补发密钥（对齐 M2 授权语义）。G1 延迟补发开关待前端设置透传通道后接入（内核目前不读 `spark.settings.*`，已删除死代码，默认即时补发）；硬关闭归 M5b pair_new_device 延迟+否决通道（契约 §3）。 |
| 契约 KDF 公式 | 修正为「随机密钥 + 设备 DH 分发」（冲突 A：持 seed 者可自派生，KDF 字面方案不满足「收不到」语义）。决策点 1。 |
| 改密的真实收益 | 不轮换 seed；已泄露 seed 不可挽回（冲突 C）。收益 = 数据密钥面前移 + 配合撤销收敛。 |
| 物理提取 | sled 数据本体 + 密钥表 + 身份文件均在本地；密钥表明文落盘（§5.2 理由）。物理安全边界同契约 §2.2。 |
| 传播窗口泄露 | 不知情设备（未学到新 epoch）以旧密钥/明文与被撤销设备同步——与 M2 撤销传播窗口同构；「min 协商」放大此窗口（对端宣告低即降档），接受。 |
| 老版本盲区 | 老版本无 epoch 能力（明文回退）、收不到 `epoch:`/`ikey:` 类别；其与被撤销设备同步照旧。 |
| 并发递增 | **常态采方案 Y 主从**（§5.11）：单主导 init、被动方不 init，无双 writer 竞争。并发 init 仅存于兜底态（双恢复加入方超时自升 / 老恢复设备未迁移），由 epoch:state LWW 收敛到单一 rotatedBy（§5.10.1 确定性证明）+ `try_refresh_keys` 的 writer==rotated_by 源过滤（§5.11.6 保留）兜底防互换；败者已发密文不可读 → 不推进 → 按新状态重发。无丢失，有重发开销。 |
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
6. 并发递增收敛（epoch:state）：两存储各 rotate 到同 epoch（不同 rotatedBy、ts 不同）→ 互灌 epoch:state → LWW 收敛到单一 rotatedBy；双源包裹并存互不覆盖。细分 ts 大者胜 / ts 相等 nodeId 兜底两情形，断言收敛到同一 rotatedBy。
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

**多设备并发 init 收敛（§5.10，方案 X）**：
16. **两端并发 init 收敛（ts 不同）**：W、K 各自 init 到 epoch 1（keyW≠keyK，rotated_at 不同）→ 互灌 epoch:state（LWW 收敛到某源 R）→ 各调 `try_refresh_keys` → 采用 writer==R 的 ikey → 断言两密钥表收敛为同一把，且该把 == R 的 init 密钥；败者密钥被覆盖。
17. **两端并发 init 收敛（ts 相同，nodeId 兜底）**：同 16 但 rotated_at 相等 → 断言按 node_id 字典序收敛到同一 R；两存储最终 key 一致。
18. **赢家保留自己密钥**：收敛后 R == W（W 胜）→ W `try_refresh_keys` 不 unbox 任何对端包裹、`p2p:epoch:key:1` 仍为 keyW；K 采用 R 包裹解出 keyW。断言 W 密钥未被对端败者覆盖（防互换）。
19. **败者包裹成孤儿**：收敛后 R == W → 败者 K 的 `ikey:1:peerK:peerW` 存在于 W 存储但被忽略（writer≠R），W 密钥不变；K 的 `ikey:1:peerW:peerK` 被采用。断言无密钥互换。
20. **收敛后重触发幂等**：收敛后再次互灌相同 epoch:state + 同 writer 包裹 → `try_refresh_keys` 幂等，密钥不变、不重复 `epoch_key_activated`（或仅一次）。

**方案 Y 主从收敛（§5.11）**：
21. **恢复加入方不 init（核心用例）**：B 存储预写 `p2p:epoch:recovered` → 调 `maybe_init_epoch_state`
    状态（state/effective 均缺失）→ **不 init**，`epoch:state` 仍缺失、effective 仍 0；无标记的 A
    同条件 → init 到 epoch1。断言恢复标记是跳过 init 的唯一判据。
22. **被动方采用主导 ikey 收敛**：A（主导）init epoch1 keyA → box `ikey:1:A:B` 给 B；B（有恢复标记、
    未 init）合入 A 的 epoch:state + ikey:1:A:B → `try_refresh_keys` → unbox 成功 → B 密钥表 = keyA、
    effective=1；A 数据 B 可解（风暴消除）。断言 B 不产生自己的密钥、收敛到 A 的 keyA。
23. **主导离线明文降级窗口**：A 离线、B（恢复标记、未 init）本地产生新数据 → B effective=0 →
    明文推送不失败；B 读不到 A 的加密数据（无 keyA，解不开跳过）；A 上线补发 ikey 后 B 一次性自愈。
24. **双恢复加入方兜底**：C1、C2 都有恢复标记、都不 init → 都 effective=0 明文互解（无风暴）；
    超时后 C1 本地 `rotate(Init)` 自升主导 → 给 C2 补发 ikey → C2 采用 C1 密钥 → 收敛到单一 key。
    竞态（双方都超时自升）→ 退化为用例 16–20 的 LWW 收敛，断言最终单一。
25. **改密后主从重收敛**：A 主导 epoch1、B 被动采用 keyA → A `change_password` 轮换 epoch2 →
    rotate 给 B 写 `ikey:2:A:B` → B `try_refresh_keys` 解出 keyB2 → effective=2，新数据互解。
    断言改密后 B 不重复 init、跟随主导轮换。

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
| S8 | **方案 X 收敛过滤（§5.10，2026-08-14 已转向方案 Y，本步**回退**)**:`try_refresh_keys` 的 `rotated_by == my_peer` 短路**删除**（主从下无「自己 init 赢家」分支）；`writer != rotated_by` 源过滤**保留**（语义重定义为兜底防互换，§5.11.6）；用例 16–20 保留为兜底态回归 | core/epoch（纯逻辑） | S2 |
| S9 | **方案 Y 主从改造（§5.11）**：①`recover_backup` 在 `ensure_p2p_after_login` 前写 `p2p:epoch:recovered`；②`maybe_init_epoch_state` 读标记跳过 init；③兜底超时（被动方 N 秒未收 epoch 自升主导）；④老设备升级补标记迁移；⑤新增用例 21–25 | core/kernel 门面 + core/epoch | S2、S4、S8 |

S3 与 S2 可并行；S6 与 S5 可并行；S8 与 S4/S5 可并行（只动纯逻辑 `try_refresh_keys`，不涉 pdsync 收发面，故零线形变更）。**S9 依赖 S8（先删短路再落标记）**——恢复标记语义依赖「被动方不 init」，若 `try_refresh_keys` 仍带方案 X 短路，B 即使拿到 ikey 也会在 rotated_by==自己时短路。**p2p 层零改动**（黑名单四拦截点 M2 已就位）；**壳层/前端零改动**（改密/撤销命令与 `security_log_list` 既有；等待主导同步的 UI 提示列为 ui-dev 可选跟进，不阻塞内核交付）。

## 9. 决策点（已定，2026-08-12 team-lead 拍板）

1. **契约公式修正：采**。`KDF(identity_secret, epoch)` → 随机 32B 密钥 + 设备 DH 包裹分发；理由：持 seed 设备（含被撤销设备）对 KDF 结果可自派生，「收不到」语义只有分发模式成立（§3 冲突 A）。契约 §2.3 已回写修正原因。
2. **新设备补发策略：G0 即时补发为默认；G1 延迟开关待前端设置透传通道后接入**（内核当前不读 `spark.settings.*`，默认即时补发）。重配对硬关闭归 M5b（pair_new_device 延迟通道）。
3. **自设备 DM 快照通道：本期缓做**（contact-sync/conv-sync/profile-sync 与 pdsync 同源，黑名单拦直接投递，残余面=不知情转发窗口同构；device-sync 必须明文自举）。
4. **初始 epoch：采「首次 unlock 即初始化 epoch1」**——常态加密生效，密钥预分发使撤销瞬时生效。
5. **pdoc sensitivity 默认 Normal：采**——存量插件数据不静默变密文；契约「关键系统数据」由内建 category 加密覆盖。
