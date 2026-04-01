# Skill Crafter

[中文版](./README.md) | English

> A strategic builder for high-quality agent skills.

Built around Google's official Agent Skill methodology and the five core design patterns, `Skill Crafter` does more than help you write a `SKILL.md`. It helps you design the **role, structure, interaction model, gating logic, and reuse strategy** of a skill from the start.

This repository is not about prompt decoration. It is about Skill Engineering:

- patterns over prompt sprawl
- structure over improvisation
- reusable systems over one-off instructions

---

## Why This Exists

Most skills still stop at two shallow goals:

1. get the format right
2. add more instructions

That is not enough.

What actually determines the quality ceiling of a skill is:

- whether the problem is defined clearly
- whether the right design pattern is chosen
- whether generation, review, clarification, and execution are separated properly
- whether the skill can produce stable outcomes under real task complexity

`Skill Crafter` turns that into a practical system.

---

## Positioning

`Skill Crafter` is built for AI builders, agent designers, and automation architects who need to:

- create a new skill from scratch
- refactor an existing skill that became noisy or fragile
- establish a consistent internal skill design SOP
- turn ad-hoc prompts into maintainable capability modules

If a typical skill only makes the model "able to do something," `Skill Crafter` aims to make that capability:

- stable
- controllable
- extensible
- reusable at team scale

---

## The Method

This repository operationalizes Google's five official Agent Skill design patterns into a reusable framework:

| Pattern | Solves | Best For |
|---|---|---|
| `Tool Wrapper` | Teaches the agent a tool, framework, or internal convention on demand | framework experts, internal standards, domain wrappers |
| `Generator` | Makes outputs consistent and predictable | PRDs, reports, proposals, templated documents |
| `Reviewer` | Separates evaluation logic from execution logic | code review, content audit, security review |
| `Inversion` | Forces understanding before action | discovery, planning, architecture discussions |
| `Pipeline` | Makes multi-step work explicit and gated | staged generation, implementation workflows |

These patterns are not presented as theory. They are used here as a design language.

---

## Differentiators

Compared with typical skill template repositories, `Skill Crafter` stands out in five ways:

### 1. Methodology first

It solves skill design before documentation cosmetics.

### 2. Based on official pattern thinking

It is not a loose collection of personal prompt habits. It is structured around Google's official Agent Skill pattern model.

### 3. Logic separated from detail

Core workflow stays in `SKILL.md`; detailed rules live in `references/`. This keeps context lean and maintenance practical.

### 4. Ready for production reuse

It works for solo builders, but its real value appears at team level, where consistency and longevity matter.

### 5. Beyond prompt writing

Most people are still writing prompts. This repository is already designing capability systems.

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

### What Each File Does

- `SKILL.md`
  The main skill definition, including positioning, the five-pattern framework, refactoring guidance, and the build workflow.
- `references/pattern-selection.md`
  A selection guide for choosing the right pattern for a given use case.
- `references/workflows.md`
  Workflow references for Pipeline, Inversion, Reviewer, and Generator structures.
- `references/output-patterns.md`
  Output templates for generator-style skills.
- `references/checklist-examples.md`
  Review checklist examples for reviewer-style skills.

---

## Typical Use Cases

- "Create a new skill for me"
- "This skill is too long. How should I split it?"
- "Why is this skill producing unstable output?"
- "Should this be a Generator or a Pipeline?"
- "Help me refactor this skill into something maintainable"
- "I want a standardized skill design SOP for my team"

---

## Operating Flow

The working path is deliberately simple:

1. define the scenario, triggers, and expected output
2. choose the right design pattern
3. write the minimum viable core workflow in `SKILL.md`
4. move detailed rules into `references/`
5. add gating, phases, review, or templates where needed
6. validate the skill against a practical checklist

The goal is not to write more. The goal is to structure better.

---

## Team Value

For teams building serious agent systems, this repository can function as a:

- skill design playbook
- skill review baseline
- prompt-to-skill refactoring guide
- capability standardization layer

Its value is not limited to generating a skill. It helps teams align on what a good skill actually is.

---

## Strategic View

In the agent era, the scarce asset is not another template. It is:

- reusable capability structure
- transferable design discipline
- the ability to turn complex work into executable flows

`Skill Crafter` is built for that layer.

It represents a more advanced way to build skills:
from prompt composition to agent capability architecture.

---

## Notes

- This repository is implemented from and organized around Google's official Agent Skill design direction, but it is not an official Google product.
- The current version stays intentionally lean and focused on structure, methodology, and reuse.
- If you want to productize it further, the next logical additions are:
  - `agents/openai.yaml`
  - richer `assets/` templates
  - example skill case studies
  - before/after refactoring examples

---

## Summary

`Skill Crafter` is not a generic skill template.

It is a builder that turns Google's official Agent Skill pattern model into a practical, reusable, and extensible engineering method.

If you want your skills to become durable assets instead of disposable prompts, this is a strong starting point.
