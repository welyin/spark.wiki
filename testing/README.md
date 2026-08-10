# 测试工程师工作区

> 归属：测试工程师。测试体系说明、测试覆盖清单、向量用例登记、验收核对清单。
> 提示词见 `.codebuddy/agents/测试工程师.md`。

## 文档索引

### 测试体系（按层级）

| 层级 | 文档 | 一句话说明 |
| --- | --- | --- |
| 总览 | [testing](testing.md) | 测试体系总览与文档导航 |
| 字节级 | [golden-vectors](golden-vectors.md) | canonical JSON 序列化、身份派生、版本向量、dm 信封等线形向量的逐字节对齐 |
| 模块单测 + 集成 | [rust-unit-integration](rust-unit-integration.md) | core 模块单测、kernel 集成测试、跨进程 e2e（stdio 驱动真实 kernel 实例） |
| 双端互通 | [rust-ts-interop](rust-ts-interop.md) | Rust↔TS 双端互通实验记录（阶段②收官，PASS） |
| 前端单测 | [renderer-vitest](renderer-vitest.md) | vitest：invoke 适配层、插件桥/沙箱、市场探索、消息/通讯录 mock 接入层 |
| 市场 e2e | [market-e2e](market-e2e.md) | 插件市场端到端（file:// 链路）：安装/更新/校验/侧载/卸载 |
| GUI 人工验证 | [gui-verification-checklist](gui-verification-checklist.md) | 阶段③收尾清单：身份/组织/消息/通讯录/市场/插件沙箱/设置/数据治理 |
| 真实网络 | [real-network-verification](real-network-verification.md) | UPnP/DCUtR/AutoNAT/IPv6 真机验证（试点前一次） |
