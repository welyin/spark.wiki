# Rust↔TS 双端互通实验（阶段②收官，PASS）

> 本文档从 `testing.md`（已迁 code 仓库 docs/testing/） 拆分出来，记录 Rust 与旧 TS 实现的双端互操作实验。

驱动：Rust 例程 `code/core/examples/lab_node.rs`（stdio JSON 行协议）对阵旧 TS `npm run p2p:lab -- interop`，全程真实 libp2p 协议栈（noise、gossipsub、identify），非 mock。四场景全过：

| 场景 | 内容 |
| --- | --- |
| A 互连 | multistream-select 协商出 `/yamux/1.0.0`；gossipsub topic 互见；版本探测双向 |
| B 双向签名 update | Rust 验 TS 的 PEM、TS 验 Rust 的 SPKI DER base64；两侧落库回调均触发 |
| C node-announce | 双向验签通过，verified 入池 |
| D peer-exchange | 双向请求响应并入池 |

实验发现的真实线级不一致仅版本协议一处（修 Rust 侧）；muxer 与公钥线形差异按迁移桥接破例收口，TS 其余协议面未动。细节与协议坑位记录见 [p2p](p2p)（含 gossipsub 配置、直连读帧、冷却计时等 11 条实现注意）。
