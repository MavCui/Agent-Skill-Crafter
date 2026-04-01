# Skill Crafter

中文版 | [English](./README_EN.md)

> A strategic builder for high-quality agent skills.

基于 Google 官方 Agent Skill 方法论与 5 大设计模式打造，`Skill Crafter` 不只是帮你“写一个 `SKILL.md`”，而是把 **Skill 的定位、结构、交互、门控与复用方式** 设计清楚。

它面向的不是简单模板拼接，而是更高阶的 Skill Engineering:

- 用模式而不是堆提示词
- 用结构而不是靠模型临场发挥
- 用可复用的方法论而不是一次性 prompt

---

## Why It Matters

大多数 Skill 仍停留在两个阶段：

1. 把格式写对
2. 把说明写长

这远远不够。

真正决定 Skill 上限的，不是 frontmatter 是否完整，而是：

- 它解决的问题是否被定义清楚
- 它是否选对了设计模式
- 它是否把执行、评审、澄清、生成拆成了正确结构
- 它是否能在复杂任务中稳定地产生一致结果

`Skill Crafter` 的核心价值，就是把这件事体系化。

---

## Positioning

`Skill Crafter` 是一个面向 AI Builder、Agent Designer、Automation Architect 的 Skill 构建器，用来：

- 从零设计高质量 Skill
- 重构已有但结构混乱的 Skill
- 为团队建立统一的 Skill 设计 SOP
- 把经验型 prompt 升级为可维护、可扩展、可复用的能力模块

如果说普通 Skill 只是“让模型会做一件事”，那么 `Skill Crafter` 的目标是让这件事：

- 更稳定
- 更可控
- 更易扩展
- 更适合团队化沉淀

---

## The Core Method

这个仓库的底层方法，来自 Google 官方推荐的 Agent Skill 五大设计模式，并将其工程化为可直接复用的 Skill 构建框架：

| Pattern | Solves | Best For |
|---|---|---|
| `Tool Wrapper` | 让 Agent 临时掌握某工具、框架或内部规范 | 框架专家、内部规范、专项能力封装 |
| `Generator` | 让输出结构稳定、一致、可预测 | PRD、报告、方案、模板化文档 |
| `Reviewer` | 让评审逻辑独立于执行逻辑 | Code review、内容审查、安全检查 |
| `Inversion` | 让 Agent 先理解，再行动 | 需求澄清、规划、架构设计 |
| `Pipeline` | 让复杂流程可分步、可门控、不可跳步 | 多阶段生成、复杂实施流程 |

这 5 个模式不是概念介绍，而是 `Skill Crafter` 的设计语言。

---

## What Makes It Different

相较于常见的 Skill 模板仓库，`Skill Crafter` 的差异化优势在于：

### 1. It is methodology-first

它首先解决“应该怎么设计”，而不是“README 怎么写、目录怎么摆”。

### 2. It is built on official design patterns

它不是个人经验拼接，而是建立在 Google 官方 Agent Skill 设计范式之上的系统实现。

### 3. It separates logic from payload

`SKILL.md` 只保留核心流程与触发规则，详细规范下沉到 `references/`，既减少上下文污染，也提高维护性。

### 4. It is designed for production-grade reuse

它适合个人使用，更适合团队沉淀。你可以把它当作 Skill 设计规范、评审标准和重构框架来长期使用。

### 5. It upgrades prompt writing into Skill engineering

多数人还在“写提示词”，`Skill Crafter` 已经进入“设计能力系统”的阶段。

---

## Repository Structure

```text
skill-crafter/
├── SKILL.md
├── README.md
├── README_EN.md
└── references/
    ├── pattern-selection.md
    ├── workflows.md
    ├── output-patterns.md
    └── checklist-examples.md
```

### File Roles

- `SKILL.md`
  核心 Skill 定义。包含定位、模式体系、重构指南与构建流程。
- `references/pattern-selection.md`
  模式选择指南，帮助判断当前任务属于哪一类 Skill。
- `references/workflows.md`
  多阶段工作流参考，覆盖 Pipeline、Inversion、Reviewer、Generator 的结构写法。
- `references/output-patterns.md`
  常见输出模板参考，适合 Generator 类 Skill。
- `references/checklist-examples.md`
  Reviewer 类 Skill 的 checklist 示例，可直接复用或改造。

---

## Typical Use Cases

- “帮我创建一个新的 Skill”
- “这个 Skill 太长了，怎么拆”
- “这个 Skill 为什么经常输出不稳定”
- “我该用 Generator 还是 Pipeline”
- “帮我把这个 Skill 改造成可评审、可维护的结构”
- “我想给团队建立一套统一的 Skill 设计 SOP”

---

## Workflow

使用 `Skill Crafter` 的标准路径非常清晰：

1. 明确任务场景、触发词与预期输出
2. 选择合适的设计模式
3. 编写 `SKILL.md` 的最小核心流程
4. 把详细规则拆入 `references/`
5. 为复杂任务加入门控、阶段、评审或模板
6. 用验证清单检查 Skill 是否真正可用

这套流程的重点不在“写得更多”，而在“结构更对”。

---

## For Teams

如果你在做团队级 AI 协作，这个仓库尤其有价值。它可以作为：

- Skill Design Playbook
- Skill Review Baseline
- Prompt-to-Skill Refactoring Guide
- Agent Capability Standardization Layer

它的意义不只是生成 Skill，而是让团队对“什么是一个好 Skill”形成共识。

---

## Strategic View

Agent 时代真正稀缺的，不是再多一个模板，而是：

- 能稳定复用的能力结构
- 能被团队继承的方法体系
- 能把复杂任务拆成可执行流程的设计能力

`Skill Crafter` 正是在做这件事。

它代表的是一种更领先的 Skill 构建方式：
从 prompt 编排，进入 agent capability architecture。

---

## Notes

- 本仓库基于 Google 官方 Agent Skill 设计思路进行实现与整理，但不代表任何官方背书。
- 当前内容聚焦于方法论与结构设计，保持轻量、清晰、可扩展。
- 如果你希望继续产品化，可以进一步补充：
  - `agents/openai.yaml`
  - 更完整的 `assets/` 模板
  - 示例 Skill case studies
  - Before/After 重构案例

---

## Summary

`Skill Crafter` 不是一个普通的 Skill 模板。

它是一个把 Google 官方 Agent Skill 设计范式，转化为可执行、可复用、可扩展工程方法的构建器。

如果你希望你的 Skill 不只是“能跑”，而是能真正成为长期资产，这个仓库就是一个很强的起点。
