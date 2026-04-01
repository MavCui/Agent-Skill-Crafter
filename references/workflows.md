# Workflow Reference

多步工作流的设计模式和注意事项。

---

## 流水线（Pipeline）工作流

### 标准结构

```
## Step N — [名称]
[具体操作]

⚠️ 门控：[条件]
```

### 门控类型

| 类型 | 说明 | 示例 |
|------|------|------|
| 用户确认型 | 需要用户明确确认才能继续 | "Do NOT proceed until user confirms" |
| 质量达标型 | 质量检查通过才能继续 | "Fix all errors before proceeding" |
| 顺序执行型 | 上一步完成才能开始下一步 | "Only after Step 1 completes" |

### 常见错误

❌ **不要**这样写：
```
Step 1: Do X
Step 2: Do Y  
Step 3: Do Z (can skip to Z if user is in a hurry)
```

✅ **要这样写**：
```
Step 1: Do X
⚠️ 用户确认 X 的结果后才能进入 Step 2

Step 2: Do Y
⚠️ Y 必须通过 quality checklist 才能进入 Step 3

Step 3: Do Z
```

---

## 逆推（Inversion）工作流

### 标准结构

```
## Phase N — [名称]
[一次问一个问题，等待每个回答]

⚠️ 严格规则：[在所有问题回答完之前不要做什么]
```

### 问题设计原则

1. **从开放到具体**：先问"做什么"，再问"怎么做"
2. **一次只问一个**：避免信息过载
3. **明确跳过规则**：哪些可以跳过，哪些不能

### 常见错误

❌ **不要**这样写：
```
Phase 1: Ask user 5 questions at once
Phase 2: Start building immediately
```

✅ **要这样写**：
```
Phase 1 — Requirements Gathering
Q1: What problem does this solve?
Q2: Who are the users?
Q3: What scale?
⚠️ 在所有问题回答前，不要开始设计

Phase 2 — Technical Constraints
[Only appears after Phase 1 complete]
Q4: Deployment environment?
Q5: Tech stack preferences?
⚠️ 在所有问题回答前，不要开始实现
```

---

## 评审（Reviewer）工作流

### 评分标准

| 分数 | 含义 |
|------|------|
| 9-10 | 优秀，生产级代码 |
| 7-8 | 良好，有小问题 |
| 5-6 | 一般，有明显问题 |
| 3-4 | 较差，需要大改 |
| 1-2 | 不可接受 |

### 输出模板

```markdown
## Summary
[代码做什么 + 整体评价]

## Findings

### 🔴 Errors（必须修复）
- [位置] [问题描述] — [修复建议]

### 🟡 Warnings（应该修复）
- [位置] [问题描述] — [修复建议]

### 🔵 Info（建议考虑）
- [位置] [问题描述] — [修复建议]

## Score
[分数]/10 — [理由一句话]

## Top 3 Recommendations
1. [最有价值的改进]
2. [次要改进]
3. [第三位改进]
```

---

## 生成器（Generator）工作流

### 变量收集模板

```markdown
## 需要的变量

| 变量 | 问题 | 是否必填 |
|------|------|---------|
| topic | 这个文档的主题是什么？ | 必填 |
| audience | 目标读者是谁？ | 必填 |
| tone | 语气是正式/轻松/技术？ | 选填 |
| length | 期望长度？ | 选填 |
```

### 模板引用格式

```markdown
Step 1: 加载 'references/style-guide.md'
Step 2: 加载 'assets/output-template.md'
Step 3: 询问缺失变量
Step 4: 填充模板
Step 5: 验证输出包含所有章节
```
