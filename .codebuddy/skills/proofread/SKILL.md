---
name: proofread
description: 对讲稿 `.tex`、`.qmd` 或中文报告 `.md` 做只读校对。检查语法、错字、溢出、术语一致性，以及中文理解与下一步是否可执行；产出报告，不改动文件。用户说 "proofread"、"check for typos"、"copy-edit this"、"校对"、"检查中文是否自然" 或 "看看读者能不能看懂" 时使用，也可在讲义、审读或交付前使用。
description_zh: 对讲稿 `.tex`、`.qmd` 或中文报告 `.md` 做只读校对。检查语法、错字、溢出、术语一致性，以及中文理解与下一步是否可执行；产出报告，不改动文件。用户说 "proofread"、"check for typos"、"copy-edit this"、"校对"、"检查中文是否自然" 或 "看看读者能不能看懂" 时使用，也可在讲义、审读或交付前使用。
argument-hint: "[filename or 'all']"
allowed-tools: ["Read", "Grep", "Glob", "Write", "Agent", "Task"]
---

# 校对讲稿文件

按校对协议检查讲稿，报告发现的所有问题，**不**修改任何源文件。

## 步骤

1. **确定检查范围：**
   - 如果 `$ARGUMENTS` 是具体文件名，只检查该文件。
   - 如果 `$ARGUMENTS` 是 "all"，检查 `Slides/` 与 `Quarto/` 中的所有讲稿文件。

2. **为每个文件启动 proofreader 代理**，检查以下五类问题：

   **语法：**主谓和时态是否一致，冠词与介词使用是否正确。
   **错字：**拼写错误、查找替换留下的残留文字、重复用词。
   **溢出：**overfull hbox（LaTeX）、内容超出幻灯片边界（Quarto）。
   **一致性：**引文格式、记号和术语是否统一。
   **学术质量：**是否有口语化表达、漏词或拗口句式。

3. **中文产出增加独立读者验收。** 对 `.md` 报告及中文讲义，按 [`templates/chinese-readability-rubric.md`](../../../templates/chinese-readability-rubric.md) 交给未参与生成的代理阅读。代理先复述“做了什么、为什么、结果是什么、下一步由谁做什么”，再检查理解准确、衔接、句式自然、术语一致和可执行性。发现按 blocker/major/minor/nit 分级；纯风格偏好不得列为必修。机器字段、路径、公式和原始日志保留，普通英文报告标题不得冒充机器锚点。

4. **生成详细报告**，按文件列出每条发现，并写明：
   - 位置（行号或幻灯片标题）
   - 当前文字（问题所在）
   - 建议改法（应改成什么）
   - 类别与严重度

5. **将每份报告保存**到 `quality_reports/`：
   - `.tex` 文件保存为 `quality_reports/FILENAME_report.md`。
   - `.qmd` 文件保存为 `quality_reports/FILENAME_qmd_report.md`。
   - `.md` 报告保存为 `quality_reports/FILENAME_chinese_review.md`。

6. **不要修改源文件。** 本技能只生成报告；用户审阅报告后，再另行修改。

7. **向用户汇报摘要：**
   - 每个文件的问题总数。
   - 各类别的问题数量。
   - 最需要优先处理的问题。
