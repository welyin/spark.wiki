# 身份与信任（Identity & Trust）

本目录收录身份体系、组织模型、设备信任相关的系统设计文档。

## 文档索引

- [组织与网络设计](organization.md) —— 三层身份模型（根身份/个人身份/组织身份）、加入流程、覆盖网恢复、NAT 穿透
- [设备信任与生物识别](device-trust-and-biometric.md) —— 移动端登录态策略、生物识别边界、延迟恢复通道、设备撤销
- [M1/M2 实施方案：新设备通知与设备撤销](m1-m2-implementation-plan.md) —— 按撤销与恢复契约 §2.1/§2.2 落地的精确到文件/函数的实施设计
- [M3 实施方案：device epoch 选择性密钥轮换](m3-epoch-rotation-plan.md) —— 按契约 §2.3 落地的 epoch 密钥模型、设备 DH 分发、pdsync 加密面与分类标准
- [改密传播评估：换锁三路径 + 单一口令（V/D′）](password-change-propagation.md) —— 口令信封/改密标记/近场 QR 对比裁决 + 第二轮方案 D（QR 强制恢复）与校验器 V、D′ 合成评估（推荐乙+V+D′ 三件套，待拍板）
- [M4/M5 实施方案：生物识别解锁与延迟恢复通道](m4-m5-mobile-plan.md) —— 按契约 §1/§3 落地的移动端专项实施设计（含官方插件选型核实结论）
- [备份二维码载荷压缩](qr-backup-payload-compression.md) —— 备份码 `i` 独立紧凑格式（去 publicKeyHex + hex→base64），磁盘 IdentityFile 不动
