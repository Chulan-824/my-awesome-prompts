# Awesome AI Prompts & Skills

这是一个个人收藏的 AI 提示词（Prompts）、技能（Skills）和配置文件的仓库。包含了针对不同 AI 平台（Claude、OpenCode）的提示词集合，涵盖代码审查、后端开发、API 设计等多个领域。

## 📁 目录结构

```
my-awesome-prompts/
├── README.md                    # 项目说明文档
├── LICENSE                      # 开源许可证
├── AGENTS.md                    # 代理配置文档
├── CLAUDE.md                    # Claude 配置入口
├── claude/                      # Claude 相关配置
│   ├── CLAUDE.md               # SuperClaude 入口配置
│   └── agents/                  # Claude Agent 定义
│       ├── ai-engineer.md       # AI 工程师
│       ├── architect-review.md  # 架构审查
│       ├── backend-architect.md # 后端架构师
│       ├── code-reviewer.md     # 代码审查专家
│       ├── context-manager.md   # 上下文管理
│       ├── debuger.md           # 调试专家
│       ├── devops-architect.md  # DevOps 架构师
│       ├── frontend-architect.md# 前端架构师
│       ├── frontend-developer.md# 前端开发者
│       ├── learning-guide.md    # 学习指导
│       ├── performance-engineer.# 性能工程师
│       ├── prompt-engineer.md   # 提示词工程师
│       ├── quality-engineer.md  # 质量工程师
│       ├── refactoring-expert.md# 重构专家
│       ├── requirements-analyst.# 需求分析师
│       ├── root-cause-analyst.md# 根因分析
│       ├── security-engineer.md # 安全工程师
│       ├── socratic-mentor.md   # 苏格拉底导师
│       ├── system-architect.md  # 系统架构师
│       ├── technical-writer.md  # 技术文档写手
│       └── python-expert.md     # Python 专家
├── prompts/                     # 通用提示词集合
│   ├── 5W1H.md                  # 5W1H 分析框架
│   ├── GPT输出风格.md            # GPT 输出风格优化
│   ├── Linus.md                 # Linus Torvalds 代码审查视角
│   ├── 内容分析.md               # 内容分析工具
│   ├── 多专家视角.md             # 多专家会议模式
│   ├── 接口获取.md               # 接口获取提示
│   └── 真相检查器.md             # 真相核查工具
├── skills/                      # 技能定义集合
│   ├── api-design-principles/   # API 设计原则
│   │   ├── SKILL.md
│   │   ├── references/          # 参考文档
│   │   └── assets/              # 资源文件
│   ├── api-documentation-writer/# API 文档生成
│   ├── auth-implementation-patterns/# 认证授权模式
│   ├── deep-reading-analyst/    # 深度阅读分析
│   │   └── references/
│   ├── error-handling-patterns/ # 错误处理模式
│   ├── gin/                     # Go Gin 框架技能
│   │   └── references/
│   ├── linus-review/            # Linus 代码审查风格
│   │   ├── examples.md
│   │   ├── quick-reference.md
│   │   └── README.md
│   ├── mutil-expert-perspective/# 多专家视角
│   ├── senior-backend/          # 后端开发技能
│   │   ├── SKILL.md
│   │   ├── HOW_TO_USE.md
│   │   ├── references/          # 参考文档
│   │   ├── scripts/             # Python 工具脚本
│   │   └── assets/              # 资源文件
│   ├── vercel-react-best-practices/# React 最佳实践
│   │   └── rules/
│   └── web-design-guidelines/   # Web 设计规范
└── opencode/                    # OpenCode 相关配置
    └── skill/
        ├── web-design-guidelines/
        └── vercel-react-best-practices/
```

## 🎯 主要内容

### 1. Prompts（通用提示词）

位于 `prompts/` 目录，包含各种场景的 AI 提示词：

| 提示词 | 描述 |
|--------|------|
| 5W1H.md | 使用 5W1H 框架进行结构化分析和决策 |
| 多专家视角.md | 模拟多领域专家圆桌会议讨论 |
| Linus.md | Linus Torvalds 风格的代码审查 |
| 真相检查器.md | 信息真实性核查工具 |
| 内容分析.md | 深度内容分析 |
| GPT输出风格.md | 优化 GPT 输出质量 |
| 接口获取.md | API 接口获取指南 |

### 2. Skills（技能定义）

位于 `skills/` 目录，每个技能包含完整的定义和使用指南：

| 技能 | 描述 |
|------|------|
| senior-backend | 全栈后端开发技能（Node.js/Go/Python/PostgreSQL） |
| api-design-principles | REST 和 GraphQL API 设计原则 |
| linus-review | Linus Torvalds 代码审查风格 |
| error-handling-patterns | 错误处理模式 |
| auth-implementation-patterns | 认证授权实现模式 |
| api-documentation-writer | API 文档生成 |
| vercel-react-best-practices | React/Next.js 性能优化 |
| web-design-guidelines | Web 界面设计规范 |
| gin | Go Gin Web 框架 |
| deep-reading-analyst | 深度阅读分析 |
| mutil-expert-perspective | 多专家视角 |

### 3. Claude Agents

位于 `claude/agents/` 目录，为 Claude 定义的专业 agent：

- **代码类**: code-reviewer, python-expert, frontend-developer
- **架构类**: system-architect, backend-architect, frontend-architect
- **工程类**: devops-architect, security-engineer, quality-engineer
- **分析类**: requirements-analyst, root-cause-analyst, performance-engineer
- **辅助类**: prompt-engineer, technical-writer, learning-guide

### 4. 核心配置

| 文件 | 描述 |
|------|------|
| CLAUDE.md | SuperClaude 入口配置 |
| AGENTS.md | 核心操作规则配置 |

## 🚀 使用方法

### Claude 配置

1. 将 `CLAUDE.md` 内容复制到 Claude 的配置中
2. 根据需要选择对应的 agent 或 skill
3. 直接使用 prompts 目录中的提示词

### 使用 Skill

```markdown
---
name: skill-name
description: Skill description
---
# 技能内容...
```

### 使用 Agent

在 Claude 中加载对应的 agent 定义文件即可获得专业能力。

## 📝 License

本项目采用 MIT License 开源。

## 🤝 贡献

这是一个个人收藏仓库，欢迎提出建议和改进。

## 📚 参考资源

- [Anthropic Claude](https://www.anthropic.com/claude)
- [SuperClaude](https://github.com/)
- [OpenAI GPT](https://openai.com/gpt)
