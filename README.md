<div align="center">

# Agent Skill Crafter

### 把 Agent Skill 从提示词拼接，升级为可复用的能力架构

<p>
  <a href="https://github.com/ZhanlinCui/Agent-Skill-Crafter/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ZhanlinCui/Agent-Skill-Crafter?style=social"></a>
  <a href="https://github.com/ZhanlinCui/Agent-Skill-Crafter/blob/main/README_EN.md"><img alt="English README" src="https://img.shields.io/badge/README-English-black"></a>
  <a href="https://github.com/ZhanlinCui/Agent-Skill-Crafter/blob/main/SKILL.md"><img alt="Skill File" src="https://img.shields.io/badge/SKILL-Core-blue"></a>
  <img alt="Methodology" src="https://img.shields.io/badge/Methodology-Google%20Agent%20Skill%20Patterns-111111">
</p>

<p>
  <a href="#为什么值得做">Why</a> ·
  <a href="#核心设计模式">Patterns</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#快速开始">Quick Start</a> ·
  <a href="./README_EN.md">English</a>
</p>

</div>

> `Agent Skill Crafter` 是一个面向 Agent Builder、AI 产品团队与高级 Prompt Engineer 的 Skill 构建器。  
> 它基于 Google 官方 Agent Skill 设计思路整理而成，核心目标不是“把 `SKILL.md` 写出来”，而是把 **Skill 的定位、结构、工作流、门控和复用方式** 设计正确。

<p align="center">
  <img src="./assets/google-skills-banner.jpeg" alt="Google Cloud 5 Agent Skill Design Patterns" width="100%">
</p>

## 为什么值得做

大多数 Agent Skill 还停留在两个层次：

1. 把 YAML/frontmatter 写对
2. 把说明写得更长

这远远不够。

真正决定一个 Skill 上限的，是它是否：

- 清楚定义了解决的问题
- 选择了正确的设计模式
- 区分了生成、评审、澄清与执行
- 能在复杂任务下保持结构稳定
- 能被团队复用，而不是一次性消费

`Agent Skill Crafter` 解决的正是这一层。

## 它是什么

这个仓库不是普通模板集合，而是一套可直接用于构建 Agent Skill 的方法框架。它帮助你：

- 从零创建高质量 Skill
- 重构已经写乱、写长、写散的 Skill
- 为团队建立统一的 Skill 设计 SOP
- 把经验型 prompt 升级为长期可维护的能力模块

如果说普通 Skill 只是“让模型会做一件事”，那么 `Agent Skill Crafter` 要做的是让这件事：

- 更稳定
- 更可控
- 更容易扩展
- 更适合规模化沉淀

## 核心设计模式

仓库的底层方法来自 Google 官方推荐的 5 大 Agent Skill 设计模式，并在这里被整理成可执行的 Skill 构建语言：

| Pattern | 解决什么问题 | 最适合什么场景 |
|---|---|---|
| `Tool Wrapper` | 让 Agent 按需掌握某个工具、框架或内部规范 | 框架专家、内部标准、专项能力封装 |
| `Generator` | 让输出结构稳定、一致、可预测 | PRD、报告、方案、模板化文档 |
| `Reviewer` | 让评审逻辑脱离执行逻辑 | Code review、内容审查、安全检查 |
| `Inversion` | 让 Agent 先理解，再开始做 | 需求澄清、规划、架构设计 |
| `Pipeline` | 让复杂流程分步、门控、不可跳步 | 多阶段交付、复杂实施工作流 |

这些模式在这里不是概念介绍，而是 Skill 的结构骨架。

## Why It Wins

相较于常见的 Skill 模板仓库，`Agent Skill Crafter` 的差异化优势在于：

### 1. 方法论优先，而不是格式优先

它首先解决“应该如何设计 Skill”，而不是“目录该怎么摆、文案该怎么补”。

### 2. 基于官方模式，而不是个人经验堆叠

它建立在 Google 官方 Agent Skill 设计思路之上，不是零散 prompt 技巧的拼盘。

### 3. 把核心流程与细节负载分离

`SKILL.md` 保留决策与流程，详细规则下沉到 `references/`，减少上下文污染，提高长期维护性。

### 4. 适合从个人使用走向团队复用

这不只是个人写 Skill 的工具，也是一套团队统一认知与标准化沉淀的方法框架。

### 5. 它把 Prompt Writing 升级成 Skill Engineering

多数人还在优化提示词，`Agent Skill Crafter` 已经开始设计可继承、可组合、可扩展的能力系统。

## Tech Stack

虽然这是一个 Skill 方法仓库，而不是传统软件应用，但它仍然有清晰的技术构成：

| Layer | Stack |
|---|---|
| Methodology | Google Agent Skill design patterns |
| Core Format | Markdown + YAML frontmatter |
| Skill Runtime | Codex-compatible skill structure |
| Knowledge Layer | `references/` progressive disclosure |
| Output Design | Structured workflows, templates, checklists |
| Delivery Surface | GitHub repository homepage + reusable skill assets |

## 仓库结构

```text
Agent-Skill-Crafter/
├── SKILL.md
├── README.md
├── README_EN.md
└── references/
    ├── pattern-selection.md
    ├── workflows.md
    ├── output-patterns.md
    └── checklist-examples.md
```

### 关键文件

- `SKILL.md`
  核心 Skill 定义，包含设计模式、重构指南与构建流程。
- `references/pattern-selection.md`
  用于判断当前需求适合哪一种 Skill 模式。
- `references/workflows.md`
  给出 Pipeline、Inversion、Reviewer、Generator 的结构参考。
- `references/output-patterns.md`
  提供常见输出模板，适合 Generator 类 Skill。
- `references/checklist-examples.md`
  提供 Reviewer 类 Skill 的 checklist 示例。

## 适合谁

- 想系统化构建 Agent Skill 的个人开发者
- 想统一 AI 协作规范的产品和工程团队
- 需要把 prompt 经验沉淀成可复用资产的 AI Builder
- 正在设计多步 Agent Workflow 的架构师

## 典型使用场景

- “帮我创建一个新的 Skill”
- “这个 Skill 太长了，怎么拆”
- “这个 Skill 为什么总是输出不稳定”
- “我该用 Generator 还是 Pipeline”
- “帮我把这个 Skill 改造成团队可维护的结构”
- “我想给团队建立一套统一的 Skill 设计 SOP”

## 快速开始

### 1. 明确目标

先定义：

- 这个 Skill 解决什么问题
- 用户会如何触发它
- 预期输出是什么

### 2. 选择设计模式

根据需求选择最合适的模式，必要时组合：

- 需求模糊，需要先问清楚：`Inversion`
- 输出固定，需要结构一致：`Generator`
- 需要质量评审与打分：`Reviewer`
- 任务复杂，必须分步执行：`Pipeline`
- 需要封装工具或规范：`Tool Wrapper`

### 3. 编写最小核心流程

让 `SKILL.md` 只保留真正决定行为的部分：

- 触发说明
- 核心流程
- 阶段或门控
- 何时加载哪个 reference

### 4. 把细节拆入 `references/`

不要把所有知识都塞进主文件。把详细规范、模板、checklist 和长说明下沉到引用文件中。

## 工作流

`Agent Skill Crafter` 推荐的标准路径是：

1. 明确场景、触发词与输出目标
2. 选定正确的 Skill 模式
3. 编写最小 `SKILL.md`
4. 补充 `references/` 里的规则与模板
5. 为复杂任务增加门控、阶段或质检
6. 用验证清单检查是否真正可复用

重点不在于写更多，而在于结构更对。

## For Teams

如果你在做团队级 Agent 能力建设，这个仓库可以直接作为：

- Skill Design Playbook
- Skill Review Baseline
- Prompt-to-Skill Refactoring Guide
- Agent Capability Standardization Layer

它的价值不只是生成一个 Skill，而是帮助团队对“什么是高质量 Skill”形成稳定共识。

## Roadmap

- [ ] 补充更多真实 Skill 案例
- [ ] 增加 before / after 重构示例
- [ ] 增加 `agents/openai.yaml` 级别的产品化元数据实践
- [ ] 增加更多可直接复用的模板与评审标准

## FAQ

<details>
<summary>这是 Google 官方项目吗？</summary>

不是。这个仓库基于 Google 官方 Agent Skill 设计思路进行整理、实现与扩展，但不代表任何官方背书。

</details>

<details>
<summary>这个仓库更像模板，还是方法论？</summary>

更准确地说，它是“可执行的方法论框架”。它不是简单模板合集，而是帮助你构建、重构和标准化 Skill 的设计系统。

</details>

<details>
<summary>它适合个人，还是团队？</summary>

两者都适合，但团队价值更大。个人可以快速提升 Skill 质量，团队则可以把它作为统一设计语言和协作基线。

</details>

## License

请根据你的仓库实际许可证补充或替换此部分。

## English

For the English homepage, see [README_EN.md](./README_EN.md).
