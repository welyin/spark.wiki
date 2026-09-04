# Rust 单测与集成测试

> 本文档从 [testing.md](testing.md) 拆分出来，独立覆盖 Rust 侧模块单测与集成测试。

```bash
cd code/core && cargo test          # 测试全绿，数量以仓库实测为准
```

- 模块单测：identity / storage / schema / sync / evidence / collection / org / data-mgmt / p2p / contact / message 各模块内联单测（另有 `unit_*.rs` 聚合文件），含 p2p/plugin_announce（广播声明 codec/PoW/校验链/索引 store）；
- 集成测试（`code/core/tests/`，按域拆分为 `kernel_*.rs` / `p2p_*.rs` / `sync_apply_*.rs` 多文件）：
  - 身份与数据：`kernel_identity.rs`（身份全生命周期、备份与助记词恢复）、`kernel_docs.rs`（文档写入+存证+重启）、`kernel_purge.rs`（purge 守卫、用量与清理）；
  - 组织：`kernel_org.rs`（组织创建/副本概览）、`kernel_invite.rs`（邀请/claim，含真实 P2pNode 扮演邀请方的 accept_invite 全流程与双 kernel 互连对跑的组织同步编排）；
  - 网络：`kernel_network.rs` / `kernel_p2p.rs`（P2P 启停与事件）、`p2p_basic.rs` / `p2p_dht.rs`（真实协议栈多节点场景）；
  - 消息与通讯录（新链路）：`kernel_message.rs`（dm 发送失败落库/重发/撤回窗口/入站持久化）、`p2p_dm.rs`（**双节点 dm 投递与好友申请互推对跑**，真实 `/spark/dm/1.0.0` 直连）、`kernel_contact.rs`（好友/申请/标签分组/拉黑、申请发送解析与重启持久化）；
  - 插件分发：`p2p_plugin_announce.rs`（`/spark/plugin-announce/1.0.0` gossipsub 声明广播、PoW 校验、relay 资历门控）；
  - 同步裁决：`sync_apply_append_only.rs` / `sync_apply_lww.rs`（水位线拦截、append-only 幂等/拒绝、LWW 分支）。

桌面壳层：

```bash
cd code/app/src-tauri && cargo test --lib   # 命令层 *_inner 直调 + 市场服务 + 懒惰核查
```

- 市场服务（`src-tauri/src/market/tests/`）：install / updates / reconcile / wire / e2e（官方签名链）+ repo（仓库锚定：id 解析规范化、URL 模板、镜像展开、声明双源交叉、id 一致性校验）+ sideload（.spkg 侧载：inspect/import、整包与逐文件哈希复核）+ uninstall（卸载与墓碑防复活）；
- 广播懒惰核查（`src-tauri/src/announce_verify.rs` 内联单测）：核查队列、verified 终态回写内核索引。

跨进程 e2e（真实 P2P 协议栈多实例全链路）：

```bash
cd code/core && cargo build --example e2e_node
cd code && python3 scripts/e2e/run_all.py    # 全量；可加场景名过滤，如 run_all.py chat
```

- `core/examples/e2e_node/`：stdio JSON 行驱动的 kernel 节点（业务命令直通
  kernel 同步 API，p2p 事件异步透出，`--data-dir`/`--preferred-port` 参数；
  2026-09 新增数据命令组 data-declare/save/delete/get/query、
  grant/revoke/list-access、org-publish-access-key、org-set-member-role、
  org-fold-vv，见 [org-o2-acceptance](org-o2-acceptance.md)）；
- `scripts/e2e/`：Python3 纯标准库场景运行器（wait_event/poll_until 断言，
  不用固定 sleep）。9 个场景：friends（申请/接受/复合 id/拉黑拒收）、chat
  （收发/未读/已读/撤回/离线 sending 入队→resend 兜底 + 事件驱动自动补投/
  link 截断与非法 url 丢弃）、
  profile（资料变更推送）、org（DM 邀请全流程 + 系统会话卡片 + 双向快照同步 +
  组织昵称/logo 传播 + **P2 join 新通道**：无预录寻址成员经 orgsync 收敛加入、
  自写条目端点回填）、org_data（O2 双端：org 集合声明先行 + 写/删/墓碑后再写
  靶心 + 折叠 vv 收敛）、org_orgq（O2 三端：成员 orgq 写/删受理 + D1 折叠失明
  回归 + encrypted 密钥分发 + 复制组收敛；2026-09-02 晚 F1/F2/F3 修复后
  规避编排全移除——B 全程普通成员直收声明、accessKey 背靠背发布、单次 grant）、
  org_remove（**P2 L3 成员移除**：在线移除 OrgRemoved+本地擦除、离线移除
  pending 补投+擦除、成员墓碑收敛不复活）、
  org_sync_soak（**F6 回归哨兵，P3 改写**：原 stall 场景的注入目标 S2
  reconcile/org-pull 已随 legacy 出站停发删除，改写为无注入稳态 soak——
  45s 窗断言 tick 心跳持续、queue_depth ≤3、hello 间隔 ≤55s；注入命令
  fault-org-pull-blackhole 留存于 e2e_node 待内核评估 S1/S3 注入面）、
  devices（同身份设备配对自动接受 + 自消息跨设备同步）；
  **2026-09-02 实测**：F5 修复后 run_all 两轮 7/7；F1/F2/F3 修复批次终验
  run_all 两轮（6/7 + 7/7）——org_orgq 在 join 段间歇命中 **F7**（入站邀请
  记录键碰撞 + 无 pmeta 覆盖：同一邀请人的多个被邀请人共用
  `org:inv:in:{orgId}:{inviterRoot}` 键，后到同步覆盖本机 pending 记录 →
  respond 报「组织邀请不存在」；批次后 F2-P1 时序变化使其从潜伏变为
  ~5/8 命中）；
  **2026-09-03 F7 收口复跑**：修复（org:invites 退出 orgsync + 入站显式记账 +
  unlock 存量迁移）后 org_orgq 10 轮 F7 签名零复现（9 绿 + 1 次 F6 抖动）、
  全量一轮 7/7——**F7 已收口**；
  **2026-09-03 晚 F6 收口复跑**：worker 停滞签名零复现（修复有效），但
  org_orgq 连跑 15 轮暴露新缺陷 **F8**（B 侧 claim 读-改-写与入站合入竞争
  产生 vv/内容脱节的 org:meta → A 端成员表丢新成员 → 预录快照不达；
  12/15 命中，证据 temp/o2-acceptance/f8-member-drop/）；
  **2026-09-03 深夜 F8 收口复跑**：F8 修复（`update_record_atomic` 原子段
  原语 + 写入口全收敛 + 收侧 WARN）后 org_orgq **连跑 15 轮全绿**、收侧
  WARN 归零、8 场景全量 8/8——**F8/F6 均已收口**；
  **2026-09-04 阶段四A P2 联调**（commit e3200df，per-member 分拆 + 通道
  迁移）：9 场景全量 9/9（新增 org_remove 场景：在线移除 OrgRemoved+本地
  擦除、离线移除 pending 补投+擦除；org 场景扩充 P2 L1/L2 无预录寻址 join +
  自写条目回填）；org_orgq 连跑 10 轮全绿、F6/F7/F8 签名零复现——
  **P3 门禁「P2 联调全绿」达成**（另半条「双写稳定观察一轮发版周期」按设计
  进观察期）。详见 [org-o2-acceptance](org-o2-acceptance.md) §2.4；
  **2026-09-04 晚 P3 联调**（legacy 出站停发）：9 场景两轮 9/9 + org_orgq
  连跑 10/10；join 编排 e2e 口径改为「应答优先」（预等预录快照是 legacy
  推送时代的假设，P3 后无预答前投递通道）；stall 场景改写为
  org_sync_soak（注入目标 S2 已删除），见 §2.5；
  **2026-09-05 最终全量回归**（commit 42a6206，阶段一至四全部落地）：
  9 场景两轮 9/9 + org_orgq 连跑 10/10（F6/F7/F8 签名零复现）+
  存量 flake 观察（orgsync_inbound 目标用例与 kernel_plugin_runtime 各
  3 轮 cargo test 零复发），见 §2.6；
- 已知边界：好友申请「接收方主动发起询问」无出站命令（xfail，p2p-messages §19.2
  边界③）；org-add-member 后立即发邀请存在拨号竞争（邀请 dm 尽力投递无重试，
  场景内等推送落地再发，UI 连发同样可能踩到，待内核加重试/串行化）；内容型
  dm kind 共享 per-peer 1s 限流桶（脚本按限流节奏发）。
