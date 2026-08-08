# 节点重新寻址：基于 DHT 的方案

> 状态：设计草案（v4，已对齐代码现状；6 个未决问题全部裁决，见 §10）
> 目标：解决移动端在 WiFi 与蜂窝网络之间切换后 IP 地址变化（尤其是 IPv6 地址）导致的节点不可达问题，使**同一 rootId 的多设备互联**与**个人空间好友间 1:1 消息**始终可恢复。
> 关联：本方案建立在已落地的公共 DHT 三件套（[p2p-messages §13](p2p-messages)）与 node-announce 签名体系（[p2p-messages §5](p2p-messages)）之上，复用现有三层身份确认链路，不改动信任边界。

---

## 1. 问题定义

### 1.1 场景

用户持有一部手机和一台桌面 PC。手机在 WiFi 环境下与桌面 PC（或好友的设备）建立直连，一切正常。用户拿起手机外出，手机自动切换到 4G/5G 蜂窝网络，此时：

- 手机的 IP 地址**完全变化**——WiFi 局域网地址（如 `192.168.1.x`）变为运营商分配的蜂窝地址；
- **尤其是 IPv6 地址**：手机在 WiFi 下获得的是家庭路由器的 /64 前缀，切换到蜂窝后获得的是运营商基站分配的另一个 /64 前缀，地址彻底不同；
- 对端仍持有手机旧的 multiaddr（含旧 IP），直连必然失败。

结果：**对端与手机彼此失联**，直到手机回到原网络环境或用户手动重新交换地址。

### 1.2 验证依据

实测确认：主流运营商的 4G/5G 网络普遍分配 IPv6 地址（双栈或纯 IPv6）。IPv6 地址在跨网切换时必然变化（前缀来自不同网络），这是由 SLAAC 和运营商地址分配策略决定的**确定性问题**，不是偶发缺陷。

### 1.3 影响范围与优先类目

| 关系类型 | 冗余兜底 | 严重程度 | 寻址策略 |
|---|---|---|---|
| 同一 rootId 的多设备（手机 ↔ 桌面） | 无 | **高**：核心体验，出门即断连 | **优先类目**：DHT 竞速 |
| 个人空间好友（1:1 消息） | **无**——纯 P2P 关系，不享受组织侧任何冗余 | **高**：DM 是北极星场景 | **优先类目**：DHT 竞速 |
| 组织内成员节点 | 有：K 副本、gossip、组织级私有 DHT、org-recovery | 中：恢复较慢但不完全丢失 | 保持现有串行兜底 |
| 手机 ↔ relay 中继 | — | 中：relay 地址固定可达，但**切网后旧预约随连接一起失效，必须重建预约** | 切网事件触发重建 |

**优先类目**是本方案的核心概念：自设备与个人空间好友这两类关系**没有任何组织级冗余**，彼此重新发现是唯一恢复手段，因此获得最高的寻址优先级。好友关系的 peerId 在好友申请双向确认流程中已随 nodeInfo 交换（[development_plan §④](development_plan)），查询目标集已知、有界。

> **术语说明**：Spark 无中心账号体系，本文中"多设备"指**同一 rootId 派生身份的多台设备**（自设备配对），"好友"指个人空间通讯录中完成双向确认的联系人。

---

## 2. 问题根源分析

### 2.1 移动网络的地址特性

```
WiFi 环境                          蜂窝网络环境
┌─────────────────┐               ┌─────────────────┐
│ Router (NAT)     │               │ Carrier CGNAT    │
│  IPv4: 192.168.1.0/24            │  IPv4: 10.x.x.x (CGNAT)
│  IPv6: 240e:x:x::/64             │  IPv6: 2409:y:y::/64
│        │                         │        │
│   ┌────┴────┐                    │   ┌────┴────┐
│   │  Phone  │                    │   │  Phone  │
│   │  WiFi   │  ──切换──→         │   │  4G/5G  │
│   └─────────┘                    │   └─────────┘
│                                  │
│  multiaddr:                      │  multiaddr:
│  /ip4/192.168.1.5/tcp/15002      │  /ip4/10.123.45.67/tcp/15002
│  /ip6/240e:x:x::abcd/tcp/15002   │  /ip6/2409:y:y::1234/tcp/15002
│                                  │
│  PeerId: 不变 ✓                   │  PeerId: 不变 ✓
│  所有 IP: 全变 ✗                  │  所有 IP: 全变 ✗
│  入站可达: 是（UPnP/IPv6）        │  入站可达: 基本否（CGNAT）✗
└──────────────────────────────────┘
```

两个关键事实：

1. **PeerId（由 Ed25519 节点密钥派生）保持不变，变化的是 IP 地址层**。这恰好是 DHT 要解决的问题——用一个稳定的逻辑标识符（PeerId）来查找一个动态变化的网络位置（multiaddr）；
2. **查到地址 ≠ 能连上**。蜂窝网络几乎全是 CGNAT，入站连接不可达；蜂窝 IPv6 虽全球可路由，但多数运营商默认拦截入站。因此 DHT 记录必须捎带 **relay 电路地址**，否则查到的直连地址在真实蜂窝环境中基本不可用（见 §4.6）。

### 2.2 现有机制为何不够

| 现有机制 | WiFi→蜂窝切换后的效果 | 不足 |
|---|---|---|
| **mDNS 局域网发现** | 完全失效 | 两个网络互不可达，不在同一广播域 |
| **AutoNAT** | 可检测到 NAT 类型变化 | 只检测自身 NAT 状态，不帮助对端找到新地址 |
| **relay (circuit relay)** | **旧预约随旧连接一起失效** | relay client 已挂载但**零使用**——无预约、无 circuit 监听，需从零实现 |
| **gossip (spark-overlay)** | 手机离开 WiFi 后无法收到 gossip 消息 | 手机已不在原 gossip mesh 中 |
| **overlay peer store** | 仍持有手机旧地址 | 被动更新，无网络变化触发重发布 |

结论：**现有所有机制中，只有 DHT 提供了一个"按稳定标识符查找动态地址"的全局注册表**。这正是 Kademlia DHT 的经典用途。

### 2.3 代码现状与本方案的差距

以下为开发前必须了解的代码现状（基于 `code/core/src/p2p/` 审查）：

| 现状 | 位置 | 差距 |
|---|---|---|
| `relay_client` 挂载但**零使用** | `behaviour.rs:238` 定义、`behaviour.rs:400` 挂载 | 无预约逻辑、无 circuit 地址监听、无 `relay::client::Event` 处理。relay server 端有完整配置（`RELAY_MAX_RESERVATIONS` 等常量已定义），client 端是空白 |
| DHT 节点存在记录**仅 tick 驱动** | `tick.rs:89` 每 240 tick（≈4h）触发 `publish_node_presence_record` | 无事件驱动重发路径。`ExternalAddrConfirmed` 只触发 gossip `publish_announce`（`swarm_events.rs:49`），不触发 DHT 重发 |
| 三层确认**要求 peer 已连接** | `dht.rs:280` `if !self.swarm.is_connected(&peer) { return; }` | 竞速场景 peer 恰好是断开的——DHT 命中后会被静默丢弃。需新增"先拨号、连接建立后再确认"分支 |
| `Command` 枚举**无 NetworkChange** | `api.rs:17` 现有 12 个变体 | 壳层无法通知内核网络变化，需新增命令变体 |
| `listen_addr_strings` **不含 relay 电路地址** | `event_loop.rs:297` | 仅展开 wildcard listener + external_addresses，无 circuit 地址（因为 relay client 零使用） |
| 无**优先类目**概念 | `DeviceRecord` 有 `peer_id` 但用于设备管理 UI | 需新增 `priority_peers` 集合与生命周期管理 |

---

## 3. 方案设计

### 3.1 核心思路：双向互补

```
【主路径】切换方主动重连（手机知道自己切网了）
┌──────────┐   ① 切网事件：重签 announce（含 relay 电路地址）
│  Phone   │   ② 发布 gossip + DHT put_record
│ (4G/5G)  │   ③ 重建 relay 预约
└──────────┘   ④ 主动重拨优先类目 peer（缓存地址仍有较大概率有效）
     │  ↑
     │  │ 桌面地址相对稳定（家庭 IP + UPnP），重拨 1–2s 即可恢复
     ↓  │
┌──────────┐
│ Desktop  │
└──────────┘

【兜底路径】对端 DHT 竞速（覆盖双方都变化 / 手机重启丢缓存的场景）
┌──────────┐   A. 检测到优先类目 peer 连接断开
│ Desktop  │   B. 并行竞速：本地缓存拨号 ∥ DHT 查询
└──────────┘   C. DHT 命中 → 验签 → 拨号 → 连接建立后三层确认
```

**两条路径互为冗余**：

1. **切换方主动重连（主路径）**：手机切网后主动重拨自设备与好友。对端地址相对稳定（桌面家庭 IP 通常长期不变，且有 UPnP），缓存地址大概率仍有效，恢复只需 1–2 秒、不依赖 DHT；
2. **对端 DHT 竞速（兜底路径）**：覆盖"双方地址都变了"（如家庭宽带同时重拨换 IP）与"手机重启丢失缓存"的场景。桌面端检测到优先类目 peer 断开后，**立即并行**发起本地缓存拨号与 DHT 查询，谁先返回可用地址用谁。

### 3.2 设计原则

1. **复用既有基础设施**：不改动 DHT 数据模型、签名格式、三层确认流程——全部是已实现组件；
2. **网络切换事件驱动，而非定时轮询**：降低移动端功耗和带宽消耗；
3. **双类目寻址策略**：优先类目（自设备 + 好友）断开后**立即并行竞速**（本地缓存拨号 ∥ DHT 查询）；组织成员保持现有串行兜底（本地 → gossip → DHT），因为其集合大、有组织级冗余、查询成本真实存在；
4. **relay 电路地址是 DHT 记录的一等字段**：蜂窝 CGNAT 下直连地址基本不可用，relay 捎带不是优化而是承重墙（§4.6）；
5. **移动端保持 Client 模式**：手机只查询 DHT、发布自身记录，不参与路由、不响应外部查询，符合 `DhtMode::Client` 的原设计意图（[p2p-messages §13.1](p2p-messages)）；
6. **信任边界不变**：DHT 返回的地址一律按**未验证提示**处理，完整走三层身份确认，与现有 public DHT 节点发现口径一致。

---

## 4. 详细设计

### 4.1 网络切换检测

#### 4.1.1 检测机制

| 平台 | 检测方式 | 说明 |
|---|---|---|
| Android | `ConnectivityManager.NetworkCallback` | 系统级 API，可监听 WiFi↔蜂窝切换、网络可用性变化 |
| iOS | `NWPathMonitor` | Network framework API，监听网络路径变化；**iOS 后台被挂起后 DHT 连接全断，前台恢复一律视同网络切换事件**（iOS 轻客户端定位见 [development_plan §⑤](development_plan)） |
| Desktop | 监听 `Swarm` 的 `NewListenAddr` 事件 + 自身 IP 变化 | libp2p 在 transport 层面会触发地址变更事件；**本机网络变化后，所有缓存的对端地址同样可疑**，应立即对优先类目触发竞速重解析 |

#### 4.1.2 触发逻辑（切换方）

```
网络变化事件
  │
  ├→ ① 更新监听地址（现有逻辑：重新绑定 TCP）
  │
  ├→ ② 地址确实变化？
  │     ├─ 否 → 跳过
  │     └─ 是 ↓（以下 ③–⑥ 经 3–5s debounce 后执行）
  │
  ├→ ③ 重签名 node-announce，地址列表 = 直连地址 + relay 电路地址（§4.6）
  │
  ├→ ④ 发布到 spark-overlay gossip（可达的局域网/已连节点即时获知）
  │
  ├→ ⑤ put_record 到 DHT（key = sha256("spark:node:" + selfPeerId)）
  │     注：Kad 路由表中是对端 peer 的地址，不受本机切网影响，
  │     重拨路由表条目后即可写入，无需重新 bootstrap
  │
  └→ ⑥ 主动重连（检测到变化即执行，不等 debounce）：
       ├─ 预热：重拨活跃度最高的 3 个已知 DHT 节点
       │   （为 ⑤ 的 DHT 写入铺热连接；这些节点同时是 relay 候选）
       ├─ 重建 relay 预约（旧预约已随旧连接失效，§4.6）
       └─ 重拨优先类目 peer 的缓存地址（自设备 + 在线好友）
```

**防抖策略**：网络切换可能短时间内触发多次（如 WiFi 与蜂窝短暂竞争）。③–⑤ 之前增加 3–5 秒 debounce，避免频繁发布；⑥ 不 debounce——重拨是幂等的，且预热拨号正好填满 debounce 窗口，使 DHT 写入走热连接（解决"切网后路由表连接全断"的冷启动窗口）。

**组织层地址自愈（不新增同步动作）**：切网后**不需要**主动把新地址写入组织级私有 DHT。新地址经既有链路自然流入：手机重连组织成员/网关（本方案主路径）→ 下一次 nodeInfoClaim 交换自动捎带新地址 → 网关按既有 keepalive 周期重发成员提示（[p2p-messages §15](p2p-messages)），私有 DHT 记录随之更新。代价是私有 DHT 中的地址更新最多滞后一个网关重发周期——组织成员失联是软性场景（有 K 副本冗余），此延迟可接受，不值得新增主动推送的协议面。公共 DHT 是本方案的唯一新增依赖，组织侧零改动。

#### 4.1.3 壳层 → 内核事件桥接

壳层检测到网络变化后，通过新增命令通知内核：

```rust
// api.rs Command 枚举新增变体
NetworkChanged {
    /// 新的网络接口地址列表（可选，用于辅助判断）
    new_addresses: Option<Vec<String>>,
    /// 无需等待结果——内核异步处理
},
```

内核收到后：
1. 启动 debounce 计时器（3–5s）
2. debounce 到期后检查 `listen_addr_strings()` 是否与缓存不同
3. 若不同：执行 §4.1.2 的 ③–⑥

桌面端不依赖壳层通知——`SwarmEvent::NewListenAddr` / `ExternalAddrConfirmed` 已在 `swarm_events.rs` 中处理，只需在 `ExternalAddrConfirmed` 分支追加 DHT 重发调用（现有只调 `publish_announce`）。

### 4.2 DHT 记录的刷新策略调整

现有策略（来自 [p2p-messages §13.2](p2p-messages)）：

| 参数 | 现有值 | 移动端调整 |
|---|---|---|
| DHT 记录 TTL | 8h | **不变**（保证对端在 TTL 内都可以查到） |
| 周期重发间隔 | 4h（`DHT_REPUBLISH_TICKS = 240`） | 桌面端不变；**移动端缩减为 2h**（蜂窝网络地址池与 CGNAT 绑定更频繁回收，且存在无切换事件的静默换址） |
| 切换触发重发 | 无 | **新增**：网络变化后 3–5s debounce 立即重发（含 relay 电路地址） |
| 外部地址确认触发重发 | 仅 gossip announce | **新增**：`ExternalAddrConfirmed` 同时触发 DHT `publish_node_presence_record` |

> **设计决策**：不将周期重发缩短到分钟级——移动网络下频繁 DHT 写入消耗流量和电量。切网场景由事件驱动覆盖，周期重发只兜底"静默换址"。

### 4.3 优先类目的重新发现：并行竞速

对端检测到优先类目 peer（自设备 / 好友）连接断开后，**不走串行兜底链，立即并行竞速**：

```
优先类目 peer 连接断开（ConnectionClosed 且 num_established == 0）
  │
  ├→ 检查：该 peer 在 priority_peers 集合中？
  │     ├─ 否 → 走现有组织成员恢复路径（不竞速）
  │     └─ 是 ↓
  │
  ├→ 并行A：本地缓存地址拨号（OverlayPeerStore 中该 peer 的已知地址）
  │          对端未切网、仅连接抖动时秒级恢复
  │
  └→ 并行B：立即 DHT 查询 key = sha256("spark:node:" + targetPeerId)
            ├─ 命中 → 验签 → **拨号** → 连接建立后三层确认 → 入池
            │         （先直连地址，不可达则电路地址 → relay）
            └─ 未命中 → 指数退避重试（1/2/4 min，上限 10 min）
                        连续 5 次未命中 → 标记 offline
```

**与现有三层确认的衔接**：现有 `confirm_dht_node_record` 在 `!is_connected` 时直接丢弃记录。竞速场景 peer 恰好是断开的，因此需要新增分支：

```rust
// dht.rs confirm_dht_node_record 新增分支
if !self.swarm.is_connected(&peer) {
    // 竞速场景：先拨号，连接建立后在 ConnectionEstablished 中完成确认
    let addrs: Vec<Multiaddr> = announce.addresses.iter()
        .filter_map(|a| a.parse().ok())
        .collect();
    if !addrs.is_empty() {
        let opts = DialOpts::peer_id(peer).addresses(addrs).build();
        let _ = self.swarm.dial(opts);
        // 将 announce 暂存，待 ConnectionEstablished 后完成 ②③ 层确认
        self.pending_rediscovery_confirm.insert(peer, announce);
    }
    return;
}
// 以下为现有逻辑：已连接 peer 的 ②③ 层确认
```

在 `swarm_events.rs` 的 `ConnectionEstablished` 分支中，检查 `pending_rediscovery_confirm` 是否有该 peer 的暂存 announce，有则继续执行 ②③ 层确认（identify 协议检查 + challenge）。

竞速的理由：优先类目的目标集有界（自设备数台 + 好友数十个，且查询只在断开时触发），DHT 开销可忽略；地址变化是移动端常态，串行兜底链中两次失败拨号的超时（TCP connect timeout 可达 10–30s）是纯浪费；隐私泄露量与查询时机无关（§5.2）。

> **设计决策（多设备查询竞争）**：同一用户的 3+ 台设备会同时发现手机断开并各自发起 DHT 查询，产生冗余查询。**有意保留，不做协调**：DHT 查询是幂等只读、成本极低；冗余竞速反而提高恢复概率（一台的 DHT 路径失败时另一台可能成功）；而"谁该查"的协调需要设备间额外交换状态，协议成本高于省下的查询。这是自愈式冗余，不是浪费。

### 4.4 优先类目 peer 集合的维护

```rust
/// 优先类目 peer 集合（自设备 + 好友），持久化到 sled。
/// 键：p2p:priority-peers（JSON 数组的 peerId 字符串列表）
pub struct PriorityPeerStore {
    // 复用 StorageBackend
}

impl PriorityPeerStore {
    pub fn is_priority(&self, peer_id: &str) -> bool;
    pub fn add(&mut self, peer_id: &str) -> Result<()>;
    pub fn remove(&mut self, peer_id: &str) -> Result<()>;
    pub fn list(&self) -> Vec<String>;
}
```

| 来源 | 加入时机 | 移出时机 | 钩子位置 |
|---|---|---|---|
| 自设备 | 自设备配对成功（扫码名片，对端自动接受） | 解除配对 | `kernel/contact_ops.rs` 自设备配对完成回调 |
| 好友 | 好友申请双向确认完成 | 删除好友、拉黑 | `kernel/inbound_dm/friend.rs` `handle_friend_accept` 完成后 |

补充判定：`dm:{peerRootId}` 会话中 `peerRootId == 本机 rootId` 即自设备会话，可用于校准集合。集合仅存于本地，不上网、不同步——"谁是我的设备和好友"这一关系图谱不出本机。

**kernel 层桥接**：`PriorityPeerStore` 由 kernel 门面层（`host.rs`）持有，p2p 层通过 `P2pHost` trait 查询：

```rust
// p2p/host.rs P2pHost trait 新增方法
/// 判断 peer 是否属于优先类目（自设备 / 好友）。
fn is_priority_peer(&self, peer_id: &str) -> bool;
```

p2p 层在 `ConnectionClosed` 处理中调用此方法决定是否触发竞速。

### 4.5 组织成员的发现：保持串行兜底

组织内成员**不进入**竞速策略，维持现有恢复路径（本地缓存 → gossip → DHT → org-recovery）。理由：

- 组织侧已有 K 副本、组织级私有 DHT（[p2p-messages §15](p2p-messages)）、org-recovery 三层冗余，失联是软性的；
- 组织成员集合远大于好友集，全员竞速的 DHT 查询成本不可忽略；
- 组织内成员间的 1:1 DM 若体验受损明显，可将"同组织好友"（已是好友且同组织）归入优先类目——好友身份已提供 peerId，天然兼容。此为默认行为，无需额外配置。

### 4.6 relay 预约与电路地址捎带（承重墙 + 零实现）

§2.1 已论证：蜂窝 CGNAT 下入站不可达，**DHT 记录中只有直连地址等于没有地址**。

**代码现状**：`relay_client` 已挂载（`behaviour.rs:238`）但零使用——无预约、无 circuit 地址监听、无 `relay::client::Event` 处理。relay server 端配置完整（`RELAY_MAX_RESERVATIONS = 15`、`RELAY_DEFAULT_DURATION_LIMIT_SECS = 2h` 等常量已定义）。**relay 客户端预约是从零实现的功能**。

#### 4.6.1 relay 预约设计

```
┌──────────────────────────────────────────────────────┐
│                  relay 预约生命周期                     │
│                                                      │
│  启动/切网 → 选择 relay 候选 → 拨号 → 监听 circuit    │
│      ↑                                    │          │
│      │                            ReservationReqAccepted
│      │                                    │          │
│      │                            获得电路地址：        │
│      │                            /p2p/<relay>/p2p-circuit
│      │                                    │          │
│      │                            加入 announce 地址列表 │
│      │                                    │          │
│      └──── 预约过期前续期 / 连接断开重选 ←──┘          │
└──────────────────────────────────────────────────────┘
```

**relay 候选选择策略**：
1. 从 `OverlayPeerStore` 中选择**活跃度高**（`PeerActivityStore` 打分靠前）且**已连接**的 peer；
2. 优先选择 relay server 已启用的 peer（通过 identify 协议清单判断：`/libp2p/circuit/relay/0.2.0/hop`）；
3. 同等条件下优先**优先类目 peer**（自设备、好友）与组织成员——中继沿信任线互助，天然抗滥用；
4. 最多同时维护 2 个 relay 预约（1 主 1 备）；
5. 移动端（Client 模式）也应维护 relay 预约——预约是出站操作，不受 CGNAT 限制。

**relay 供给模式**：信任线互助 + 公共基础节点（§4.7）双轨。桌面端默认开启 relay server，移动端强制关闭（见 §7.2 `enable_relay_server`）。rust-libp2p relay 无应用层 ACL 钩子，任何发现地址的 libp2p 节点都可请求预约——滥用边界由预约限额控制（15 预约 × 2h × 256MiB，`constants.rs` 已定义），接受此有界暴露。不做任何激励机制（设计铁则：无币非盈利）。

**预约建立流程**：

```rust
// 新增：relay 预约管理（建议新文件 p2p/relay_manager.rs）

/// relay 预约状态
pub struct RelayReservation {
    /// relay 节点的 peerId
    pub relay_peer: PeerId,
    /// 获得的电路地址（含 /p2p-circuit 后缀）
    pub circuit_addr: Multiaddr,
    /// 预约过期时间（从 ReservationReqAccepted 事件中获取）
    pub expires_at: std::time::Instant,
}

impl<S: StorageBackend> EventLoop<S> {
    /// 尝试向指定 relay peer 建立预约。
    /// 在已连接的基础上，发起 circuit 监听。
    pub(super) fn request_relay_reservation(&mut self, relay_peer: PeerId) {
        let circuit_addr = /* relay peer 的已知地址 */ ;
        // 关键：在 relay 地址上追加 /p2p-circuit 并监听
        let listen_addr = circuit_addr
            .with(libp2p::multiaddr::Protocol::P2pCircuit);
        if let Err(e) = self.swarm.listen_on(listen_addr) {
            self.emit(P2pEvent::Warning(format!("relay listen failed: {e}")));
        }
    }
}
```

**`relay::client::Event` 处理**（`swarm_events.rs` 新增分支）：

```rust
SparkBehaviourEvent::RelayClient(relay::client::Event::ReservationReqAccepted {
    relay_peer_id,
    renewal,
    ..
}) => {
    // 预约成功：构造电路地址，加入 announce 地址列表
    // 触发 announce 重发布（地址列表变化了）
    let _ = self.publish_announce();
    // 同时触发 DHT 重发
    self.publish_node_presence_record();
}
```

**announce 地址列表组装**（`announce.rs` / `event_loop.rs` 修改）：

```rust
// event_loop.rs listen_addr_strings 扩展
pub(super) fn listen_addr_strings(&self) -> Vec<String> {
    let listeners: Vec<Multiaddr> = self.swarm.listeners().cloned().collect();
    let interfaces = local_interfaces();
    let mut addrs: Vec<String> = expand_wildcard_listeners(&listeners, &interfaces)
        .into_iter()
        .chain(self.swarm.external_addresses().cloned())
        .map(|addr| addr.to_string())
        .collect();
    // 追加 relay 电路地址（格式：/p2p/<relayPeer>/p2p-circuit）
    for reservation in &self.relay_reservations {
        addrs.push(reservation.circuit_addr.to_string());
    }
    addrs
}
```

电路地址在 announce 中的完整形式（`/ip4/1.2.3.4/tcp/15002/p2p/<relayPeer>/p2p-circuit`）已经包含 relay 的完整地址信息，对端可直接拨号——libp2p 的 relay transport 会自动识别 `p2p-circuit` 协议段并走电路中继。

#### 4.6.2 relay 预约的维护

| 事件 | 动作 |
|---|---|
| 启动完成 | 从邻居池选 relay 候选，建立预约 |
| 网络切换 | 旧预约随连接失效；重选 relay 候选（可能需先重拨邻居），重建预约 |
| `ReservationReqAccepted` | 更新 `relay_reservations`，触发 announce + DHT 重发 |
| relay 连接断开 | 从 `relay_reservations` 移除，选择新候选重建 |
| 预约即将过期（剩余 < 1/4 TTL） | 自动续期（重新发起预约请求） |
| 新邻居连接建立 | 若当前预约数 < 2，考虑将其作为候选 |

#### 4.6.3 拨号侧策略：IPv6 优先

对端从 DHT 记录或邻居池拿到地址列表后，按 **IPv6 直连 → IPv4 直连 → 电路中继** 三档排序拨号。

**IPv6 优先的论证**（国内移动网络实测背景）：

1. **IPv6 是移动端之间唯一直连的可能**：双方都在蜂窝网时 IPv4 是双 CGNAT（入站双向不通，直连数学上不可能）；IPv6 无 NAT，dcutr 同时发包即可建立防火墙状态放行回程。好友手机 ↔ 好友手机是 DM 的长期主场景，此路径只有 IPv6 可达；
2. **IPv6 打洞无需猜端口**：IPv4 CGNAT 打洞需预测端口映射（对称型 NAT 基本无解），IPv6 无映射层，dcutr 成功率结构性更高（§11）；
3. **桌面端家宽 IPv6 入站通常更宽松**：家用路由器 IPv6 防火墙策略普遍比 IPv4 NAT 宽松，手机 → 桌面的 IPv6 直连成功率可观；
4. **覆盖率**：国内三大运营商 4G/5G 均分配全球可路由 IPv6（GUA），家庭宽带普遍下发 /60 前缀，双栈下 IPv6 覆盖率与 IPv4 基本持平。

**两条边界**：

- **IPv6 优先 ≠ 防火墙穿透**：蜂窝 IPv6 的状态防火墙仍拦未经请求的入站，relay 保底路径不变——IPv6 优先提升的是 dcutr 升级与直连的概率；
- **不严格串行**：残损 IPv6 网络（老路由器、企业 WiFi）存在，采用 Happy Eyeballs 式竞速——libp2p 拨号自带并发因子（默认 8），排序只决定尝试顺序；`PeerActivityStore` 记录每个地址的成败，上次成功的协议族下次排最前（阶段 B 细化）。

```rust
// peer_targets.rs 修改：地址排序（IPv6 直连 > IPv4 直连 > 电路中继）
fn sort_addresses(addrs: Vec<Multiaddr>) -> Vec<Multiaddr> {
    fn rank(a: &Multiaddr) -> u8 {
        if a.iter().any(|p| matches!(p, Protocol::P2pCircuit)) {
            2 // 电路中继兜底
        } else if a.iter().any(|p| matches!(p, Protocol::Ip6(_))) {
            0 // IPv6 直连优先
        } else {
            1 // IPv4 直连次之
        }
    }
    let mut addrs = addrs;
    addrs.sort_by_key(rank);
    addrs
}
```

**发布侧同步**：`listen_addr_strings` 组装的 announce 地址列表同样按此排序——`prepare_publish_addresses` 截断前 20 条时保留顺序，IPv6 在前保证对端优先拿到可达性最高的地址。

### 4.7 公共基础节点

DHT 与 relay 的可用性最终依赖"网络里有多少长期在线的 Server 节点"。本方案定义**公共基础节点**角色，三合一承担：

| 职责 | 配置 | 服务的场景 |
|---|---|---|
| DHT Server | `DhtMode::Server` | 全部 DHT 查询/写入的路由与存储 |
| relay server | `enable_relay_server: true` | 冷启动设备（无好友在线）的电路中继 |
| bootstrap | 地址随邀请码/文档分发 | 全新节点的 Kad 路由表播种 |

- **不可信、可替换**（设计铁则：公共组件必须不可信化）：只见密文与哈希 key，作恶上限是拒绝服务，由多节点冗余缓解；
- **供给形式**：社区志愿者节点 + 各组织自己的常开桌面机（组织桌面成员默认就是 DHT Server + relay server，天然贡献容量）；
- 与《自认证组织寻址》§13.4 遗留决策点"最小公共基础设施供给"是**同一决策**，合并处理；
- **冷启动兜底**：全新设备若无任何好友在线，经 bootstrap 节点入 DHT 后即能查询任何已发布记录的 peer——公共基础节点只需保证"DHT 网不断"，不需要了解任何用户关系。

### 4.8 竞速状态机

对端竞速过程需要跟踪状态，避免重复查询和无限重试：

```rust
/// 优先类目 peer 的重新发现状态
pub enum RediscoveryState {
    /// 未在重新发现（连接正常或未触发）
    Idle,
    /// 竞速中：本地拨号 + DHT 查询并行
    Racing {
        /// 竞速开始时间
        started_at: i64,
        /// DHT 查询的 QueryId（用于匹配结果）
        dht_query_id: Option<kad::QueryId>,
    },
    /// DHT 未命中，退避等待下一次重试
    Backoff {
        /// 下一次重试时间
        next_retry_at: i64,
        /// 已连续失败次数
        failures: u32,
    },
    /// 已标记为 offline（连续失败超过上限）
    Offline,
}
```

状态转换：

```
ConnectionClosed(priority peer)
  → Idle → Racing { 并行A 拨号 + 并行B DHT 查询 }
    ├→ 并行A 成功（ConnectionEstablished）→ Idle
    ├→ 并行B 命中 → 拨号 → ConnectionEstablished → 三层确认 → Idle
    ├→ 并行B 未命中 → Backoff { next_retry = now + backoff(failures) }
    │    └→ tick 检查到期 → Racing（重新竞速）
    └→ Backoff 连续 5 次 → Offline（停止重试，等待对方主动重连或用户手动操作）
```

退避间隔：`backoff(failures) = min(2^failures, 10) minutes`，即 1/2/4/8/10/10... 分钟。

---

## 5. 安全性

### 5.1 威胁模型

| 威胁 | 分析 | 缓解 |
|---|---|---|
| DHT 投毒（伪造 node-announce） | 记录经 Ed25519 签名，攻击者无 peer 私钥无法伪造 | 复用现有 node-announce 验签体系（[p2p-messages §5.3](p2p-messages)）；发现后走三层确认 |
| 电路地址指向恶意 relay | 电路地址中的 relay PeerId 由记录签名保护，无法被替换 | relay 只见 noise 密文，不可读内容；即使恶意也只能拒绝服务，由多 relay 冗余缓解 |
| relay 节点作恶 | relay 可见加密流量元数据（连接时长、流量大小） | relay 不可读内容（noise 加密）；多 relay 轮换降低单 relay 观测窗口；relay 是社区公共组件，可替换 |

### 5.2 隐私考量

| 考量 | 分析 |
|---|---|
| DHT 查询泄露"某 peer 在线" | 查询 `H("spark:node:" + peerId)` 可被 DHT 邻居观察到。但 PeerId 在 libp2p 握手阶段本就公开，此查询不泄露额外信息 |
| 社交图谱元数据 | 优先类目扩展到好友后，长期查询模式理论上可被 DHT 邻居做相关性分析（"哪些 peerId 常被同一来源查询"）。缓解：查询仅在断开时触发、频次低；查询来源经 DHT 多跳转发、归因困难；但无法完全消除，诚实记录 |
| 蜂窝地址暴露 | 新 multiaddr 写入 DHT 记录，任何查询者可见。与其他 P2P 网络 DHT 行为一致；运营商级 IP 归属粒度太粗，无法定位个人 |
| 优先类目关系泄露 | 不泄露。DHT 查询不体现查询者与被查询者的关系；`priority_peers` 集合仅存本地 |
| "完全私有"档位 | 开 `DhtMode::Off` 的好友/自设备不发布公共 DHT 记录，竞速自然失效，降级为现有路径（直连缓存 + relay + 手动重连）。这是用户主动的隐私选择，不做绕过 |

---

## 6. 实施路径

### 阶段 A：核心重新寻址链路

按依赖关系拆分为四个工作包，可并行推进 WP1 与 WP2：

#### WP1：relay 客户端预约（前置，零实现）

> 预估工作量：2–3 天。这是整个方案的承重墙，且是从零实现。

1. `p2p/relay_manager.rs`（新文件）：relay 候选选择（优先信任线节点）、预约请求、预约状态管理
2. `swarm_events.rs`：`SparkBehaviourEvent::RelayClient` 事件处理（`ReservationReqAccepted` / `ReservationReqFailed` / `ReservationReqDenied`）
3. `event_loop.rs`：`relay_reservations: Vec<RelayReservation>` 状态字段；`listen_addr_strings` 追加电路地址
4. `tick.rs`：预约失效重选。**注**：rust-libp2p relay client 在 circuit listener 存活期间会**自动续期**预约，tick 无需实现续期逻辑，只需在 `ReservationReqFailed`/连接断开时移除并重选候选——工作量比预估小
5. **地址过滤**：`listen_addr_strings` 组装时剔除 IPv6 link-local（`fe80::/10`，仅链路本地有效）——避免向 gossip/DHT 发布无意义地址；私有 IPv4（`192.168.0.0/16` 等）保留，同 LAN 场景有用
5. `behaviour.rs`：relay server 按 `enable_relay_server` 配置条件挂载（`Toggle<relay::Behaviour>`），移动端关闭
6. `constants.rs`：`RELAY_RESERVATION_TARGET = 2`（主备各一）、`RELAY_RENEWAL_THRESHOLD_SECS = 1800`（剩余 30min 续期）

**验收**：两个本地节点，A 经 relay B 建立预约后，C 通过电路地址 `/p2p/B/p2p-circuit` 能连通 A。

#### WP2：DHT 事件驱动重发 + NetworkChange 命令

> 预估工作量：1–2 天。依赖 WP1（电路地址需包含在重发内容中）。

1. `api.rs`：`Command::NetworkChanged` 变体
2. `swarm_events.rs`：`ExternalAddrConfirmed` 追加 `publish_node_presence_record` 调用
3. `event_loop.rs`：debounce 计时器状态（`pending_network_change: Option<Instant>`）
4. `tick.rs`：debounce 到期检查 → 执行重发布
5. `P2pConfig`：`dht_republish_interval_ticks: Option<u64>` 覆盖项（移动端传 120 = 2h）
6. **协议规格同步**（"先规格后实现"纪律）：announce 携带 circuit 地址是内容扩展而非格式变更（签名结构与键序不变，无需新 golden vectors），但仍需在 [p2p-messages](p2p-messages) §5.1 补一句地址列表可含 `/p2p-circuit` 中继地址、§13.2 注明事件驱动重发路径、§17 速查表登记新常量——规格先行，实现随后

**验收**：手动修改节点监听地址后，5s 内 DHT 记录包含新地址。

#### WP3：优先类目集合与竞速

> 预估工作量：2–3 天。依赖 WP2（DHT 查询路径可用）。

1. `p2p/priority_peers.rs`（新文件）：`PriorityPeerStore` 实现（sled 持久化）
2. `p2p/host.rs`：`P2pHost` trait 新增 `is_priority_peer` 方法
3. `kernel/host.rs`：`P2pHost` 实现中桥接 `PriorityPeerStore`
4. `swarm_events.rs`：`ConnectionClosed` 分支中检查 `is_priority_peer`，触发竞速
5. `dht.rs`：`confirm_dht_node_record` 新增"未连接先拨号"分支；`pending_rediscovery_confirm` 暂存
6. `event_loop.rs`：`rediscovery_states: HashMap<PeerId, RediscoveryState>` 状态管理
7. `tick.rs`：Backoff 到期检查 → 重新竞速
8. `kernel/contact_ops.rs` / `kernel/inbound_dm/friend.rs`：好友确认/删除/拉黑钩子维护 `PriorityPeerStore`
9. **DM 拨号目标合并邻居池地址**（关键接缝）：现有 DM 发送路径的 `PeerNodeInfo` 仅从 `FriendRecord.peer`（加好友时刻的静态地址）装配，`build_dial_targets` 不查邻居池——竞速写入 `OverlayPeerStore` 的新地址 DM 拨号看不到。已连接时 `dm_direct` 短路直发不受影响，但"断连时立即发消息"会用旧地址拨号失败。修补：新增统一的 `resolve_peer_node_info(peer_id)` 装配点——邻居池最新地址在前（已经过 IPv6 优先排序）、`FriendRecord.peer` 静态地址兜底去重，DM/自设备同步等所有 `dm_direct` 调用方改走此装配点

**验收**：两个节点建立好友关系后，模拟 A 地址变化，B 在 60s 内通过 DHT 竞速恢复连接。

#### WP4：壳层网络事件

> 预估工作量：1–2 天（Android）。依赖 WP2（`NetworkChanged` 命令可用）。

1. Android：`ConnectivityManager.NetworkCallback` 封装为 Tauri plugin
2. iOS：`NWPathMonitor` + 前台恢复事件（iOS 壳启动后）
3. Desktop：可选——`ExternalAddrConfirmed` 已覆盖大部分场景，壳层网络变化可作为补充
4. 移动端构建配置：强制 `DhtMode::Client`

**验收**：Android 真机 WiFi → 蜂窝切换后 10s 内完成 DHT 重发布。

### 阶段 A 总验收标准

- 手机 WiFi → 蜂窝切换后，**主动重连路径** ≤10s 恢复（桌面地址缓存有效时）
- **DHT 竞速路径** ≤60s 恢复（双方地址均变化时）
- 蜂窝 CGNAT 场景下恢复经 relay 电路地址达成，非直连
- 连接恢复走完整三层身份确认，无跳过验签
- 全部 488+ 现有测试无回归

### 阶段 B：精细化（非阻塞，阶段 A 验收后迭代）

1. **dcutr 接入**：电路连接建立后自动尝试打洞升级为直连
2. **自适应重发布间隔**：根据网络切换频率动态调整（频繁切换 → 临时缩短间隔）
3. **DHT 查询结果缓存优化**：延长 peer 地址在 PeerStore 中的 TTL，减少重复查询
4. **账号级 rendezvous 目录**：`key = sha256("spark:devices:" + rootId)`，根密钥签名的设备目录记录，一次查询发现全部在线自设备，替代逐 peerId 查询。注意 Kad 同 key 多发布者互相覆盖（last-writer-wins），目录记录需 seq 合并机制

---

## 7. 常量与配置

### 7.1 新增常量（`constants.rs`）

```rust
/// 网络切换 debounce（5s）。
pub const NETWORK_CHANGE_DEBOUNCE_MS: i64 = 5_000;

/// 移动端 DHT 周期重发间隔（keepalive tick 计数：120 tick ≈ 2h）。
pub const DHT_MOBILE_REPUBLISH_TICKS: u64 = 120;

/// 优先类目 DHT 竞速连续失败上限（标记 offline）。
pub const REDISCOVERY_MAX_FAILURES: u32 = 5;

/// 优先类目 DHT 竞速退避上限（10 min）。
pub const REDISCOVERY_BACKOFF_MAX_MS: i64 = 10 * 60_000;

/// relay 预约目标数（1 主 1 备）。
pub const RELAY_RESERVATION_TARGET: usize = 2;

/// relay 预约续期阈值（剩余不足 30 min 时续期）。
pub const RELAY_RENEWAL_THRESHOLD_SECS: u64 = 30 * 60;

/// 优先类目 peer 集合的 sled 存储键。
pub const P2P_PRIORITY_PEERS_KEY: &str = "p2p:priority-peers";
```

### 7.2 配置项（`P2pConfig`）

```rust
/// DHT 周期重发间隔覆盖（tick 计数；None = 默认 240 = 4h，移动端传 120 = 2h）。
pub dht_republish_ticks: Option<u64>,

/// 是否启用 relay server（接受他人预约）。桌面默认 true；移动端强制 false
/// （节省流量与电量，移动端只作 relay client）。
pub enable_relay_server: bool,
```

### 7.3 参数速查

| 参数 | 值 | 说明 |
|---|---|---|
| 网络切换 debounce | 5 s | 避免短时间多次切换导致的重复发布 |
| 移动端 DHT 周期重发 | 2 h（120 tick） | 蜂窝地址池与 CGNAT 绑定回收更频繁 |
| 桌面端 DHT 周期重发 | 4 h（240 tick） | 现有值不变 |
| 优先类目断开触发竞速 | 立即（0 s） | 本地拨号与 DHT 查询并行发起 |
| 组织成员断开触发 DHT 查询 | 连接断开 + 30 s | 维持现有串行兜底口径 |
| DHT 查询失败退避 | 1/2/4/8/10 min（指数，上限 10 min） | 连续 5 次标记 offline |
| relay 预约目标 | 2（1 主 1 备） | 移动端也应维护 |
| relay 预约续期阈值 | 剩余 < 30 min | 自动续期 |
| 移动端 DhtMode | `Client` | 只查询和发布自身记录，不参与路由 |

---

## 8. 与现有模块的映射

### 8.1 新增文件

| 文件 | 职责 |
|---|---|
| `code/core/src/p2p/relay_manager.rs` | relay 候选选择、预约请求、预约状态管理、`relay::client::Event` 处理 |
| `code/core/src/p2p/priority_peers.rs` | `PriorityPeerStore`（sled 持久化的优先类目 peer 集合） |

### 8.2 修改文件

| 文件 | 变更 |
|---|---|
| `code/core/src/p2p/node/dht.rs` | `confirm_dht_node_record` 新增"未连接先拨号"分支；新增 `pending_rediscovery_confirm` 暂存 |
| `code/core/src/p2p/node/swarm_events.rs` | `ExternalAddrConfirmed` 追加 DHT 重发；`ConnectionClosed` 新增优先类目竞速触发；新增 `RelayClient` 事件分支；`ConnectionEstablished` 新增 rediscovery 确认完成 |
| `code/core/src/p2p/node/tick.rs` | 新增：debounce 到期检查、relay 预约过期检查、竞速 Backoff 到期检查 |
| `code/core/src/p2p/node/event_loop.rs` | 新增状态字段：`relay_reservations`、`rediscovery_states`、`pending_network_change`、`pending_rediscovery_confirm`；`listen_addr_strings` 追加电路地址 |
| `code/core/src/p2p/node/api.rs` | `Command::NetworkChanged` 变体；`P2pNode::network_changed()` 公开方法 |
| `code/core/src/p2p/node/mod.rs` | `P2pConfig` 新增 `dht_republish_ticks` 覆盖项 |
| `code/core/src/p2p/host.rs` | `P2pHost` trait 新增 `is_priority_peer` 方法 |
| `code/core/src/p2p/constants.rs` | 新增 §7.1 全部常量 |
| `code/core/src/p2p/announce.rs` | 不变（签名结构不变，仅 `listen_addr_strings` 返回的地址内容扩充） |
| `code/core/src/p2p/peer_targets.rs` | 地址排序：直连地址在前、circuit 地址在后 |
| `code/core/src/p2p/behaviour.rs` | relay server 改为 `Toggle<relay::Behaviour>`，按 `enable_relay_server` 条件挂载（§7.2） |
| `code/core/src/kernel/host.rs` | `P2pHost::is_priority_peer` 实现（桥接 `PriorityPeerStore`）；`PriorityPeerStore` 持有与持久化 |
| `code/core/src/kernel/contact_ops.rs` | 自设备配对完成回调 → `PriorityPeerStore::add` |
| `code/core/src/kernel/inbound_dm/friend.rs` | 好友确认/删除/拉黑回调 → `PriorityPeerStore::add`/`remove` |
| `code/app/` (Tauri 壳) | Android：`ConnectivityManager.NetworkCallback` plugin；iOS：`NWPathMonitor` + 前台恢复事件；移动端 `DhtMode::Client` 强制配置 |

### 8.3 不变文件

| 文件 | 说明 |
|---|---|
| `code/core/src/p2p/challenge.rs` | 三层确认逻辑不变 |
| `code/core/src/p2p/envelope.rs` | 信封签名不变 |
| `code/core/src/p2p/overlay_store.rs` | 邻居池结构不变 |

---

## 9. 测试计划

### 9.1 单元测试

| 测试 | 文件 | 验证点 |
|---|---|---|
| `relay_reservation_lifecycle` | `relay_manager.rs` | 候选选择 → 预约请求 → 事件处理 → 状态更新 |
| `circuit_addr_in_announce` | `event_loop.rs` | `listen_addr_strings` 包含电路地址 |
| `priority_peer_store_crud` | `priority_peers.rs` | add/remove/is_priority/list + sled 持久化往返 |
| `rediscovery_backoff_schedule` | `tick.rs` | 退避间隔 1/2/4/8/10 正确递增 |
| `address_sort_ipv6_first` | `peer_targets.rs` | 排序为 IPv6 直连 → IPv4 直连 → 电路中继 |

### 9.2 集成测试（`code/core/tests/`）

| 测试 | 验证点 |
|---|---|
| `p2p_relay_reservation` | A 经 B 建立预约后，C 通过电路地址连通 A |
| `p2p_dht_event_republish` | 地址变化后 5s 内 DHT 记录包含新地址（不等 4h 周期） |
| `p2p_priority_rediscovery` | A/B 好友关系 → A 地址变化 → B 竞速恢复连接（≤60s） |
| `p2p_priority_rediscovery_offline` | A 长期不在线 → B 连续 5 次未命中后标记 offline |
| `p2p_non_priority_no_race` | 非优先类目 peer 断开不触发竞速 |

### 9.3 真机验证（阶段 A 验收）

1. Android 手机 + PC 互加好友
2. 手机 WiFi 下正常收发消息
3. 手机切到 4G/5G
4. 验证：10s 内恢复（主动重连路径）或 60s 内恢复（DHT 竞速路径）
5. 验证：消息收发正常，三层确认日志完整

---

## 10. 已决问题与设计决策记录

本节记录评审中提出并已裁决的问题，裁决结论已并入正文对应章节。

| # | 问题 | 裁决 | 落点 |
|---|---|---|---|
| 1 | **DHT Server 节点供给**（移动端全 Client，Server 不足则 DHT 瘫痪） | 定义**公共基础节点**角色（DHT Server + relay server + bootstrap 三合一），社区志愿者 + 组织常开桌面机供给；与《自认证寻址》§13.4 合并为同一决策 | §4.7 |
| 2 | **切网后路由表冷启动窗口**（连接全断，首个 DHT 操作需临时重拨） | 预热拨号塞进 debounce 窗口：切网即重拨活跃度最高的 3 个 DHT 节点（幂等、不 debounce），5s 后发布时走热连接；预估拨号 1–2s + 查询 1–3s，远在 60s 验收预算内 | §4.1.2 ⑥ |
| 3 | **多设备查询竞争**（3+ 台设备同时竞速同一 peer，查询冗余） | **不处理，有意保留**：查询幂等只读、成本极低；冗余提高恢复概率；协调机制的协议成本高于省下的查询 | §4.3 设计决策 |
| 4 | **rendezvous 目录的冲突合并**（同 key 多发布者互相覆盖） | 降为**非必需增强**：全新设备主路径是"助记词/二维码恢复身份 → 扫名片重新配对"（已实现）；目录策略定为读-合并-递增-发布（seq 单调、条目 30 天 TTL），偶发覆盖下个发布周期自愈；维持阶段 B | §6 阶段 B |
| 5 | **与组织级私有 DHT 的关系**（组织成员新地址是否同步进私有 DHT） | **不新增同步动作，但地址会自然流入**：重连后 nodeInfoClaim 捎带自动携带新地址，网关按既有周期重发成员提示，私有 DHT 记录随之更新；代价是最多滞后一个网关重发周期，组织软性恢复场景可接受；组织侧零改动 | §4.1.2 末 |
| 6 | **relay 供给与激励**（移动端当中继烧流量；relay 无 ACL 可被白嫖） | 新增 `enable_relay_server`（桌面 true / 移动端 false）；供给走信任线互助 + 公共基础节点；滥用边界由预约限额（15 × 2h × 256MiB）兜底；不做激励机制 | §4.6.1、§7.2 |
| 7 | **拨号协议族优先级**（国内移动网络普遍具备 IPv6） | **IPv6 直连 → IPv4 直连 → 电路中继**三档排序：双蜂窝场景 IPv6 是唯一直连可能（IPv4 双 CGNAT 数学上不可达），且 IPv6 打洞无需猜端口；Happy Eyeballs 竞速防残损 IPv6 网络，上次成功协议族优先（阶段 B） | §4.6.3 |

## 11. 遗留观察项

以下为实施过程中需实测验证、暂不阻塞开发的事项：

1. **dcutr 打洞成功率**：CGNAT 只作用于 IPv4；蜂窝 IPv6 不做 NAT（地址全球可路由），但运营商普遍部署状态防火墙拦截入站。机制差异带来一个有利推论：**IPv6 打洞不需要猜端口映射**——双方同时向对方发包即可建立防火墙状态放行回程，蜂窝 IPv6 下的 dcutr 成功率理论上明显高于 IPv4 CGNAT。阶段 B 接入后真机实测各运营商表现。**裁决（2026-08）：dcutr 是尽力升级，打洞失败时电路中继保底，连接照样可用——成功率高低只影响体验（少走一跳），不影响功能正确性**；
2. **公共基础节点的供给规模**：首个运营性指标——网络需要多少常开 Server 节点才能保证 DHT 查询 P99 < 5s。**暂缓，待真实用户量下观测后再定供给策略**。
