<div align="center">

# Agent Skill Crafter

### Turn agent skills from prompt bundles into reusable capability architecture

<p>
  <a href="https://github.com/ZhanlinCui/Agent-Skill-Crafter/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ZhanlinCui/Agent-Skill-Crafter?style=social"></a>
  <a href="https://github.com/ZhanlinCui/Agent-Skill-Crafter/blob/main/README.md"><img alt="Chinese README" src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-black"></a>
  <a href="https://github.com/ZhanlinCui/Agent-Skill-Crafter/blob/main/SKILL.md"><img alt="Skill File" src="https://img.shields.io/badge/SKILL-Core-blue"></a>
  <img alt="Methodology" src="https://img.shields.io/badge/Methodology-Google%20Agent%20Skill%20Patterns-111111">
</p>

<p>
  <a href="#why-it-matters">Why</a> ·
  <a href="#core-patterns">Patterns</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="./README.md">中文版</a>
</p>

</div>

> `Agent Skill Crafter` is a builder for agent designers, AI product teams, and advanced prompt engineers who want to build better skills with stronger structure.  
> It is organized around Google's official Agent Skill design direction, but its real goal is not to help you "fill out a `SKILL.md`". Its goal is to help you design the **role, structure, workflow, gating logic, and reuse model** of a skill correctly.

## Optional Showcase

> Optional: Place a landing-page image, product preview, architecture diagram, or repo banner here.

## Demo

> Optional: Add a YouTube, Loom, Bilibili, or product demo link here.

## Why It Matters

Most agent skills still stop at two shallow layers:

1. getting the YAML/frontmatter right
2. adding more instructions

That is not enough.

The real quality ceiling of a skill depends on whether it:

- defines the problem clearly
- chooses the right design pattern
- separates generation, review, clarification, and execution
- stays structurally stable under real task complexity
- can be reused by a team instead of consumed once

`Agent Skill Crafter` is built for that layer.

## What It Is

This repository is not a generic template pack. It is a practical framework for building agent skills with more rigor. It helps you:

- create a high-quality skill from scratch
- refactor a skill that became noisy, long, or unstable
- establish a team-level skill design SOP
- upgrade ad-hoc prompts into maintainable capability modules

If a typical skill only makes the model "able to do something," `Agent Skill Crafter` is designed to make that capability:

- more stable
- more controllable
- easier to extend
- better suited for long-term reuse

## Core Patterns

The foundation of this repository comes from Google's five recommended Agent Skill design patterns, organized here into a practical construction language:

| Pattern | What It Solves | Best For |
|---|---|---|
| `Tool Wrapper` | Teaches the agent a tool, framework, or internal convention on demand | framework experts, internal standards, focused domain wrappers |
| `Generator` | Makes outputs consistent and predictable | PRDs, reports, proposals, templated documents |
| `Reviewer` | Separates evaluation logic from execution logic | code review, content review, security review |
| `Inversion` | Forces understanding before action | clarification, planning, architecture design |
| `Pipeline` | Makes complex work explicit, gated, and sequential | staged delivery, complex implementation workflows |

These patterns are not presented as theory. They are the structural spine of the skill.

## Why It Wins

Compared with common README-or-template-style skill repositories, `Agent Skill Crafter` stands out in five ways:

### 1. Methodology comes before formatting

It solves how a skill should be designed before worrying about cosmetic structure.

### 2. It is grounded in official pattern thinking

This is not a loose collection of personal prompt tricks. It is shaped around Google's official Agent Skill pattern model.

### 3. It separates workflow from detail payload

`SKILL.md` keeps the core decision logic, while detailed rules move into `references/`. That keeps context lean and maintenance practical.

### 4. It scales from individual use to team reuse

It works for solo builders, but it becomes much more valuable when used as a shared design language for teams.

### 5. It upgrades prompt writing into skill engineering

Most people are still refining prompts. `Agent Skill Crafter` is already operating at the capability-system layer.

## Tech Stack

This repository is not a traditional software application, but it still has a clear technical composition:

| Layer | Stack |
|---|---|
| Methodology | Google Agent Skill design patterns |
| Core Format | Markdown + YAML frontmatter |
| Skill Runtime | Codex-compatible skill structure |
| Knowledge Layer | `references/` progressive disclosure |
| Output Design | Structured workflows, templates, checklists |
| Delivery Surface | GitHub repository homepage + reusable skill assets |

## Repository Structure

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

### Key Files

- `SKILL.md`
  The core skill definition with the design patterns, refactoring guide, and build workflow.
- `references/pattern-selection.md`
  Helps determine which pattern fits a given task.
- `references/workflows.md`
  Provides structural guidance for Pipeline, Inversion, Reviewer, and Generator flows.
- `references/output-patterns.md`
  Contains reusable output templates for generator-style skills.
- `references/checklist-examples.md`
  Contains checklist examples for reviewer-style skills.

## Who This Is For

- individual builders who want to systematize agent skill design
- product and engineering teams that want consistent AI collaboration standards
- AI builders who want to turn prompt know-how into reusable assets
- architects designing multi-step agent workflows

## Typical Use Cases

- "Help me create a new skill"
- "This skill is too long. How should I split it?"
- "Why is this skill producing unstable output?"
- "Should I use Generator or Pipeline?"
- "Help me refactor this skill into something maintainable for a team"
- "I want a standardized skill design SOP for my organization"

## Quick Start

### 1. Define the goal

Start with:

- what problem the skill solves
- how a user will trigger it
- what output it should produce

### 2. Choose the right pattern

Select the structure that matches the task:

- ambiguous request that needs clarification: `Inversion`
- fixed output shape that needs consistency: `Generator`
- quality review or scoring: `Reviewer`
- complex task that must run in stages: `Pipeline`
- tool or convention packaging: `Tool Wrapper`

### 3. Write the minimum core workflow

Keep `SKILL.md` focused on the parts that actually drive behavior:

- trigger description
- core workflow
- phases or gates
- when to load which reference file

### 4. Move detail into `references/`

Do not overstuff the main file. Move long rules, templates, checklists, and supporting detail into reference files.

## Operating Flow

The recommended path is:

1. define the scenario, triggers, and desired output
2. choose the right skill pattern
3. write the smallest useful `SKILL.md`
4. add rules and templates in `references/`
5. add gates, phases, or review layers for complex work
6. validate whether the skill is actually reusable

The goal is not to write more. The goal is to structure better.

## For Teams

If you are building shared agent capability inside a team, this repository can act as a:

- skill design playbook
- skill review baseline
- prompt-to-skill refactoring guide
- capability standardization layer

Its value is not limited to generating a skill. It helps teams align on what a high-quality skill actually looks like.

## Roadmap

- [ ] Add more real skill case studies
- [ ] Add before/after refactoring examples
- [ ] Add more productized `agents/openai.yaml` practices
- [ ] Add more reusable templates and review standards

## FAQ

<details>
<summary>Is this an official Google project?</summary>

No. This repository is informed by and organized around Google's official Agent Skill design direction, but it is not an official Google product or endorsement.

</details>

<details>
<summary>Is this mainly a template repo or a methodology repo?</summary>

More accurately, it is an executable methodology framework. It is not just a template collection; it is a system for building, refactoring, and standardizing skills.

</details>

<details>
<summary>Is it better for individuals or teams?</summary>

Both, but the leverage is higher for teams. Individuals can build better skills faster, while teams can use it as a shared design language and operating baseline.

</details>

## License

Replace this section with the actual license used by the repository.

## 中文版

中文版主页见 [README.md](./README.md).
