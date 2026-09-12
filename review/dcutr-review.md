# 阶段四D dcutr 接入 — 评审记录

> 评审日期：2026-09-04 ｜ 评审角色：代码评审
> 被评审改动：dcutr 电路升直连接入（libp2p feature + behaviour 挂载 +
> 事件分支 + 止血注释口径 + 测试专用命令 + 两用例）。
> 设计依据：[dcutr-hole-punch](../architecture/p2p/dcutr-hole-punch.md) ｜
> 规范：`coding-standards`（已迁 code 仓库 docs/dev/） ｜ 前轮：
> [android-keepalive-review](android-keepalive-review.md) 等。

## 1. 评审范围

- `core/Cargo.toml`：libp2p features + `dcutr`（注释写明用途）。
- `p2p/behaviour.rs`：`SparkBehaviour.dcutr`（Toggle）+
  `BehaviourOptions.enable_dcutr`（默认 true）。
- `p2p/node/mod.rs`：`P2pConfig.enable_dcutr` 接线。
- `p2p/node/swarm_events.rs`：Dcutr 事件分支（成功 eprintln 证据日志 /
  失败 debug 保底）。
- 五处止血注释统一口径（event_loop ×2 / org_direct / rediscovery ×2）。
- 测试专用 `Command::TestAddExternalAddress` + `__test_add_external_address`。
- `tests/p2p_dcutr.rs`（新，2 用例）+ `tests/common/p2p.rs`（test_config
  接线）。

## 2. 检查项与结果

### 2.1 冒烟测试证据链（重点核查）

- A 得知 B 直连地址的全部可能来源逐一排除：**kad 关死**
  （`dht_mode: Off`，identify 灌路由表→kad 自动拨号路径不存在，测试
  注释写明）；**mdns 关死**（test_config 既有 `enable_mdns: false`）；
  无 keepalive（`keepalive_interval: None` → 无周期自动拨号）；A 对 B
  的唯一显式拨号是电路地址。identify 虽会经电路交换 B 的监听地址，但
  本配置下没有任何自动拨号器消费它——直连连接的**唯一**发起者是
  dcutr 自身。证据链成立：邻居池出现非电路地址的成功记账 ⟹ dcutr
  升级拨通。✅
- 评审亲跑两用例：`dcutr_loopback_hole_punch_upgrades_to_direct` 实测
  日志亲见 `dcutr hole-punch SUCCEEDED`；relay 预约保留断言、旧端
  保底断言（直连地址恒零成功分）均绿。✅

### 2.2 enable_dcutr 开关一致性

- 默认链：BehaviourOptions 默认 true → P2pConfig 默认 true → 接线
  config→options；test_config/e2e_node/lab_node 三构造点一致（true）；
  Toggle::from(false → None) 时 identify 协议清单不含 /libp2p/dcutr
  （旧端形态由协议协商保证）。✅

### 2.3 事件分支不重复记账

- 核实 `ConnectionEstablished` 既有处理：dialer 方向记
  `mark_addr_success` + 覆盖网入池 + 黑名单解锁；listener 方向只刷
  last_seen（NAT 临时端口不入池——dcutr 接收侧的对端源端口正是此形态，
  口径自洽）。dcutr 发起方的升级拨号走 dialer 路径被既有记账覆盖；
  事件分支只记日志，不重复记账成立。✅

### 2.4 TestAddExternalAddress 不泄漏生产语义

- 命令枚举 pub(crate) + `__test_` 命名惯例（同 `__test_storage`）；无人
  调用即零行为变化；`add_external_address` 本身是合法 swarm 操作。
  注意点：集成测试（tests/）编译的 lib 不带 cfg(test)，故该 API 不能
  cfg(test) 门控——现状形态是正确选择，注释写明语义与真机路径不变。✅

### 2.5 止血注释口径

- 五处统一为「dcutr 已接入（尽力升级层），源端口复用维持 OS 临时端口，
  端口复用增益待真机实测」——与 §2.4 裁决逐字一致（不翻盘的理由：
  多 listener EADDRINUSE 是实测瘫痪级故障）。✅

### 2.6 规范与注释

- 模块头注/分支注释/依赖注释齐备且回答「为什么」；spec
  `p2p-netstack.md` §1.1 清单行按流程待协议守护会签。✅

## 3. 发现问题与处置

### 必须修

无。

### 建议（不阻塞）

1. 冒烟用例可再补一句注释钉住「identify 会交换监听地址但本配置无自动
   拨号器消费」这一证据链环节（当前靠 kad/mdns 关闭注释隐式覆盖）。
2. loopback 冒烟对时间敏感（45s 轮询窗），真机/CI 慢机上的抖动观察项。
3. 真机联调项（真实 NAT 成功率矩阵 + 端口复用增益）按设计分级不变。

## 4. 验证

- `cargo test --test p2p_dcutr -- --nocapture`：2/2 绿，亲见
  `dcutr hole-punch SUCCEEDED` 证据行。
- `CARGO_BUILD_JOBS=2 cargo test`（core 全量）：**1224 passed / 0 failed**
  （与开发自报一致：1222 + dcutr 2 用例）。

## 5. 结论

**通过**（零必须修）。证据链、开关一致性、记账口径、测试专用面、注释
口径逐项核实成立；真实 NAT 成功率矩阵留真机联调（设计分级已明）。
