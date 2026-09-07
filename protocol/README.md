# 协议守护工作区

**协议规格的字节级权威**存放区。实现、测试、互通实验与本文档不一致时，以本文档为准。

## 已有文档（五份规格 + 附录）

- [协议规格总览](overview) —— 五份规格总览与权威次序说明
- [identity](identity) —— 助记词与派生路径、SLIP-0010、rootId、域身份、备份加解密、用户资料
- [sync-evidence](sync-evidence) —— canonical JSON、存证链条目与链式规则、集合策略注册表、版本向量与 LWW 裁决、存证锚定与导出包（§6–§10，阶段四F 协议先行）
- [p2p](p2p) —— pubsub 信封与签名、直连协议帧、node-announce、peer-exchange、org-recovery、DHT、dm 直连协议、org-mail 网关邮箱（§21）、应用消息（11 篇）
- [org](org) —— 邀请码编码与校验、组织记录与合并、nodeInfoClaim 签发/校验（应用面 P2 已退役，规格在案）、K 副本统计（11 篇）
- [data-mgmt](data-mgmt) —— 数据分级常量、用量统计、L1 过期清理、L2 手动 purge、全库导出
- [plugin-dist](plugin-dist/plugin-dist) —— 插件分发：仓库地址 id 语法、spark-plugin.json 声明文件字段、URL 模板与镜像展开、双源交叉验证、安装流程（3 篇）
- [community](community) —— 共同体与公共事务（C0 协议先行，尚无实现）：affair 事务容器线形、创世策略记录与新 orgId、组织签名包、凭证/注销/信任声明、读授权门禁、议题元数据面（6 篇）

## 使用说明

- 修改协议的流程：「先改规格与 golden vectors，再改实现」；
- 核对结论（一致/不一致 + 漂移点）按主题或提交建档；
- 发现的「实现了但规格/向量没跟上」登记在此，直到回写完成；
- 提示词见 `.codebuddy/agents/协议守护.md`。
