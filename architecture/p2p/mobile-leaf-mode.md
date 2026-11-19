# 移动端叶子模式实施设计（Mobile Leaf Mode）

> 状态：**设计定稿待评审（2026-09-01，系统架构师）**
> 上游产品文档：[mobile-leaf-mode](../../product/mobile-leaf-mode.md)（决策点已拍板）
> 关联：[connection-policy](connection-policy.md)、[org-data-sync](../sync/org-data-sync.md)、
> `p2p-netstack`（已迁 code 仓库 docs/protocol/foundation/p2p/）（协议守护视角登记见 §9）。

## 1. 问题与目标

移动端当前运行全协议栈（kad 托管/发布、gossipsub mesh、node-announce、
peer-exchange、overlay 邻居池），付出电量/CPU/复杂度成本却对网络贡献近零。
目标：**手机只消费不服务**——自设备空间多连接、组织空间单连接，传输层与
协议线形零变更。

## 2. 原则（承接产品文档 §2 已拍板项）

1. 叶子 = 只消费不服务；「参与网络构建」= 服务他人，全砍；「client 消费」= 保留；
2. 自设备空间多连接、组织空间单连接；
3. 传输层不动（noise + yamux + 既有协议处理器）；
4. 手机保留监听与 relay client；Android/iOS 同模式。

## 3. 节点形态：`leaf` 配置

`P2pConfig` 新增 `leaf_mode: bool`（**Android/iOS 默认 true，桌面默认 false**）。

| 组件 | leaf 关闭 | leaf 保留 | 说明 |
|---|---|---|---|
| kad | 路由表托管 / `seed_kad_routing` / bootstrap / 记录发布（node presence / org provide） | **kad `Mode::Client` 一次性查询** | libp2p-kad 原生 client 模式：只发查询、不应答、不入他人路由表 |
| gossipsub | mesh 订阅、node-announce 发布、OrgSynced announce 类广播 | — | 叶子上没有要广播的对象 |
| peer-exchange | 请求与应答 | — | 邻居池对叶子无意义 |
| overlay 邻居池维护 / 孤岛自举 | 全部 | — | 连接目标来自设备记录与成员表 |
| mDNS | — | **保留** | 局域网发现，零成本 |
| relay | — | **client 预约**（沿用现有） | NAT 承重墙 |
| 监听 | — | **保留**（15002） | 自 PC 反拨 |
| 直连协议（dm/pdsync/orgsync/orgq/feed-blob/rr） | — | **全部保留** | 应用层不动 |
| 懒拨号 | 组织向周期类拨号残留 | 发送时/登录时/网络恢复时拨一次 | 沿用 connection-policy |

**配置面**：壳层 `lib.rs` 按平台注入（移动端 `leaf_mode: true`），内核默认
false 保桌面行为；`leaf_mode` 不进协议、不进存储键（节点形态是本地行为，
对端无感）。

## 4. 自设备空间：多连接发现链

沿用产品文档 §3.1，落点为统一候选竞速（替代自设备路径上的 overlay/DHT 依赖）：

```
设备记录缓存地址（PeerRef.addresses，QR 配对/历史沉淀）
  → mDNS（同 LAN 即合）
  → 一次性 kad 查询 spark:node:{peerId}（client 模式；PC 照常发布存在记录）
  → relay 预约地址（对方公布的 p2p-circuit）
```

- 实现位置：`kernel/org_sync/tick.rs::self_hello_now` 的 `resolve_self_device_peer`
  与 `p2p/peer_targets.rs::build_dial_targets` 已具备多级地址序，叶子下只是
  去掉了 overlay 邻居池这一候选源；
- 多连接维护：自设备连接集沿用 `self_device_links`，自设备写入触发即时 hello
  （watchdog + HELLO_REQUEST_KEY）语义不变；
- 自设备全部离线：写入本地排队（既有语义）。

## 5. 组织空间：单连接 + 目标选择

- 连接目标排序（产品已拍板）：**网关活跃集 → 数据账号（按需查询时）→
  任一最近在线成员**；成员表（all-members 集合）为全员同步数据，手机读本地
  副本即可选人，无需任何发现协议；
- 连接管理：`leaf_org_link: Option<PeerId>`——建立一条后保持；断开或对端
  不可用时按下序换候选；**仅在发送/登录/网络恢复事件时拨一次**（懒连接），
  无周期补拨；
- 网关活跃集的选择用于离线暂存/地址发布场景；日常 orgsync 流量对任一在线
  成员 PC 即可（§3.2 已澄清：orgsync 是成员间点对点协议，不需要正式网关）。

## 6. 离线路径结论（产品 §6.1 待验证项，已查实）

查证 `code/core/src/dm_offline/service.rs` + `kernel/dm_delivery/spawn.rs::enqueue_pending`：

- **chat/feed 消息**：投递失败即入 `dm:pending:`（个人/组织两空间，按收件人
  rootId 键控）——**覆盖**，自设备消息离线可经暂存收敛；
- **pdsync / orgsync 集合数据**：推送失败**不入** pending（无 enqueue 调用点），
  目前完全依赖反熵重推（对端上线后收敛，零丢失）。

**L4 落地（本方案采纳）**：把 enqueue 平移到 pdsync/orgsync 推送失败点——
机制现成（pending 键控按 rootId，flush_pending 在连接恢复时重发合入），
改动收敛为「推送失败点挂 enqueue + flush 路径放行自 rootId / org 成员信封」。
覆盖后：**单 PC 用户离线期间个人域同步经暂存续命**（产品 ① 的最终形态）。

## 7. 配置面与壳层接线

- `app/src-tauri/src/lib.rs`：移动端 cfg 注入 `leaf_mode: true`（与现有
  `enable_relay_server: false`、`DHT_MOBILE_REPUBLISH_TICKS` 同处注入）；
- 桌面/开发联调可显式 `SPARK_LEAF=1` 覆盖（多实例测试叶子行为用）。

## 8. 实施拆分

| 步 | 内容 | 落点 |
|---|---|---|
| L1 | `leaf_mode` 配置 + kad Mode::Client + gossipsub/announce/peer-exchange/overlay 关闭 + shell 注入 | `p2p/behaviour.rs`、`p2p/node/mod.rs`、`p2p/node/dht.rs`、`app/src-tauri/src/lib.rs` |
| L2 | 自设备候选竞速去掉 overlay 邻居池源；mDNS→一次性查询→relay 序固化 | `kernel/org_sync/tick.rs`、`p2p/peer_targets.rs` |
| L3 | 组织单连接管理（目标排序、断开换优、事件驱动重连） | `kernel/org_sync/`、`p2p/node/event_loop.rs` |
| L4 | pdsync/orgsync 推送失败入 pending + flush 放行（§6） | `kernel/dm_delivery/`、`kernel/org_sync/` |
| L5 | 测试与真机验收（§10） | `code/core/tests` + 真机 |

## 9. 协议守护视角

- **零线形变更**：无新信封、无字段变更；叶子差异全在节点行为层（本地配置）；
- 需登记的行为差异：`protocol/p2p/p2p-netstack.md` 增补一节——leaf 节点
  不出现 kad 路由/发布、gossipsub、peer-exchange 流量（对端互操作无影响，
  但流量画像文档需同步），随 L1 落地时由协议守护补登。

## 10. 风险与验收

| 风险 | 缓解 |
|---|---|
| 单连接脆弱 | 断开即换次优候选；发送/打开应用/网络恢复触发重连；自设备空间本身多连接 |
| 无自 PC 时个人域延迟 | L4 暂存覆盖后离线可同步；最差 = 排队收敛，零丢失 |
| relay 不可用时蜂窝不可达 | 与现状一致（relay 是唯一 NAT 通道），无回归 |

验收：
1. 叶子节点启动后 kad 路由表空、无 announce/peer-exchange 流量（日志断言 + 抓包画像）；
2. 自 PC 在线：全量同步；无自 PC：经任一成员 PC 完成组织写入/查询/收消息；
3. 自 PC 离线：L4 覆盖后个人域离线可同步（否则排队收敛，零丢失）；
4. 手机待机 CPU/流量不高于叶子前基线（真机实测对比，CPU 已归零基线则以流量/功耗为主指标）。

## 附：市场索引通道替换（2026-09-01 追加，产品已拍板）

插件市场索引不再依赖 gossipsub 订阅到达叶子，改走**数据同步分发**：

- **`mkt:ann:` 注册为 pdsync 类目**（pdsync.rs CATEGORIES；计数键 `mkt:ann-count` 等连字符键不匹配前缀、天然排除；
- 公告自含签名+PoW 为公开数据，推送走明文豁免（`classify_for_push` Plain，plugin-dist §8）；
- **灰度**：推送侧按对端 hello 声明门控——未声明 `mkt:ann` 的对端不推该类目（防老端白名单拒收整批）；
- 公告持久化改受管写（带 pmeta，pdsync 折叠/增量可见）；存量裸写记录由后续公告自然补齐；
- leaf 三 topic 全不订阅（PLUGIN_ANNOUNCE 一并移出）；PC 桥 = 订阅+校验+受管落 mkt:ann+同步，叶子侧读取链路（list_plugin_announces + 核查 worker）不变。
- 组织成员通过独立的 all-members 集合 org:market@v1 交换公开公告，成员和集合边界沿用 orgsync。只传原始公告，接收节点重新检查 ID、签名、PoW 和 TTL，本地核查状态及修正字段不能由其他节点写入。索引容量或过期清理发布墓碑。
