<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="Agent Skill Crafter：即将拼合的榫卯" width="100%">
</p>

# Agent Skill Crafter

**中文** · [English](README_EN.md)

**一个教 Agent 设计 Skill 的 Skill。**

Skill 不听话的时候，多数人会再加一段说明。但问题往往不在措辞：可能是评审和执行混在了一起，也可能是还没问清需求就动手了。Skill Crafter 从结构入手，先判断这件事适合哪种模式，再写 `SKILL.md` 的第一行。

<p align="center">
  <img src="./assets/figure-joints-zh.svg" alt="五种榫卯对应五种模式。Tool Wrapper 是用到时才套上的木箍；Generator 是齿形一致的指接榫；Reviewer 是贴着木料的直角尺；Inversion 先开榫眼，榫头还没有做；Pipeline 是带三枚编号木销的阶梯搭接。" width="100%">
</p>

## 从症状找模式

| 你的 Skill | 适合用 | 怎么改 |
|---|---|---|
| 每次输出的格式都不一样 | **Generator** | 加一份模板，只填变量 |
| 没弄懂需求就开始做 | **Inversion** | 分阶段提问，问完之前不动手 |
| 跳步骤，或者做着做着乱了 | **Pipeline** | 拆开步骤，每步之间设关口 |
| 凭感觉给自己打分 | **Reviewer** | 把标准移到单独的检查清单 |
| 每次都带着一整本手册 | **Tool Wrapper** | 用到这个工具时才加载规范 |

拿不准的话，[模式选择指南](references/pattern-selection.md)为每种模式准备了一句话测试，也写明了什么时候不该用。

## 试一试

```bash
npx skills add https://github.com/MavCui/Agent-Skill-Crafter
```

安装后的名字是 `skill-crafter`。也可以手动安装，把仓库克隆到 Agent 的 Skill 目录。

```text
帮我创建一个写产品周报的 Skill。

这个 Skill 每次输出的格式都不一样，该用哪种模式？

这份 SKILL.md 有 600 行，帮我拆开。
```

## 一个 Skill 是怎么做出来的

1. **场景。** 用户会怎么说，应该得到什么？
2. **模式。** 选一种，或者组合两种。
3. **目录。** 按需创建 `references/`、`assets/` 和 `scripts/`。
4. **主干。** `SKILL.md` 只写决策，不堆细节。
5. **细节。** 长规则、模板和清单放进 `references/`。
6. **验收。** 对照七项清单：触发场景清楚、关口明确、内容不重复。

## 工作台上有什么

| 文件 | 什么时候打开 |
|---|---|
| [`SKILL.md`](SKILL.md) | 完整方法，含五种模式的骨架和四个完整示例 |
| [`pattern-selection.md`](references/pattern-selection.md) | 选择或组合模式 |
| [`workflows.md`](references/workflows.md) | 编写关口和提问阶段，附常见错误 |
| [`output-patterns.md`](references/output-patterns.md) | 需要输出模板 |
| [`checklist-examples.md`](references/checklist-examples.md) | 需要代码、文档、PRD 或安全评审清单 |

## 致谢

五种模式出自 Shubham Saboo 与 Lavi Nigam 的文章 [5 Agent Skill Design Patterns Every ADK Developer Should Know](https://lavinigam.com/posts/adk-skill-design-patterns/)，由 Google Cloud 发布推广。他们的[示例代码](https://github.com/lavinigam-gcp/build-with-adk/tree/main/adk-skill-design-patterns)也值得一读。本仓库把这些模式整理成一套可以直接使用的方法，是独立项目，与 Google 没有从属关系。

## 许可证

采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可：可用于个人、研究和教育等非商业用途，**禁止商用**。
