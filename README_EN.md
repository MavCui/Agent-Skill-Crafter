<p align="center">
  <img src="./assets/readme-cover.webp" alt="Agent Skill Crafter: timber joints about to be assembled" width="100%">
</p>

# Agent Skill Crafter

[中文](README.md) · **English**

**A skill that helps your agent design better skills.**

When a skill misbehaves, the usual fix is to add another paragraph of instructions. Often the wording was never the problem: a review was tangled up with the work, or the agent began before it understood the request. Skill Crafter starts with the structure, and asks which pattern the job needs before a line of `SKILL.md` is written.

<p align="center">
  <img src="./assets/figure-joints.svg" alt="Five timber joints stand for five patterns. Tool Wrapper is a sleeve that slides on when needed. Generator is a finger joint with identical teeth. Reviewer is a try square held against the work. Inversion cuts the mortise before the tenon exists. Pipeline is a stepped scarf joint with three numbered pegs." width="100%">
</p>

## Start from the symptom

| Your skill… | Reach for | What changes |
|---|---|---|
| Returns a different format every time | **Generator** | Add a template and fill in its variables |
| Starts work before it understands | **Inversion** | Ask in phases, with no building until the last answer |
| Skips steps or loses track | **Pipeline** | Split the steps and put a gate between them |
| Grades its own work on instinct | **Reviewer** | Move the criteria into a separate checklist |
| Carries a whole manual in every prompt | **Tool Wrapper** | Load the reference only when the tool is in use |

Not sure? The [pattern guide](references/pattern-selection.md) has a one-line test for each, and lists when not to use it.

## Try it

```bash
npx skills add https://github.com/MavCui/Agent-Skill-Crafter
```

It installs as `skill-crafter`. To install by hand, clone the repository into your agent's skills directory.

```text
Create a skill that writes our weekly product report.

This skill keeps producing different formats. Which pattern would fix it?

This SKILL.md is 600 lines long. Help me split it.
```

The skill's instructions are written in Chinese; you can work with it in English.

## How a skill gets built

1. **Scene.** What will the user say, and what should come back?
2. **Pattern.** Choose one, or combine two.
3. **Folder.** Create `references/`, `assets/` and `scripts/` only as needed.
4. **Core.** Write a `SKILL.md` that holds decisions, not detail.
5. **Detail.** Move long rules, templates and checklists into `references/`.
6. **Check.** Go through the seven-point list: a clear trigger, explicit gates, nothing repeated.

## On the bench

| File | Open it for |
|---|---|
| [`SKILL.md`](SKILL.md) | The method, with a skeleton for each pattern and four full examples |
| [`pattern-selection.md`](references/pattern-selection.md) | Choosing between patterns, and combining them |
| [`workflows.md`](references/workflows.md) | Writing gates and interview phases, with common mistakes |
| [`output-patterns.md`](references/output-patterns.md) | Output templates |
| [`checklist-examples.md`](references/checklist-examples.md) | Review checklists for code, documents, PRDs and security |

## Credits

The five patterns come from [5 Agent Skill Design Patterns Every ADK Developer Should Know](https://lavinigam.com/posts/adk-skill-design-patterns/) by Shubham Saboo and Lavi Nigam, shared by Google Cloud. Their [reference code](https://github.com/lavinigam-gcp/build-with-adk/tree/main/adk-skill-design-patterns) is worth reading too. This repository turns the patterns into a working method. It is an independent project, not affiliated with Google.

## License

Source-available under [PolyForm Noncommercial 1.0.0](LICENSE). Personal, research and educational use is allowed; **commercial use is not**.
