# 评审记录：移动端叶子模式 L1–L4（2026-09-01）

> 角色：代码评审 | 状态：**评审通过（修复后合入）**
> 对象：工作区未提交改动（p2p/node、kernel/org_sync、kernel/dm_delivery、kernel/host、app/src-tauri
> 评审方式：三评审员分域并行（节点配置层 / 组织单连接 / 离线暂存）
> 设计基准：architecture/p2p/mobile-leaf-mode.md、product/mobile-leaf-mode.md

## 一、评审结论

| 级别 | 数量 | 处置 |
|---|---|---|
| Blocker | 0 | — |
| High | 4（H-A..H-D） | **全部修复** |
| Medium | 3 | **全部修复** |
| Nit | 5 | 4 已修，1 记录不修 |

## 二、High 级问题与修复

| # | 问题 | 修复落点 |
|---|---|---|
| H-A | gossipsub 三订阅无条件执行，leaf 仍在 mesh 中为他人中继 | `p2p/behaviour.rs:297` leaf 跳过 SYNC/OVERLAY 订阅；PLUGIN_ANNOUNCE 订阅保留（消费市场索引是用户功能，见 §四待产品确认）；`gossip.rs:123` 发布侧加守卫 |
| H-B | `begin_dht_put` 未关，leaf 仍发布组织地址记录 | `dht.rs:75-84` leaf 直接 Err，同 begin_dht_provide 口径；内核静默重试兼容 |
| H-C | leaf 组织候选不检查「已有组织连接」，可突破单连接 | `recovery.rs:170-178` 新增 `has_connected_org_member` 判定，已有连接即返回空候选 |
| H-D | org 写入推送逐成员扇出拨号，架空单连接 | `push.rs:196-230` leaf 收敛为 `leaf_single_push_target` 单一目标（已连接成员优先，否则首候选） |

## 三、Medium / Nit 处置

- M-A：`is_terminal_rejection` 补 orgsync/pdsync 语义性拒绝 reason（9 个，防语义拒绝重投 7 天）；
- M-B：leaf 拨号也记录 `recovery_trigger.note_query`；
- M-C：补守卫反面测试 2 个（exchange/overlay 守卫 + has_connected_org_member 四态）；
- Nit：`tick.rs` connected_peers 收进 !leaf 分支；`flush.rs` 模块头注释同步；死代码 NOW 删除；`host/mod.rs` app-ready 先判空 `org:dm:pending:` 前缀再反查成员表。
- 不修（登记）：`dial.rs` sort key 每元素新建 PeerActivityStore（影响小）；presence 查询 helper 三处近亲重复（建议后续提取共享 helper，本次不动）；recovery 候选汇总无 take 上限（leaf 只拨首个，无放大）。

## 四、待产品确认（转产品制作人）

1. **PLUGIN_ANNOUNCE_TOPIC 订阅保留**：leaf 仍为该 topic 做 mesh 转发，与
   「只消费不服务」有张力；但它是插件市场索引的消费通道，全砍则市场索引
   需另辟通道（relay 直连拉取 / marketplace HTTP API）。**当前处置：消费
   保留、发布切断。**
2. org-share pubsub 通道在 leaf 下退化为「直连失败即 deferred」（SYNC_TOPIC
   未订阅致 ack 必超时）——与既有 deferred 语义一致，L5 真机观察日志噪音。

## 五、验证

- 评审前：lib 468 全绿、全量回归 40 二进制全绿；
- 修复后：`cargo test --lib` 470 passed / 0 failed（新增守卫反面测试 2 个 +
  终态集合扩充 9 reason）；`cargo build` 零 warning；app/src-tauri `cargo check` exit 0。


## 六、追加实现：市场索引改走数据同步（2026-09-01）

评审后用户拍板：插件市场索引不保留 gossipsub 订阅（§四.1 的待确认项由此闭环）——
PLUGIN_ANNOUNCE_TOPIC 全砍，`mkt:ann:` 注册为 pdsync 类目经数据同步分发
（有自 PC 时完全依赖 PC 获取）。

实现要点与验证：
- 灰度门控（防老端 category-mismatch 整批拒收）：hello 未声明该类目则不推，
  双向断言覆盖（`mkt_ann_push_gated_by_remote_declaration`）；
- 公告持久化改受管写带 pmeta（存量裸写记录自然补齐，有意接受）；
- 推送加密豁免 Plain（公告自含签名+PoW，公开数据）；leaf 三 topic 全不订阅；
- 验证：lib 473 全绿（+3 新增：类目注册可见性、灰度双向、受管写 pmeta）；
- 遗留：org 域覆盖二期（org 集合 + 协议守护评审）、LRU 裸删除的墓碑化打磨（随存量迁移一起）。

## 七、真机验收记录（2026-09-01，PC×Android 真机双端）

环境：Android 16 手机（leaf，同账号恢复登录）× PC 调试实例（全节点，同网段）。

| 项 | 结果 | 证据 |
|---|---|---|
| 叶子禁发项 | **全零** | logcat 计数：node-presence publish / kad seed / announce / peer-exchange / overlay bootstrap = 0 |
| 监听保留 | ✅ | tcp+tcp6 15002 LISTEN（叶子仍保留监听/relay/mDNS/client 查询） |
| 与 PC 建连 | ✅ | ESTABLISHED 到 PC:15002；pair_peer 一键配对 |
| 同步 | ✅ | 手机收 pdsync-data（ct:req/device/dm:pending 批次），PC 侧 12+ 批；dm 流量双向 |
| 拨号纪律 | ✅ | 66 次失败全部为配对/登录期一次性陈旧地址尝试；随后 45s/2min 窗口零新增 |
| CPU | **0.0%** | 稳态累计时间不增长（对照：修复前连接态 103% 持续） |

备注：手机同时承载了用户自用账号（active=d428…）——harness unlock 需显式
root_id 指定测试账号，否则默认活动身份（会报 Invalid password，属预期行为）。
