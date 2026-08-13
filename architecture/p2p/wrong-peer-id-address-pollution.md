# P2P WrongPeerId 跨机地址污染修复：架构评估与设计裁决

> 状态：**设计裁决**（待实施）
> 关联：核心连接哲学见 [connection-policy](connection-policy)；Kad 路由表过滤见 [kad-addr-filtering](kad-addr-filtering)；地址发布见 [peer-rediscovery](peer-rediscovery)；DHT 记录与 node-announce 规格见 `wiki/protocol/p2p`。
> 角色归属：本方案属网络层（p2p）系统设计，归系统架构师；不涉及 UI。协作方：调试排障（已确凿根因）、执行开发（落地）、代码评审（把关）。

---

## 1. 问题定义

**症状**：桌面端日志反复出现 `WrongPeerId`：同一地址 `192.168.31.218/tcp/15002`（设备 Q4npo1vQ 的监听地址）被 EFjWFa9 / DCnVfz / JV5pK64 等多个 peer 记录成**自己的地址**，本机拨它拿到 Q4npo1vQ 的 peerId → `WrongPeerId`。

**已确凿根因（调试排障结论，本设计复述并复核源码佐证）**：

- **根因1（源头）**：`event_loop.rs:473-491` `listen_addr_strings()` 第 480 行 `self.swarm.external_addresses()` **无条件并入** announce/DHT 广播地址。`external_addresses` 来自 libp2p identify observe / AutoNAT dialback 确认。同 LAN 多实例：设备 A 拨 B，B observe 到 A 源地址 `192.168.31.x` → AutoNAT dialback 同 LAN 可达 → confirm → `192.168.31.x` 成为 A 的 external 地址 → A 签名广播 → 其它 peer 验签通过 remember。**同一 LAN IP 被多个 peer 当成自己的地址。**
- **根因2（M9 空转）**：`swarm_events.rs:347-387` `hard_delete_on_deterministic_failure` 第 361 行 `if !obtained_is_self && !hits_self_addr { return; }`——对 obtained≠本机 的 WrongPeerId 直接 return 不删。日志 4 条 WrongPeerId 的 obtained=Q4npo1vQ（对端非本机），全命中 return，M9 空转。
- **不收敛机制**：即使 M9 删（仅 obtained=本机场景），`remove_addr` 无黑名单记忆，对端每 5min（`NODE_ANNOUNCE_INTERVAL_MS=300000`）重广播 → remember 回灌 → 永不收敛。

**本次要解决的**：消除「observe/AutoNAT 学到私有地址被当 external 广播」的污染源；让 M9 对 WrongPeerId 真正收敛（删 + 防回灌）。

**本次不解决的**：跨 NAT 公网 IPv4/IPv6 external 地址的处理（保留）；protocol 线形/存储键不变；`kad-addr-filtering`（AddrInUse）是另一层问题，见 §7。

---

## 2. 逐条评估

### Q1. 根治方案：丢弃 observe/AutoNAT 私有 external 地址是否安全？

**裁决：安全，且正确。推荐采纳。**

#### 2.1 为什么安全

私有地址（`10/8`、`172.16/12`、`192.168/16`、`fc00::/7`、`fe80::/10`）作为 **external 广播**在语义上就是错的：

- `external_addresses` 的定位是「**本机在公网上的可达地址**」（identify 让对端知道「我对外是这么个地址」）。
- 私有地址**只能在局部网络（LAN / 同一 NAT 内）可达**，对跨网对端**不可拨**。私有地址的正确来源是**本机网卡展开**（`expand_wildcard_listeners` 已覆盖），不是 external。
- 同 LAN 场景的 LAN 可达性**由 expand 后的 concrete 监听地址覆盖**——`expand_wildcard_listeners` 会把 `0.0.0.0/tcp/15002` 展开为 `192.168.31.x/tcp/15002` 等每块网卡具体地址。**LAN 地址本就有正确来源，external 里带私网地址是重复且错误的。**

#### 2.2 会不会误伤合法场景

逐一核对候选场景：

| 场景 | 是否误伤 | 说明 |
|---|---|---|
| **手机 4G 内网地址** | 否 | 手机 4G 获得的是运营商 CGNAT 分配的 **公网** IPv6（`240e::/` 等）与公网/CGNAT IPv4。若 IPv4 是 CGNAT 段（`100.64/10` 之外的公网 IPv4），它**不是私有段**，filter 不剔，仍作 external。若手机真拿到 `10.x`/`100.64/10`（CGNAT），这些地址**跨 NAT 本就不可直达**，剔了不损失（本就不会被 external 拨通）。 |
| **VPN 内网地址** | 需注意 | VPN 分配给本机的地址常是 `10.x` / `192.168.x`（公司内网）。这些地址**只对连同一 VPN 的对端可达**。filter 剔掉后，同一 VPN 对端还能靠**各自网卡展开的 concrete 地址**互达吗？——不一定：VPN 虚拟网卡的地址是否被 `local_interfaces()` 捕获，取决于 if_addrs 实现。若 VPN 虚拟网卡不被捕获，同 VPN 对端将失去互达地址。**诚实标注：此为本方案的边界缺口**。缓解见 §4-取舍。 |
| **双 NAT（级联路由）** | 否 | 双 NAT 内层是私有段，外层是公网。`external_addresses` 里的公网段（外层）**保留**；内层私网段本就不该作 external。 |
| **同 LAN 多实例（本 case）** | 否（正是要修的） | 私有 external 正是污染源，剔了根治。 |
| **公网 IPv4 external** | 保留 | 公网 IPv4（非私有/非链路本地/非回环）是 external 的**核心价值**，必须保留。 |
| **公网 IPv6 external** | 保留 | 移动网络主要靠公网 IPv6 直连（见 peer-rediscovery §2），必须保留。 |

**结论**：误伤面集中在「VPN 虚拟网卡不被 local_interfaces 捕获、且对端也走 VPN 内网地址」的窄场景。这是低概率、可接受的取舍，且有缓解路径（§4）。

#### 2.3 公网 vs 私有 vs 链路本地的判定规则建议

基于 libp2p `IpAddr`（标准库 `std::net::IpAddr`）可直接判定，无需自造：

- **IPv4**：
  - `ip.is_loopback()` → 回环，剔（external 不该是回环）
  - `ip.is_private()` → 私有（`10/8`、`172.16/12`、`192.168/16`），剔
  - `ip.is_link_local()` → `169.254/16`，剔
  - `100.64/10`（CGNAT）：标准库 `is_private()` **不覆盖** CGNAT 段（`ip.is_private()` 只含 10/8、172.16/12、192.168/16）。CGNAT 地址跨公网不可直达，但无法仅靠 IP 判定其是否 CGNAT。**建议：CGNAT 段单独判定并剔**（`100.64.0.0/10`），因为 CGNAT 与私网同性质——跨 NAT 不可达。
  - `ip.is_unspecified()`（0.0.0.0）→ 通配，剔（不可路由）
  - 其余 → 公网 IPv4，保留。
- **IPv6**：
  - `ip.is_loopback()`（`::1`）→ 剔
  - `ip.is_unique_local()`（`fc00::/7`）→ 私有，剔
  - `ip.is_unicast_link_local()`（`fe80::/10`）→ 链路本地，剔（现 `is_ipv6_link_local` 已手工判）
  - `ip.is_unspecified()`（`::`）→ 剔
  - 其余 → 公网 IPv6，保留。

**注意**：标准库 `Ipv6Addr::is_unique_local()` 判断 `fc00::/7`（覆盖 `fd00::/8` 用户自定义段与 `fc00::/8` 保留段）。用标准库即可，不必手写。

> **判定位置建议**：抽成一个 `is_public_external_addr(&Multiaddr) -> bool` 辅助函数，落在 `peer_targets.rs`（与 `filter_dial_candidate` / `filter_kad_addr` 同族），供 `listen_addr_strings()` 过滤 external 段使用。**只过滤 external 并入段，不动 expand 出来的 LAN concrete 地址**（那些仍要广播，供同 LAN 互达）。

### Q2. M9 改「一律删 WrongPeerId 地址」是否安全？

**裁决：可以改为「一律删」，且语义上正确；obtained 本机 vs 对端的区分可以放弃。**

#### 2.4 为什么可以一律删

`WrongPeerId { obtained, address }` 的语义：**拨号到 `address`，对端返回的 peerId 是 `obtained`（≠我们预期的目标 peer）**。这本身就是「该地址不对应目标 peer」的**确定性证据**——地址是死的（至少对目标 peer 而言）。

- **obtained=本机**：地址指向的是**我们自己的**监听地址（多实例同机污染 / identify 回环）。确定性死地址，删。
- **obtained=对端（非本机）**：地址指向的是**另一个真实 peer**（不是我们拨号的目标 peer）。对这个目标 peer 而言，该地址**不可用**（拨过去拿到别人），删。**这正是本 case 的场景。**

关键洞察：**「一律删」删的是「目标 peer 记录里的一条地址」**，而不是「那个地址本身」（地址可能属于另一个 peer，另一个 peer 的记录不受影响）。所以删对端-obtained 地址**不会让合法 peer 从网络消失**——它只是从「拨号目标」这个 peer 的地址列表里移除，而这个地址本来就不该属于目标 peer。

#### 2.5 会不会误删合法地址

| 场景 | 是否误删 | 说明 |
|---|---|---|
| **对端确实换了 peerId** | 否 | 若地址已属于新 peer，那它本就**不属于**「拨号目标 peer」。删它只是不让目标 peer 用它；新 peer 自己的记录（如另有一条 announce）不受影响。 |
| **地址被 NAT 复用到另一个真实 peer** | 谨慎 | 同一 `IP:port` 被 NAT 复用到另一个 peer 是**罕见**的（端口复用需对端也恰好同端口且同时在线）。即便发生，该地址对「目标 peer」仍不可用（拨过去拿错 peerId），删了不损失；若该地址确实又能到达目标 peer（NAT 复用又切回来），下次 announce/connect 会重新 remember 回灌。**有自愈路径**，不会永久误删。 |
| **目标 peer 真实可达但恰好在拨号瞬间换 peerId** | 否 | peerId 是 libp2p 身份标识，**不可变**。不存在「换 peerId 但仍同一实体」——换 peerId 即新身份。对目标 peer 而言该地址确实指向别的身份，删正确。 |

**结论**：一律删 WrongPeerId 地址**不会永久误删合法可达路径**。所有「误删」场景都有 remember 回灌自愈路径（见 Q3 黑名单的 TTL 设计）。

#### 2.6 obtained 本机 vs 对端的语义差异是否重要

**裁决：不重要，可合并。** 两种 case 都是「该地址不对应目标 peer」的确定性证据，删的动作一致。现有 `obtained_is_self` / `hits_self_addr` 的区分只是「保守不删对端-obtained」，这在污染只到「本机地址」的阶段（AddrInUse 那波）够用，但**没覆盖「另一个 LAN 实例的地址」这种更广的污染**。放宽为一律删，正是补上这个洞。

### Q3. 黑名单持久集合的可行性

**裁决：可行，且是「收敛」的必要一环；建议用独立存储 prefix + TTL。**

#### 2.7 存储键设计

- **复用 OverlayPeerStore vs 独立 prefix**：**独立 prefix**。
  - 理由：黑名单是「**地址 → 过期时刻**」的键值，与 OverlayPeerRecord（peerId → 地址列表）结构不同；塞进 overlay store 的 record 里会污染 `addresses` 线形（pdsync 会同步，协议守护）。独立 prefix（如 `p2p:overlay:blacklist:`）不触碰协议线形，纯本地收敛状态。
  - **注意**：黑名单**不进 pdsync / peer-exchange**——它是本机收敛用的临时状态，不是要广播的 peer 信息。与 OverlayPeerRecord 独立存储天然隔离。
- **键值形态**：key = `p2p:overlay:blacklist:<base_addr>`，value = 过期 Unix 时间戳（i64）。base_addr 用剥 `/p2p` 段后的地址（与 M9 `base_addr` 同义），raw 与带 peer 段形态互认。
- **容量**：黑名单是短暂 TTL 状态，可设上限（如 500 条），超限清最旧。

#### 2.8 TTL 策略

- **TTL 长度**：建议 **`NODE_ANNOUNCE_INTERVAL_MS × 2 = 10 分钟`**，即一个 peer 重广播周期 ×2，覆盖「对端 5min 重广播」但「一旦地址真实转移，10min 内恢复」。
  - 若 TTL 太短（< 5min）：对端 5min 重广播的间隔内可能被绕过，收敛不稳。
  - 若 TTL 太长（小时级/永久）：地址真实转移（对端重启换端口、NAT 重新映射到目标 peer）后被长期误封，恢复慢。
  - **10min 是平衡点**：一个广播周期内记住，足够挡住持续污染回灌；地址真实转移后 ≤10min 自动解封，自愈。

#### 2.9 「黑名单误伤合法地址」的缓解

- **TTL 自动过期**：10min 后黑名单条目自然失效，地址可重新 remember。这是**最核心的防永久误伤机制**。
- **remember 前查黑名单**：仅当 announce 携带的地址在黑名单且在 TTL 内时跳过该地址；TTL 过期后不再拦截。
- **成功证据解锁**：若某地址在黑名单期间被 `ConnectionEstablished`（dialer 方向真实连上目标 peer）证明可用，则**立即移除黑名单条目**——这是「地址真实转移」的强信号。建议加（成本低、防误伤强）。
- **发布侧剔除**：发布 announce / DHT 记录前，若 `listen_addr_strings()` 输出的地址命中黑名单，也剔除——防止自己把污染地址广播出去。但注意：**根治方案（Q1）修的是源头**，发布侧黑名单剔除只是兜底（防旧污染地址在根治后仍短暂存在）。

#### 2.10 有没有更轻量的收敛方案

**有，且应优先考虑：根治（Q1）本身就让「源头不再产生污染」，此时黑名单的负担大幅下降。**

- 若 Q1 根治落地，`external_addresses` 不再并入私有地址 → **本机不会再广播私有污染地址** → 对端 remember 不会从广播里拿到本机的私有地址。
- 此时污染只可能来自：①存量已污染记录（Q5）；②peer-exchange 采样里对端转发的历史脏地址；③其它端未升级仍广播污染。
- 对于③，**未升级端的污染广播依然会 remember 回灌**——这才是黑名单的真正价值所在。所以：**根治降低污染新产生，黑名单对付「未升级对端 + 存量脏数据」的持续回灌**。两者互补，都做才闭环。

**最轻量收敛（若不想加黑名单）**：只做根治 + 一律删 WrongPeerId，靠「每轮 WrongPeerId 删一次、对端重广播 remember 一次」的**拉锯**逐步收敛——但**不收敛**（每 5min 反复拉锯，永不清零）。这正是现状不收敛的根源。**故黑名单是收敛的必需，不是可选。**

### Q4. 两个修复的优先级

**裁决：先根治（源头），再做收敛（M9 + 黑名单）；两者都做，缺一不可。**

| 次序 | 内容 | 是否先做 | 理由 |
|---|---|---|---|
| 1 | **根治（Q1）**：`listen_addr_strings()` 过滤私有 external | **先做** | 从源头消除「本机广播污染地址」，是治本。改动极小（一处过滤），风险低，收益最大。 |
| 2 | **M9 一律删 WrongPeerId** | 接着做 | 让本机对已污染地址收敛删除，改动极小。 |
| 3 | **黑名单（Q3）** | 最后做 | 防「未升级对端 + 存量脏数据」回灌，是收敛闭环的最后一环。 |

**只做根治能否自愈已污染记录？——不能完全自愈。**

- 根治后，**本机**不再广播私有 external，故**新**污染不再由本机产生。
- 但**已存在于各 peer 邻居池/路由表的污染地址**（Q5）不会因根治自动消失——它们是被**对端**广播 remember 进去的，对端未升级仍会重广播 → 回灌。根治只断了「本机不广播」，断不了「对端广播」。
- 且**存量污染**：根治前已 remember 进邻居池的脏地址，需靠 M9（拨到才删）+ 黑名单（防回灌）来清除。

**结论**：根治是「止新」，收敛（M9 + 黑名单）是「清旧 + 防回灌」。只做根治，旧污染会持续存在但不再扩大；只做收敛，新污染持续产生、M9 永远在追。**两者都做才收敛。**

### Q5. 存量污染

**裁决：根治后存量污染不会自动消失，需要收敛机制兜底。**

已存在于各 peer 邻居池 / 路由表的污染地址，来源是**对端广播**（gossip announce / DHT 记录）经 remember 写入。这些地址在 `OverlayPeerStore` / kad 路由表 / DHT 记录里持久化：

- **邻居池（OverlayPeerStore）**：持久化到 sled。根治不碰存量。
- **kad 路由表**：`kad.add_address` 灌入的（含 identify 路径，已由 kad-addr-filtering 部分覆盖）。根治不影响已灌入的。
- **DHT 记录**：远端节点持有的 `spark:node:<peerId>` 记录含污染地址，8h TTL（`DHT_RECORD_TTL_SECS`），到期自然过期——**这是自动消失的通道**，但需等 TTL。

**收敛路径（需 M9 + 黑名单配合）**：
1. 本机拨污染地址 → WrongPeerId → M9 一律删（从邻居池删该地址）。
2. 黑名单记住该地址 10min → 对端 5min 重广播的污染地址被 remember 跳过 → 不再回灌。
3. 若对端已升级（不再广播私有 external），则污染自然终止；若对端未升级，黑名单持续拦截直到对端升级或地址真实转移。

**无黑名单的兜底替代**：依赖 DHT 记录 8h TTL 自然过期 + M9 每次拨到就删。但**对端 5min 重广播会无限回灌**，等于永不收敛（现状）。**故存量污染清除必须有黑名单。**

### Q6. 是否影响已提交的 kad-addr-filtering（3945e55）？

**裁决：不冲突，正交；甚至互补。**

- `kad-addr-filtering`（kad-addr-filtering.md）解决的是：**identify 灌 kad 时本机/ws/通配地址进路由表 → kad 自动拨号自撞 → AddrInUse**。改的是 `swarm_events.rs` 的 identify 入 kad 路径，用 `filter_kad_addr`（peer_targets.rs）。
- 本方案解决的是：**`listen_addr_strings()` 并入私有 external → 广播 → 对端 remember 污染 → WrongPeerId**。改的是 `event_loop.rs` 的 `listen_addr_strings()` + `swarm_events.rs` 的 M9 + 黑名单。
- **两者处理不同入口**：前者是「kad 路由表灌入」，后者是「announce/DHT 广播 + 邻居池 remember」。不重叠。
- **潜在交互**：两者都可能涉及「剔除私有/本机地址」，但作用域不同（一个在 kad 路由表，一个在广播与邻居池）。若抽公共的地址分类 helper（`is_public_external_addr`），可与 `filter_kad_addr` 并存，不冲突。
- **一个补充点**：kad-addr-filtering 只解决了「本机监听地址 / ws」进 kad，**没解决「私有 external」**（如 `192.168.31.218` 若不是本机监听地址，filter_kad_addr 不剔，会进 kad）。但私有 external 作为**对端地址**进 kad 是合理的（同 LAN 对端可达）。所以 kad 侧保留私有地址**没问题**——问题只在**广播侧**（本机把不是自己监听地址的私有地址当 external 广播）。**本方案只在广播侧过滤，不碰 kad 入灌，故不影响 kad-addr-filtering。**

### Q7. 架构裁决总纲

**裁决：方案可行、安全、符合连接哲学。**

- **符合连接哲学**：项目哲学是「事件驱动懒拨号 + 有目的的拨号 + 不做无目的的拨号浪费」。污染地址让本机反复拨 `WrongPeerId`，是**无目的的拨号浪费**。根治（不广播污染）+ M9（删污染）+ 黑名单（防回灌）正是哲学的直接落实。
- **安全**：Q1 只剔「本不该作 external 的私有/链路本地地址」，LAN 可达由 expand 的 concrete 地址覆盖；Q2 一律删 WrongPeerId 只删「目标 peer 记录里不对应它的地址」，不误删其它 peer；Q3 黑名单带 TTL + 成功证据解锁，不永久误封。
- **分层正确**：改动全在 p2p 层（`event_loop.rs` 广播侧、`swarm_events.rs` M9、`overlay_store.rs`/独立黑名单存储）。不动 kernel 门面、不动协议线形、不动命令接口。**黑名单用独立存储 prefix，不进 pdsync / peer-exchange，不触协议线形。** 无对外契约变更，不需要 golden vectors 升级。
- **与 kad-addr-filtering 的关系**：正交，不冲突（§6）。

---

## 3. 候选方案对比

| 方案 | 能力边界 | 代价 | 风险 | 结论 |
|---|---|---|---|---|
| **A. 仅根治（Q1）**：过滤私有 external | 止新污染（本机不再广播私有 external） | 极小（一处过滤 + helper） | 低；VPN 虚拟网卡场景边界缺口 | 必做（治本） |
| **B. A + M9 一律删（Q2）** | 止新 + 本机对已污染地址收敛删除 | 极小（去掉 `!obtained_is_self` 守卫） | 低；无永久误删 | 采纳（A 合并） |
| **C. A+B+黑名单（Q3）** | 止新 + 清旧 + 防未升级对端回灌（收敛闭环） | 中（独立 prefix 存储 + TTL + 查拦） | 低；TTL 内可能短暂误拦真实转移地址（有成功证据解锁） | **推荐（收敛必需）** |
| D. 只做 M9 不改根治 | 删但源头持续污染，永不收敛 | 小 | WrongPeerId 持续 | 不采纳（治标） |
| E. 只做根治不做收敛 | 止新但存量不消、未升级对端回灌 | 小 | 存量污染持续 | 不采纳（不闭环） |

---

## 4. 实施边界与取舍

**改动范围**：
| 文件/函数 | 改动 | 必须 |
|---|---|---|
| `event_loop.rs:473-491` `listen_addr_strings()` | external 并入段套 `is_public_external_addr` 过滤（**只滤 external 段，不动 expand 的 LAN concrete**） | 必须（root fix） |
| `peer_targets.rs` 新增 `is_public_external_addr(&Multiaddr) -> bool` | 判定公网 IPv4/IPv6（剔回环/私有/链路本地/通配/CGNAT），与 `filter_kad_addr` 同族 | 必须（DRY） |
| `swarm_events.rs:347-387` `hard_delete_on_deterministic_failure` | WrongPeerId **一律删**（去掉 `!obtained_is_self` 守卫，保留 `hits_self_addr` 兜底） | 必须（Q2） |
| 新增黑名单存储（独立 prefix `p2p:overlay:blacklist:`） | 查（remember 前）+ 写（M9 删时）+ TTL 过期 + 成功证据解锁 | 必须（Q3 收敛） |
| `overlay_store.rs` `remember` | 入池前查黑名单，命中则跳过该地址 | 必须（Q3） |
| `gossip.rs` / `dht.rs` 发布侧 | 发布前剔除黑名单命中地址（兜底，防旧污染短暂残留） | 建议（防御纵深） |
| `dht.rs` / `gossip.rs` / `rr_protocols.rs` 各 remember 调用点 | 均走 `remember` 内黑名单查拦（集中到 remember 一处，勿散落各调用点） | 必须（收敛） |

**不做**：不动 kad 路由表入灌（kad 侧保留私有对端地址是合理的，见 §6）；不动 DHT 记录 TTL（8h 自然过期）；不动 protocol 线形 / 存储键（黑名单独立 prefix 不进 pdsync）。

**诚实标注的边界缺口**：
1. **VPN 虚拟网卡场景**：若 VPN 分配的 `10.x`/`192.168.x` 不被 `local_interfaces()` 捕获，且对端也走同一 VPN 内网地址，filter 后同 VPN 对端失去互达地址。缓解：a) 依赖 `external_addresses` 里的**公网段**兜底；b) 若 VPN 场景成为痛点，可让 `local_interfaces()` 显式纳入 VPN 虚拟网卡（单独评估）。**默认接受此缺口**（低概率，非 Spark 主场景）。
2. **未升级对端仍广播污染**：无法控制对端行为；根治只保证本机不广播，黑名单拦截对端回灌（10min TTL）。
3. **CGNAT IPv4 判定**：标准库 `is_private()` 不含 `100.64/10`，需手写 CGNAT 段判定并入 filter。若实现时遗漏 CGNAT，CGNAT 地址仍会被当 external 广播（跨 NAT 不可达但不致命）。**建议实现，列为必做。**

---

## 5. 风险与回滚

**风险**：
- **广播地址减少（低）**：过滤后 announce/DHT 记录的地址数可能略减（去掉私网 external）。但同 LAN 场景由 expand 的 concrete 地址覆盖，公网场景由公网 external 覆盖，**可达性不降**。
- **VPN 互达缺失（低）**：见 §4 边界缺口，默认接受。
- **黑名单短暂误拦（低）**：TTL 内地址真实转移可能被短暂跳过。缓解：成功证据解锁 + TTL 10min 短。
- **黑名单存储增长（低）**：独立 prefix 带 TTL，超限清最旧，不会无限增长。

**回滚**：改动集中于 `listen_addr_strings()` 过滤（可单独回退）、M9 守卫放宽（可单独回退）、黑名单存储（独立 prefix，可整体删除不触碰 overlay store 与协议线形）。撤销即完整回退，无存储/协议残留。

---

## 6. 是否需先诊断再修

**裁决：根因已确凿，可直接修；但建议加一条诊断日志作为**验证手段**（不阻塞 root fix）。**

**已确凿证据**：
- 日志 4 条 WrongPeerId 的 obtained=Q4npo1vQ（对端非本机）→ 全部命中 M9 return → 坐实根因2空转。
- `listen_addr_strings()` 第 480 行无条件并入 external → 坐实根因1。

**建议的诊断日志（修复前打一版观察，修复后确认归零）**：
- `listen_addr_strings()` 里：过滤掉多少条私有 external（打印被滤地址与来源），确认污染确实来自 external 段。
- M9 里：去掉 return 后打印每次 WrongPeerId 删除的地址（确认收敛生效）。

**裁决**：**可先加诊断日志跑一轮（低风险，纯观测），确认「污染确实来自 external 私网段」后再动手修**。这符合「先验证再改」的稳妥性，且成本极低。若已完全信任调试排障结论，也可直接修 root fix + S5 验证日志。**推荐：先诊断日志（1 个 commit）→ 观察 → 再修（root fix + M9 + 黑名单）。**

---

## 7. 与 kad-addr-filtering 的关系（补充）

`kad-addr-filtering`（kad-addr-filtering.md，提交 3945e55）解决 **AddrInUse（identify 灌 kad 本机地址自撞）**，本方案解决 **WrongPeerId（广播私有 external 污染）**：

- **入口不同**：前者是 kad 路由表入灌，后者是 announce/DHT 广播 + 邻居池 remember。
- **地址类型不同**：前者剔「本机监听地址/ws/通配」，后者剔「私有/链路本地/CGNAT external」。
- **结论**：**两者独立、互补、不冲突**。本方案不触碰 kad 入灌路径（kad 保留私有对端地址合理，因为同 LAN 对端可达）。建议后续若抽公共地址分类 helper，可与 `filter_kad_addr` 并存。

---

## 8. 实施拆分

> 前置：S0 诊断日志建议先做（§6），若跳过则 S1 起。

| 步 | 内容 | 涉及文件/层 | 依赖 |
|---|---|---|---|
| S0 | 加诊断日志：`listen_addr_strings()` 打印被滤 external 私网地址计数；M9 打印 WrongPeerId 删除地址 | p2p / event_loop + swarm_events | 无 |
| S1 | 新增 `is_public_external_addr(&Multiaddr) -> bool`（判定公网 IPv4/IPv6，剔回环/私有/链路本地/通配/CGNAT） | p2p / peer_targets | 无 |
| S2 | `listen_addr_strings()` external 并入段套 filter（**只滤 external 段**） | p2p / event_loop | S1 |
| S3 | `hard_delete_on_deterministic_failure`：WrongPeerId **一律删**（去 `!obtained_is_self` 守卫，保留 hits_self_addr 兜底） | p2p / swarm_events | 无 |
| S4 | 新增黑名单存储：独立 prefix `p2p:overlay:blacklist:`，含写/查/TTL 过期/成功证据解锁/容量上限 | p2p / 新增模块（或 overlay_store 旁） | 无 |
| S5 | `remember` 入池前查黑名单，命中跳过该地址（集中一处，覆盖所有 remember 调用点） | p2p / overlay_store | S4 |
| S6 | M9 删地址时写入黑名单（10min TTL）；`ConnectionEstablished` 对目标 peer 成功时移除黑名单条目 | p2p / swarm_events | S4 |
| S7 | 发布侧（gossip publish_announce / dht publish_node_presence_record）发布前剔除黑名单命中地址（兜底） | p2p / gossip + dht | S4 |
| S8 | 单测：filter 判定；M9 一律删；黑名单 TTL 过期/成功解锁/查拦 | p2p / tests | S2–S7 |

---

## 9. 决策点（需人拍板）

1. **VPN 虚拟网卡场景的取舍**：filter 私有 external 后，VPN 内网互达可能缺失（§4 边界缺口 1）。本设计**推荐默认接受**（低概率、非主场景），但需确认是否有已知 VPN 重度用户场景。若需支持，方案调整为 `local_interfaces()` 显式纳入 VPN 虚拟网卡（单独评估）。
2. **CGNAT 段判定是否纳入**：标准库 `is_private()` 不含 `100.64/10`。本设计**推荐纳入**（CGNAT 跨 NAT 不可达，剔了安全），但 CGNAT 判定无法 100% 覆盖所有运营商段，需确认接受「部分 CGNAT 地址可能漏判为公网而保留」的边界。
3. **黑名单 TTL 时长**：本设计推荐 10min（`NODE_ANNOUNCE_INTERVAL_MS × 2`）。是否接受？若对端广播间隔未来变化，需同步调整。
4. **S0 诊断日志先行**：推荐先打一版诊断日志观察确认（§6）再动手，还是直接修 root fix + 验证日志？
