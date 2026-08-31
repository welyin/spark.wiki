# DHT 记录重发：让 libp2p 全管 vs 保留手动周期重发的架构裁决

> 状态：**设计裁决**（只读评估；本轮不改产品实现）
> 关联：路由表自动维护见 [kad-routing-auto-maintain](kad-routing-auto-maintain)；连接风暴修复见 [kad-addr-filtering](kad-addr-filtering)；WrongPeerId 污染修复见 [wrong-peer-id-address-pollution](wrong-peer-id-address-pollution)；节点寻址（记录消费方）见 [peer-rediscovery](peer-rediscovery)；DHT 协议规格见 `wiki/protocol/p2p-dht`。
> 角色归属：本方案属网络层（p2p）系统设计，归系统架构师；不涉及 UI。协作方：执行开发（落地）、代码评审（把关）。
> 前置：本评估建立在「kad-routing-auto-maintain（去掉手动 add_address）」之后的路由表收敛基础上；两者正交，本评估不重复其裁决。

## 1. 问题定义

**要评估的**：用户已认可「让 libp2p 底层维护 kad 路由表」。现在进一步问——**我们代码里所有手动维护 DHT 的设计是否都能去掉，让 libp2p 全管**？具体是 `tick.rs` 里两块手动周期重发：
- `publish_node_presence_record`（dht.rs:253-275，节点存在记录，tick 每 `DHT_REPUBLISH_TICKS=240` tick ≈ 4h 重发，记录 TTL 8h）
- `republish_provided` 的周期部分（dht.rs:132-148，网关职责记录，同 4h 节奏，`tick.rs:69-81`）

**不解决的**：
- 路由表维护（OnConnected 自动插入 / seed / periodic_bootstrap）——已在 kad-routing-auto-maintain 裁决，本评估只顺带复核。
- 记录首次发布（`begin_dht_put` / `begin_dht_provide` / `start_providing` 的首次）——**保留**，与周期重发是两回事。
- 广播侧（`listen_addr_strings`）、邻居池 remember、黑名单收敛——wrong-peer-id 收敛域，保留。

---

## 2. 现状与根源（只读复核）

### 2.1 两块手动周期重发做什么

| 项 | 位置 | 每次重发做什么 | 记录 TTL |
|---|---|---|---|
| 节点存在记录 | `tick.rs:64-68` → `dht.rs:253-275` | **重新签名** announce：`sign_node_announce(&self.keypair, &self_id, &addresses, self.now())`，值 = **带新鲜时间戳 + 当前地址列表**的签名 JSON | 8h（`DHT_RECORD_TTL_SECS`） |
| 网关职责记录 | `tick.rs:69-81` → `dht.rs:132-148` | `start_providing` + `put_record`（重新设置 `expires`） | 8h（同一常量） |

**关键事实（决定本评估的核心）**：节点存在记录的值**每次重发都重新生成**——新 `timestamp`（`self.now()`）+ 当前 `addresses`（`listen_addr_strings()` 的现时快照）+ 新签名。这不是「把同一份内容再发一次」，而是「内容本身随时间/地址变化而更新」。

### 2.2 libp2p-kad 0.48.0 的自动 republish 语义

- `PutRecordJob`（默认 `record_publication_interval` 22h）：到点把 **MemoryStore 里本地持有且未过期的记录**重新 `put_record`——**重发的是存储里的同一份字节**，不重新执行应用层逻辑。
- `AddProviderJob`（默认 `provider_publication_interval` 12h）：同理重发 provider 声明。
- 记录 TTL 8h（`set_record_ttl`，behaviour.rs:393）：本地 MemoryStore 到 8h 清理该记录 → **22h/12h 的自动 republish 在本地记录已过期后才触发，届时记录已从 store 消失，自动 republish 实际不生效**。

### 2.3 记录消费方对内容新鲜度的依赖

- **节点存在记录**（`spark:node:{peerId}`）：消费方是 peer-rediscovery §4.2 的登录刷新——查 DHT 拿**新鲜地址列表**去拨号。DHT 命中走 `confirm_dht_node_record` 三层确认（dht.rs:280-315），其中 **①只验签（`verify_announce_text`，不含新鲜度/限流）**，②identify 协议清单，③challenge。**验签不查时间戳**——只要签名对，过期的 announce 也会被接受并按其中地址拨号。
- **网关职责记录**（组织私有 DHT）：消费方拿 provider 列表，不依赖记录内时间戳。

---

## 3. 逐条评估

### Q1. 记录 republish 是否可让 libp2p 全管？把 interval 调到 <8h（如 6h）能否去掉 tick 手动重发？

**裁决：不能全管。调 interval 只解决「时机」这一半，解决不了「内容新鲜度」这一半——内容新鲜度是本质矛盾，不是参数能补的。**

把 `record_publication_interval`/`provider_publication_interval` 调到 6h（< TTL 8h）确实能让 libp2p 在本地记录**未过期前**触发自动 republish，解决「22h/12h > 8h TTL 导致自动 republish 永远扑空」的时机问题。**但**：

- **对网关职责记录（`republish_provided` 的 put 部分）**：值来自业务层 `provided_records`，重发只重设 `expires`。libp2p PutRecordJob 重发同一份值 + 自动带本地记录的剩余 TTL——**时机解决后，libp2p 接管这一半是可行的**（见 Q4 关于 provider 的单独讨论）。
- **对节点存在记录（`publish_node_presence_record`）**：libp2p 重发的是 **store 里那份旧的、带旧时间戳 + 旧地址列表的签名 JSON**。消费方三层确认①只验签不查新鲜度 → **会接受并拨旧地址**。旧地址可能是已经失效/变化/被污染的地址 → **WrongPeerId 污染复现**（这正是 wrong-peer-id 要收敛的）。**这是语义不匹配，调参数无法解决。**

**结论**：节点存在记录**必须保留手动重发**（因为内容要重新签名、刷新地址），libp2p 自动 republish 对它是**有害的**（会把过期的旧内容当新鲜内容推广）。

> 关于「把 TTL 改大 / 把 interval 改小」的替代组合，见 §4 候选对比（方案 B），结论是仍不解决内容新鲜度，且引入「过期即远端删除」的语义风险。

### Q2. 节点存在记录 / 网关职责记录的本质，与 libp2p put_record 语义是否兼容？

**裁决：节点存在记录是「自签名、内容含时间戳/地址、每次重发需刷新内容」的声明——与 libp2p 普通 put_record（重发同一字节）语义不兼容。网关职责记录值较静态，兼容度更高。**

libp2p `put_record` 的语义是「把 value 存进 DHT，到点把同一 value 重新广播」。它**不具备**「重发时重新计算 value」的能力——那是应用层的事。所以：

- **节点存在记录**：value = 签名 announce，含 `timestamp` + `addresses`。它天然要求「每次重发 = 重新签名 + 刷新地址」。libp2p 自动 republish 会重发**旧签名旧地址** → 不兼容，必须应用层手动重发。
- **网关职责记录**：value 是「本机是某组织的网关/持有某数据」的职责声明，值相对静态（不含自签名时间戳，靠 DHT 记录级 TTL 保活）。**只要值不随时间变，libp2p 自动 republish 重发同一字节就足够**——兼容。

> 地址变化语义：节点地址（监听地址/公网 IP）在移动端切换 WiFi↔蜂窝、桌面 DHCP 变化时会变。**只有手动重发能捕捉地址变化**（每次重新 `listen_addr_strings()`）。libp2p 重发固定字节 = 永远推广旧地址。这是决定性的差异。

### Q3. seed_kad_routing / bootstrap 去留

**裁决：保留 seed_kad_routing（可微调：只灌种子、不强制灌邻居池全部），bootstrap 保留。这是冷启动唯一通道。**

- 冷启动路由表为空，kad `bootstrap` 需路由表非空（`NoKnownPeers` 错误），periodic_bootstrap（5min）无法冷启动。seed 从持久化邻居池回灌 + 显式 `bootstrap()` 是进入 DHT 网络的唯一通道。
- **「只灌种子节点」的可行性**：邻居池全部回灌的代价是「把每个邻居的每个地址都 add 进 kad」，在邻居池大（200 上限）时灌入量大、且这些地址多已过 OnConnected 场景。**简化建议**：seed 只灌「最近见过 / 拨号成功过 / 长期在线的种子级节点」（可基于 `peer_activity` 打分或 last_seen 新鲜度过滤），够 bootstrap 有一个目标即可。**但这是优化，非必须**——现全量回灌已套 `filter_kad_addr` 防御纵深，直接全量也无大碍。
- **不因「调 libp2p interval」而动 seed**——两者正交。

### Q4. 网关职责首次发布保留，周期重发交给 libp2p AddProviderJob？

**裁决：可分两步走——首次发布保留；周期 put_record 可交给 libp2p（调 interval < TTL）；但 AddProviderJob 是否接管「周期 re-provide」需谨慎，见下。**

- **首次**：`begin_dht_provide` 的 `start_providing` + `put_record` **必须保留**——libp2p 不会在应用层发起时自动 provide。
- **周期 put_record 部分**：值静态，libp2p PutRecordJob（调到 < TTL）可接管（Q1/Q2）。
- **provider 记录（`start_providing` 的声明）**：`AddProviderJob` 默认 12h，provider 声明本身**无 TTL 概念**（libp2p 里 provider 记录是 `kad::ProviderRecord`，无 `expires`）——它靠 AddProviderJob 周期重发维持。**12h > 我们不需要手动管 provider 的 TTL**，AddProviderJob 的 12h 间隔对 provider 声明是**自洽**的（provider 记录不因本地 TTL 过期）。所以 provider 部分**可以让 libp2p 的 AddProviderJob 全管**（不动 interval 也行，12h 默认足够；或为与 put 一致调到 6h）。
- **关键风险**：`republish_provided` 是「start_providing + put_record 一并做」（dht.rs:142-147）。若把 put 交给 libp2p，需**拆开**：首次用 `begin_dht_provide` 做两件事；之后 libp2p 分别用 PutRecordJob（重发值）+ AddProviderJob（重发 provider 声明）。**前提是值不变**。若未来网关职责的值会随时间变化（含时间戳），则同样落到 Q2 的内容新鲜度矛盾，需保留手动重发。

### Q5. 去掉 tick 手动重发后，tick 里还剩什么？

**裁决：即使去掉两块手动重发，tick 里仍有一批非 DHT 的周期维护必须保留，tick 不能删。** 现状 `run_keepalive_tick`（tick.rs:25-88）：
- `detect_local_network_change`（M9 网络变化重连 B 兜底）——**保留**
- peer-exchange 游标轮选（邻居池信息交换，非拨号）——**保留**
- node-announce 周期发布（gossip 控制面，`NODE_ANNOUNCE_INTERVAL_MS=5min`）——**保留**（非 DHT）
- `ensure_relay_reservations`（relay 预约续期，入站可达性承重墙）——**保留**
- 只有 tick.rs:64-82 的两块 DHT 手动重发在评估去留范围内。

**结论**：tick 本身是项目「事件驱动 + 少量周期维护」的既有编排，删两块 DHT 重发不影响其它。tick 不删。

### Q6. 完整的「让 libp2p 全管 DHT」实施边界

**裁决：**「全管」在**路由表 + provider 声明 + 静态值 put_record** 三个子域可行；在**节点存在记录**（内容需刷新）与**可变值网关记录**（若含时间戳）**不可行**。实施边界如下：

**调 libp2p 配置**（behaviour.rs:392-393 之后追加）：
- `kad_config.set_record_publication_interval(Duration::from_secs(...))` —— 若接管静态 put_record，须 < TTL（如 6h）。**若不动节点存在记录，此配置对它是无副作用的**（节点存在记录仍手动重发，其 value 会先手动 put 覆盖 store，再被 libp2p 自动重发——但注意：**libp2p 自动重发的是 store 里最后手动 put 的那份**，手动 4h 一次的新签名会在下一次 libp2p republish 时被推广，中间窗口推广的是 4h 前那份；见风险 §7）。
- `kad_config.set_provider_publication_interval(Duration::from_secs(...))` —— provider 声明无 TTL，12h 默认自洽；若与 put 对齐可 6h。
- **不动** `set_record_ttl`（保持 8h）。

**删 tick 手动重发**：
- 节点存在记录（`publish_node_presence_record` + tick.rs:64-68）——**不删**（Q2 内容刷新必需）。
- 网关职责 put_record 周期部分（tick.rs:69-81 里 `republish_provided`）——**分两种情况**：值静态 → 可删，交给 libp2p PutRecordJob；值可变 → 保留。

**留（不动）**：
- seed_kad_routing + bootstrap（Q3）。
- `begin_dht_provide` / `begin_dht_put` / `start_providing` 首次（Q4）。
- 三层确认、黑名单、M9、`is_port_reuse_failure` 降级、filter_kad_addr（seed 用）。

**对已做修复的影响**：
- **kad-addr-filtering / wrong-peer-id**：**不推翻**。这两个修复收敛的是「污染地址传播」；本评估只谈「记录重发由谁做」。即便保留手动重发，污染地址仍会在**发布侧**（`publish_node_presence_record` 已套 `drop_blacklisted`，dht.rs:255）被过滤——**两者正交，且手动重发的发布侧过滤正好是 wrong-peer-id 的防御纵深**（§2.3 收敛路径之一）。若把手动重发交给 libp2p，反而**失去发布侧每次刷新的 `drop_blacklisted` 兜底**——这是「交给 libp2p」在节点存在记录域的一个额外害处。
- **peer-rediscovery**：消费方拿新鲜地址依赖节点存在记录**内容刷新**，手动重发是它正确工作的前提。交给 libp2p 会喂旧地址。

### Q7. 风险与回滚

**调小 publication_interval 的代价**：
- **DHT 写入频率上升**：6h 一次 vs 22h 一次，本机每次 republish 对所有持有记录做 put。对单机是低频（每记录 6h 一次），流量可忽略；但**被观察的流量**（DHT 写入模式）更频繁，隐私敏感场景（dht_mode=client 偏私有）需权衡。**风险低**。
- **记录失效窗口**：interval 6h < TTL 8h，留 2h 余量。6h 内偶发 put 失败（无路由节点/网络中断），记录仍到 8h 过期——重发节奏 < TTL 本身就有这个窗口，手动 4h < 8h 也同理。**风险低，但若想留更大余量可把 interval 调 5h**。
- **「过期即远端删除」语义**：`record_ttl=8h` 意味着 8h 内没重发，远端记录过期删除，节点从 DHT「消失」。手动 4h / libp2p 6h 都在这窗口内补发，语义一致。**无新增风险**（TTL 语义不变）。

**「让 libp2p 重发节点存在记录」的额外风险（不建议做的理由强化）**：
1. **推广旧地址** → 消费方拨旧地址 → WrongPeerId（Q2/Q6）。这是最严重风险，可能**让 wrong-peer-id 修复回退**。
2. **丢失发布侧黑名单过滤**（`drop_blacklisted`）→ 已封禁的污染地址被 libp2p 直接重发推广。

**验证**：
- 保留手动重发的场景：确认节点存在记录仍 4h 刷新（新时间戳/新地址）、WrongPeerId 不回升、AddrInUse 不回升。
- 若采用「静态网关记录交 libp2p」：观察 libp2p republish 事件日志确认 6h 触发、本地 store 记录在 republish 前未过期。
- 实机：移动端切网后，登录刷新能拿到**新地址**（验证手动刷新未被 libp2p 旧内容覆盖）。

**回滚**：改动集中于 behaviour.rs 的 config setter + 是否删 tick 块。任一均可原子回滚，无存储/协议残留。节点存在记录手动重发**默认保留**，故回滚面最小。

### Q8. 架构裁决总纲

**裁决：不「全管」。分域裁决——路由表 + provider 声明 + 静态值记录可由 libp2p 接管；节点存在记录（内容需刷新）必须保留手动重发。**

核心洞察，一句话：
> **libp2p 自动 republish 的能力是「把 store 里同一份字节到点再发一次」，不是「到点重新生成内容」。Spark 节点存在记录的价值恰恰在「每次重发时重新签名 + 刷新地址」——这是 libp2p 不具备、也不该具备的能力。把节点存在记录交给 libp2p，等于把「最新可达性声明」降级成「固定字节的陈旧声明」，直接破坏 peer-rediscovery 的找得到我的承诺。**

分域结论：

| 子域 | 交给 libp2p | 理由 |
|---|---|---|
| 路由表（OnConnected/seed/periodic_bootstrap） | **是**（已由 kad-routing-auto-maintain 裁决） | 底层自管，seed 冷启动 |
| 网关职责 provider 声明 | **是**（AddProviderJob） | provider 无 TTL，12h 自洽 |
| 网关职责静态值 put_record | **是**（PutRecordJob，调 interval < TTL） | 值静态，重发同一字节足够 |
| **节点存在记录（`spark:node:{peerId}`）** | **否（保留手动 4h 重发）** | 内容需重新签名 + 刷新地址，libp2p 重发旧内容有害（Q2/Q6） |
| 网关职责**可变值** put_record | **否** | 若值含时间戳/会变，同节点存在记录矛盾 |

**分层正确性**：改动全在 p2p 层（behaviour.rs 配置 + tick/dht 重发编排）。不动 kernel 门面、不动协议线形、不动存储键、不动命令接口。**无对外契约变更**，不需要 golden vectors 升级。

**为什么不是「全管」的最省事路径**：表面看「全管 = 删 tick 两块 + 调两个 interval」最省，但它在节点存在记录域引入 WrongPeerId 回退风险（Q2/Q6/Q7），**省下的代码远小于引入的回归**。保留一处手动重发（节点存在记录）是**正确的最小自维护**——它维护的是「libp2p 语义模型表达不了的动态内容」。

---

## 4. 候选方案对比

| 方案 | 能力边界 | 代价 | 风险 | 结论 |
|---|---|---|---|---|
| **A. 保留节点存在记录手动重发；静态网关记录 + provider 交 libp2p（调 interval <TTL）** | 路由表/静态记录/provider 由底层管；动态内容仍自维护 | 小（behaviour.rs 配置 + 拆 tick 的 DHT 部分） | 低；静态网关记录交 libp2p 需确认值不变 | **推荐** |
| **B. 全管：删两块手动重发 + 调 interval <TTL** | 表面最省 | 小 | **高**：节点存在记录推广旧地址 → WrongPeerId 回退、丢发布侧黑名单过滤 | 不采纳 |
| **C. 调 interval <TTL 但不删 tick（libp2p 兜底 + 手动为主）** | libp2p 6h + 手动 4h 双保险 | 中 | 中；两套重发节奏叠加，写入频率升、语义冗余 | 不做（冗余，无收益） |
| **D. 现状不动（手动 4h 为主，interval 默认 22h/12h）** | 现状安全 | 零 | 低；静态记录未能交底层 | 可接受（若不想动配置） |
| **E. 把节点存在记录值去掉时间戳/地址（纯静态）** | 消除动态内容依赖 | 大 | 破坏 peer-rediscovery 新鲜度 | 不采纳（伤业务） |

**推荐 A**，其次 D（若完全不想碰 libp2p 配置，现状已安全，只是静态记录未交底层）。B 明确不采纳。

---

## 5. 实施拆分（若采纳方案 A；本轮只读，不落地）

> 前置：kad-routing-auto-maintain 落地后（避免与 add_address 改动耦合）；本方案纯 p2p 层。

| 步 | 内容 | 涉及文件/层 | 依赖 |
|---|---|---|---|
| S1 | behaviour.rs kad 装配追加 `set_provider_publication_interval(6h)`（provider 无 TTL，12h→6h 对齐 put 节奏；或保持 12h 亦自洽） | p2p / behaviour | 无 |
| S2 | 若采纳「静态网关记录交 libp2p」：确认 `provided_records` 值不含时间戳/不会变（业务层核对）→ 拆 `republish_provided`（首次两件事保留；周期 put 删，交 PutRecordJob）；追加 `set_record_publication_interval(6h)` | p2p / dht + behaviour + 业务层核对 | S1 |
| S3 | 保留 `publish_node_presence_record` 手动重发（tick.rs:64-68 不动）——**本轮核心裁决，默认保留** | p2p / tick + dht | 无 |
| S4 | 加诊断日志：libp2p PutRecordJob/AddProviderJob 触发观测 + 节点存在记录手动刷新时间戳观测（验证两套节奏正确并存） | p2p / behaviour 事件 + dht | S1–S3 |
| S5 | 单测：节点存在记录仍手动重发且值含新鲜时间戳；静态网关记录确认无 libp2p 重复/冲突重发 | p2p / tests | S2–S3 |
| S6 | 实机验证：登录刷新拿新地址、WrongPeerId/AddrInUse 不回升、DHT 记录 6h 内未过期 | 实机 | S1–S5 |

**若明确不采纳 A 只保留现状（方案 D）**：S1/S2/S5 可不做，仅 S4 加诊断日志观测现状节奏即可。

---

## 6. 做不到的部分（诚实标注）

1. **节点存在记录无法由 libp2p 全管**——libp2p 自动 republish 语义是「重发 store 里同一份字节」，不具备「重发时重新签名 + 刷新地址」能力。这是 libp2p 语义模型与应用需求的硬边界，调参数无法跨越（Q1/Q2）。
2. **让 libp2p 重发节点存在记录会回退 wrong-peer-id 收敛**——消费方三层确认①只验签不查新鲜度，会接受并拨旧地址（dht.rs:280-315）；且失去发布侧 `drop_blacklisted` 兜底（dht.rs:255）。这是本评估「不全管」的核心理由。
3. **「全管」省下的代码量极小，引入的回归面不成比例**——节点存在记录手动重发就一个函数 + tick 一行，保留它换取 WrongPeerId 不回退，是正确取舍。

---

## 7. 决策点（需人拍板）

1. **静态网关职责记录是否确认值不变**，以决定可否把周期 put_record 交给 libp2p（方案 A 的 S2 前提）？若值含时间戳/会变，则 S2 不做，网关记录也保留手动重发（退化为「只调 provider interval」）。
2. **是否采纳方案 A**（保留节点存在记录手动重发 + 静态记录/provider 交 libp2p），还是保守用方案 D（现状不动）？本设计推荐 A，但若产品上近期不想碰任何 libp2p 配置，D 也是安全选项。
3. **provider interval 对齐**：调 6h 与 put 一致，还是保持 12h 默认？本设计倾向**保持 12h 默认**（provider 无 TTL，12h 自洽，少动一处配置），除非网关职责可用性要求更高频。
