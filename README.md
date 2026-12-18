# prompt-skill：提示词写作助手

一个帮助设计、改写和评估提示词的 skill。适用于面向大语言模型和 Agent 助手的提示词。

## 能做什么

| 任务 | 说明 |
|---|---|
| 从零编写 | 把模糊的需求整理成结构清晰的提示词 |
| 改写 | 诊断已有提示词的问题，改写后对比改写前后的得分 |
| 评估 | 按 12 项自检清单打分，按严重程度列出问题和修改建议 |

## 核心方法

提示词由六个要素构成：背景、角色、目标、输入、约束、输出。每次成稿前逐项确认，不需要的要素可以省略并注明原因。

## 目录结构

```
prompt-skill/
├── SKILL.md                     工作流程与任务说明
├── README.md
├── references/
│   ├── structure.md             六要素框架
│   ├── checklist.md             12 项自检清单与评分标准
│   ├── patterns.md              9 个常用模式
│   ├── examples.md              3 组改写前后对比
│   └── anti-patterns.md         10 种常见反模式
├── assets/
│   └── prompt-template.md       空白提示词模板
└── site/
    └── index.html               介绍页
```

## 安装

把仓库克隆到 WorkBuddy 的用户级 skill 目录：

```bash
git clone https://github.com/JinY-MA/prompt-skill.git ~/.workbuddy/skills/prompt-skill
```

## 使用示例

```
帮我把这句话改成提示词："让 AI 帮我看合同有没有问题"
```

```
评估一下这条提示词，告诉我哪里可以改：
<粘贴提示词>
```

```
我要一个整理客户投诉的提示词，结果要能贴进表格里
```

## 阅读顺序

1. [SKILL.md](SKILL.md)：了解工作流程
2. [六要素框架](references/structure.md)：掌握提示词的结构
3. [自检清单](references/checklist.md)：学会检验提示词质量
4. [常用模式](references/patterns.md)、[示例](references/examples.md)、[反模式](references/anti-patterns.md)：按需查阅
