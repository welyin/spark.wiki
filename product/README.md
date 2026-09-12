# 产品制作人工作区

产品制作人的工作记录与产出：需求梳理、开发计划、插件创意、优先级与排期、验收标准。

## 已有文档

- [AI 协作规则归档（ai-collaboration-rules-archive.md）](ai-collaboration-rules-archive.md) —— docs 建设期（2026-09）的 12 条协作规则（已完成使命；现行迁移规范在 code 仓库 docs/ai.md）
- [需求清单与已决记录（todo.md）](todo.md) —— 25 项需求清单 + 已决与不要做 + 影响面映射（从 code 仓库 docs/product/ 移入，工作记录归 wiki）
- [悬而未决问题（open-questions.md）](open-questions.md) —— 待拍板问题登记（从 code 仓库 docs/product/ 移入）
- [产品总览](overview) —— Spark 是什么、解决什么问题、核心能力、目标用户、技术概要、当前进展
- [开发计划](development_plan) —— 产品定位与北极星、六阶段计划、插件优先级、遗留决策点
- [Agent 提示词](agent-prompts) —— 10 个 Agent 角色的职责定义与协作关系
- [机器人 Bot](bot) —— 机器人落地路径（服务号模型 / 机器人节点）
- [AI 聊天机器人](ai-bot) —— 拆分为[产品设计](ai-bot-design) + [技术规格](ai-bot-tech)
- [业主自治业务插件](hoa-plugins) —— 9 个业务插件设计（投票、选举、账本、公示等）
- [朋友圈](moments) —— 个人空间社交动态插件（对标微信朋友圈，文字/图片动态 + 点赞 + 评论）
- [通知转发](notify-relay) —— 消息经第三方 IM webhook 推送到钉钉/飞书/企微/Telegram
- [移动端叶子模式](mobile-leaf-mode) —— 手机不参与 P2P 网络构建：自设备多连接、组织单连接、只消费不服务（决策点已拍板，待架构评审）
- [Relay 中继方案](relay-strategy) —— 连通性承重墙：公网节点自动当选 / 组织自登记 / 服务商兜底三层模型，含代码现状-差距清单（决策已拍板）
- [公共议题平台](public-topics) —— 去中心化 GitHub：议题=公共事务（无归属、关注即副本）、模糊搜索仅限标题/简介/标签、阶梯+公开履历防水军、协议与客户端分离（v2，已与共同体模型同步）
- [共同体模型](community-model) —— ~~个人属于叶组织（家庭/兴趣小组），叶层以上成员一律是组织~~（2026-09-10 决策：组织与共同体合并为统一概念，加入类型由创世策略声明，以 [docs/product/community/model.md](../code/docs/product/community/model.md) 修订为准）；议题驱动组织生灭与换届、托管域×公开发布二维可见性、每层数据由成员组织节点递归共担（草案）

## 使用说明

- 面向「做什么、为什么、先做什么」——把用户价值与目标场景（如业委会投票）翻译成可排期的产品决策；
- 正式的系统/架构设计文档在 [architecture/](architecture)（系统架构师产出），UI 设计定稿在 [ui/](ui)；
- 提示词见 `.codebuddy/agents/产品制作人.md`。
