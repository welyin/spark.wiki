# Golden vectors（字节级对齐的根基）

> 本文档从 [testing.md](testing.md) 拆分出来，独立覆盖字节级向量测试。

- 位置：`code/spec/vectors/`（identity.json / org.json / sync-evidence.json / dm_envelope.json），前三个从旧 TS 实现反向提取，dm_envelope 随 `/spark/dm/1.0.0` 直连协议规格新增；
- 覆盖：canonical JSON 序列化（含嵌套字符串化、整数型 key 数值序）、身份派生与加解密、payloadHash/dataHash/链式条目 hash、版本向量全分支、邀请码/claim 线形、dm 信封（Ed25519 根身份签名）线形；
- 标准：每个算法至少 3 组向量，Rust 侧逐字节对齐；
- 执行：`code/core` 的 `tests/identity_vectors.rs` / `org_vectors.rs` / `sync_evidence_vectors.rs` / `dm_envelope_vectors.rs` 随 cargo test 自动跑。
