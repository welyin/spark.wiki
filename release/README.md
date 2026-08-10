# 发布工程师工作区

> 归属角色：发布工程师。本分区存放发版记录、构建流程文档、签名密钥轮换登记、产物清单。
> 提示词见 `.codebuddy/agents/发布工程师.md`。

---

## 文档索引

| 文档 | 说明 |
|---|---|
| [build-workflow](build-workflow) | 构建与发布流程：3 条 GitHub Actions 流水线的触发、执行步骤、排障 |
| [signing-keys](signing-keys) | 签名与密钥管理：minisign（桌面）与 Ed25519（插件）两套签名、轮换、泄露处置 |
| [artifact-inventory](artifact-inventory) | 发布产物清单：桌面端与插件的产物文件、命名规则、校验方式、分发渠道 |
| [plugin-release](../architecture/plugins/plugin-release) | 插件发布与分发（位于架构文档）：仓库声明文件、打包签名、广播索引、侧载、发版 checklist |

---

## 组织说明

- 当前 3 篇 + 1 篇外部引用，保持平铺结构。
- 当发版记录积累到 5 篇以上时，考虑建 `releases/` 子目录归档，每篇以版本号命名（如 `releases/desktop-v1.2.0.md`）。
- 任何文档移动后，在旧位置留一行跳转（`> 已移至 [xxx](./new-path)`），一个提交周期后删除。
