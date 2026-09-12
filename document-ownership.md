# wiki 文档归属标准

> **总纲已迁至 code 仓库 [`docs/README.md`](../code/docs/README.md)**：两个文档体系的分工、docs 各区职责、归属裁决规则、写作约定，以该篇为准。
> 本文只定义 **wiki 侧**的定位与操作规则：wiki 装什么、各区职责、何时迁出，以及 wiki 特有的编码与链接规则。

---

## 一、wiki 的定位：现状与过程记录

| | code 仓库 `docs/` | `wiki/`（本仓库） |
| --- | --- | --- |
| 回答 | 目标是什么、规则是什么、规范是什么（权威定稿） | 现状是什么、过程发生了什么（记录） |
| 内容 | 产品说明书、目标架构、已定稿协议规格、各类规范、用户/开发者文档 | 实现记录、fix 链、评审打回、发版记录、排障案例、测试报告、历史草案 |

**一处事实一处权威**：一篇内容定稿并稳定后，迁往 code 仓库 `docs/` 对应区；wiki 原文删除并更新所有引用（`_Sidebar.md`、各区 README、正文交叉引用），不留跳转空壳，不两边各存一份。

---

## 二、wiki 各区职责

| 区 | 装什么 |
| --- | --- |
| `architecture/` | 实现记录：各模块的实现状态、迁移过程、方案推敲过程稿 |
| `product/` | 产品草案与过程稿（定稿在 code `docs/product/`）、`agent-prompts.md`、`roles.md` |
| `protocol/` | 协议过程稿、known-issues、cosign 联签记录；**已定稿线形规格迁至 code `docs/protocol/`** |
| `review/` | 评审记录、打回原因归档（编码规范已迁 code `docs/dev/`） |
| `testing/` | 测试执行记录、验收报告、真机验证清单（测试体系规范在 code `docs/testing/`） |
| `troubleshooting/` | 环境搭建指南、真机调试步骤、疑难案例库（现象/根因/修复） |
| `release/` | 发版记录、构建流程记录、签名密钥轮换登记、产物清单 |
| `security/` | 安全评审报告、已知风险登记（威胁模型与规范在 code `docs/security/`） |
| `ui/` | UI 过程记录：方案推敲、走查问题、落地笔记（设计定稿在 code `docs/ui/`） |

---

## 三、分区内的组织

1. 同区 5 篇及以上平铺时，按主题建子目录；会持续增长的类（评审记录、案例库、发版日志）提前建子目录。
2. 每个子目录放 `README.md` 索引，列每篇一句话说明。
3. 移动文档后立即删除旧文件，同步更新 `_Sidebar.md` 与所有引用，确保无死链。
4. 粒度标准（一篇一主题、300 行 / 7 个 H2 拆分线）见总纲「写作约定」。

---

## 四、文件编码

- **所有 wiki `.md` 文件统一使用 UTF-8 无 BOM**；新建、编辑、工具写入全走这个编码。
- PowerShell 读写中文 md 必须带 `-Encoding UTF8`（写用 `utf8NoBOM`）；VS Code 右下角确认 "UTF-8" 而非 "UTF-8 with BOM"。
- 排查口诀：中文乱码先查源文件编码，再查命令是否传了 `-Encoding UTF8`，最后查终端。90% 出在前两步。

---

## 五、GitHub Wiki 链接规则

**GitHub Wiki 内部链接只用文件名，不能带路径，不能带 `.md` 后缀。**

| 想链接到的文件 | 错误写法 | 正确写法 |
| --- | --- | --- |
| `protocol/org/org-invite.md` | `[邀请](protocol/org/org-invite.md)` ❌ | `[邀请](org-invite)` ✓ |
| `architecture/p2p/peer-rediscovery.md` | `[重寻址](architecture/p2p/peer-rediscovery)` ❌ | `[重寻址](peer-rediscovery)` ✓ |
| 同一目录下的文件 | `[xxx](./other.md)` ❌ | `[xxx](other)` ✓ |

- GitHub Wiki 把所有 `.md` 视为平铺页面，子目录只是组织手段，不影响 URL；VSCode 本地预览支持相对路径所以看不出来，推上去才发现断链。
- **特例**：链接到目录写 `[text](dirname)` 即命中该目录的 `README.md`；`_Sidebar.md` 中的链接同样只用文件名。
- 引用 code 仓库 `docs/` 的篇目不受此规则限制，写「code 仓库 `docs/...`」或完整 URL。
- 每次移动/新建/重命名文档后，检查 `_Sidebar.md`、各区 `README.md`、正文交叉引用三处的链接。
