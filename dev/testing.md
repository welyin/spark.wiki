# 测试体系

> 分层验收：字节级向量 → 模块单测 → 集成对跑 → 双端互通 → 市场 e2e → GUI 人工验证。任一层的协议行为变更，先改 spec 与向量，再改实现。

## 1. Golden vectors（字节级对齐的根基）

- 位置：`code/spec/vectors/`（identity.json / org.json / sync-evidence.json），从旧 TS 实现反向提取；
- 覆盖：canonical JSON 序列化（含嵌套字符串化、整数型 key 数值序）、身份派生与加解密、payloadHash/dataHash/链式条目 hash、版本向量全分支、邀请码/claim 线形；
- 标准：每个算法至少 3 组向量，Rust 侧逐字节对齐；
- 执行：`code/core` 的 `tests/identity_vectors.rs` / `org_vectors.rs` / `sync_evidence_vectors.rs` 随 cargo test 自动跑。

## 2. Rust 单测与集成测试

```bash
cd code/core && cargo test          # 282 个测试，当前全绿
```

- 模块单测：identity / storage / schema / sync / evidence / collection / org / data-mgmt / p2p 各模块内联单测；
- 集成测试（`code/core/tests/`）：
  - `kernel_integration.rs`（18 例）：身份全生命周期、备份与助记词恢复、文档写入+存证+重启、组织创建/邀请/副本概览、purge 守卫、用量与清理、P2P 启停与事件、**accept_invite 全流程（真实 P2pNode 扮演邀请方）**、**双 kernel 互连对跑的组织同步编排**；
  - `p2p_integration.rs`：真实协议栈多节点场景；
  - `sync_apply.rs`：远端应用裁决（水位线拦截、append-only 幂等/拒绝、LWW 分支）。

桌面壳层：

```bash
cd code/desktop/src-tauri && cargo test --lib   # 命令层 *_inner 直调 + 市场服务
```

## 3. Rust↔TS 双端互通实验（阶段②收官，PASS）

驱动：Rust 例程 `code/core/examples/lab_node.rs`（stdio JSON 行协议）对阵旧 TS `npm run p2p:lab -- interop`，全程真实 libp2p 协议栈（noise、gossipsub、identify），非 mock。四场景全过：

| 场景 | 内容 |
| --- | --- |
| A 互连 | multistream-select 协商出 `/yamux/1.0.0`；gossipsub topic 互见；版本探测双向 |
| B 双向签名 update | Rust 验 TS 的 PEM、TS 验 Rust 的 SPKI DER base64；两侧落库回调均触发 |
| C node-announce | 双向验签通过，verified 入池 |
| D peer-exchange | 双向请求响应并入池 |

实验发现的真实线级不一致仅版本协议一处（修 Rust 侧）；muxer 与公钥线形差异按迁移桥接破例收口，TS 其余协议面未动。细节与协议坑位记录见 [protocol/p2p-messages.md](../protocol/p2p-messages.md)（含 gossipsub 配置、直连读帧、冷却计时等 11 条实现注意）。

## 4. renderer 单测（vitest）

```bash
cd code/desktop && npm run test:unit   # 3 个文件 14 例，当前全绿
```

覆盖 invoke 适配层（`plugin-sdk-browser.test.ts`：域解析、权限透传、错误形状）与 weibo 插件业务（权限：仅主管理员发帖；260 字上限；评论回复结构；orgId 维度同步回归）。

## 5. 插件市场端到端（file:// 链路，PASS）

```bash
# 1) 打包真实产物
cd code/plugins && npm run build:weibo

# 2) 市场服务单测 + 真实产物 e2e（opt-in）
cd ../desktop/src-tauri
cargo test --lib
SPARK_MARKET_E2E_RELEASE_DIR=$PWD/../dist-market/plugins \
SPARK_MARKET_E2E_PUBLIC_KEY_PEM="$(cat ../dist-market/plugins/weibo-core/update-manifest.pub.pem)" \
  cargo test --lib e2e_real_release_artifacts
```

e2e 覆盖：默认公钥拒装（反）→ env 公钥 reconcile 标装（正）→ file:// 复制安装 → .spkg 内逐文件 sha256/size 一致性 → 同版本 check 为 up-to-date。

## 6. GUI 人工验证清单（阶段③收尾，删除 TS 主进程前必过）

逐项在新 Tauri PC 壳上人工过一遍；全部通过后才删除旧 TS 主进程：

**身份**
- [ ] 注册新身份（中文助记词展示、昵称必填、头像可选/自动生成）
- [ ] 助记词恢复（空格/连写、错字高亮、英文词表兼容、恢复即重设密码）
- [ ] 二维码备份与图片上传恢复（密码错误 vs 数据损坏的区分提示）
- [ ] 切换用户（多账号列表、数据目录隔离）
- [ ] 编辑资料（改昵称/换头像/恢复自动头像）

**组织与同步**
- [ ] 创建组织（基础插件选择写入 basePluginDomain）
- [ ] 邀请码生成与加入全流程（双实例：预录 → 凭码直连回拉 → claim 回填地址）
- [ ] 组织详情"副本 m/K"标签与成员"最近同步"列
- [ ] 双实例互连：插件数据（微博发帖/评论）双向同步可见

**插件与市场**
- [ ] 插件市场列表、检查更新、安装（本地 file:// 包）、升级、启用/停用
- [ ] 高级权限安装时授权提示；未授权调用报错文案
- [ ] 微博插件：主管理员发帖、成员评论回复、260 字约束

**数据治理与其他**
- [ ] "我的"页数据管理卡片（分类用量、磁盘信息）
- [ ] 手动导出全库 JSON；清理预览 → 确认已导出 → 执行（副本不足时禁止）
- [ ] P2P 启停、节点状态页（连接列表、同步进度）
- [ ] 未备份助记词警示与"稍后备份"路径

## 7. 真实网络验证（试点前一次即可）

以下能力无法在 localhost 验证，试点前用 2~3 台真机 + 手机热点/VPS 做一次：

- UPnP 端口映射（真实家用路由器）；
- DCUtR 打洞（两个 NAT 后节点，手机热点 + 家庭宽带即可）；
- AutoNAT 公网可达性确认（一台 VPS 常驻节点）；
- IPv6 GUA 可达（手机热点通常直接给真前缀）。
