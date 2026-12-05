---
paths:
  - ".codebuddy/skills/lit-review/SKILL.md"
  - ".codebuddy/skills/research-ideation/SKILL.md"
  - ".codebuddy/skills/respond-to-referees/SKILL.md"
  - ".codebuddy/skills/review-paper/SKILL.md"
  - ".codebuddy/skills/interview-me/SKILL.md"
alwaysApply: false
---

# 完成后核验（反幻觉）

完成后核验与**开始前报告**相互对应。开始前报告包括技能级的 `## Phase 0`，例如 `/create-lecture`、`/data-analysis`；在并行派发流程中，则是 `.codebuddy/rules/orchestrator-protocol.md` §「RUN_CONFIG：在启动*之前*收集交互输入」所列出的 `RUN_CONFIG`。开始前检查确认系统在动手*之前*已经读取输入，完成后核验确认产出中的事实性断言在起草*之后*仍然成立，然后技能才能把结果交给用户。

**改写自：** Dhuliawala 等，2023，"Chain-of-Verification Reduces Hallucination in Large Language Models"（[arXiv:2309.11495](https://arxiv.org/abs/2309.11495)）。**独立性技巧**要求在不包含原始草稿的上下文中回答核验问题，本规则通过架构强制执行这一点：`claim-verifier` 作为一次独立的 `Agent` 调用运行，并从独立上下文启动。它从未见过草稿，因此其核验不是对原草稿判断的自我确认。*对话*分叉，包括 `/fork` 和 fork 模式的子任务，会继承对话并破坏这种独立性；核验绝不能使用分叉。

## 本条规则的适用范围

本规则适用于所有产出包含**可依据来源独立核验的事实性断言**的技能：

| 技能 | 高风险断言类型 |
|-------|----------------------|
| `/lit-review` | 引文（论文存在、作者、年份、发表处）；转述性断言（“Smith 2019 表明 X”） |
| `/research-ideation` | 「有人检验过这个吗？」这类否定性文献断言；数据集结构断言；估计量可行性断言 |
| `/respond-to-referees` | 关于实际修订的「我们在第 Y 页加了 X」这类断言 |
| `/review-paper`（`--peer` 模式） | 来自 WebSearch 的新颖性探查断言（「这篇论文的贡献是新的」／「与 Jones 2020 相似」） |
| `/interview-me` | 研究需求说明中提到的论文（如果有引用） |

本规则**不**适用于机械型技能，包括 `/compile-latex`、`/deploy`、`/extract-tikz`、`/commit`。这些技能的产出是编译结果，应由编译器等外部过程核验，而不是作为事实性文字核验。

## 四步链式核验（Chain-of-Verification，CoVe）协议

### 步骤 1 — 起草（技能正常的产出生成）

照常生成响应。即使草稿看似「显然正确」，也不能跳过完成后核验。

### 第 2 步 — 抽取断言

从草稿中找出每一个形如以下的断言：

- **引文断言：** “作者（年份）表明 X。”
- **存在性断言：** “名为 X 的数据集包含 Y 字段。”
- **数值事实：** “N = 10,000”／“系数 = 0.42”／“p < 0.01”
- **命名实体：** 研究者姓名、论文标题、发表处、包名
- **否定性文献断言：** “尚无研究考察 X。”

跳过：
- **意见**，例如「这是一个有前景的方向」，因为无法核验。
- **建议**，例如「用户可以试试对数设定」，因为它面向未来。
- **WorkBuddy 自己引入的定义**，例如「令 τ 表示处理效应」。

### 步骤 3 — 生成核验问题

为每条抽取出的断言写一个具体、可回答的问题。仅凭来源材料，问题的答案就必须能够确认或反驳该断言。好问题会明确点名来源，坏问题则过于开放。

| 坏问题 | 好问题 |
|-------------|--------------|
| 「作者（2021）讲的是校准吗？」 | 「在作者（2021）中，第 4 节给出的估计量准确名称是什么？」 |
| 「这个估计量需要正则条件吗？」 | 「作者（2021）第 4 节假设 2 要求的是单调响应，还是只要求连续？」 |

### 步骤 4 — 在独立上下文中作答，然后对账

使用 `Agent` 工具并设置 `subagent_type=claim-verifier`，调用 `claim-verifier`。这个具名子代理从**独立上下文**启动。**不要**使用 `/fork` 或 fork 模式的子任务等对话分叉，因为它们会连同草稿一起继承对话，破坏 CoVe 所依赖的独立性。交给子代理的内容只包括断言、核验问题和来源材料指针，**不要包含草稿。**

核验报告有三种结果：

- **PASS**：全部提取断言均已完成核验并计入 `reviewed`，且 0 HIGH、0 MED、0 `cannot-verify`、0 未审查项、0 核验器错误。EXPLAINED 是已审查终态，本身不阻止 PASS。返回草稿。
- **PARTIAL**：0 HIGH，但至少一项 MED、`cannot-verify`、`not-verifiable-claim-type`、未审查项或核验器错误。返回草稿时，把相应断言标为待复查并说明原因；有 `cannot-verify` 时不得称整篇草稿“已核验”。
- **FAIL**：至少一条 HIGH-WARN，包括权威来源直接反驳断言或积极证明引文伪造。根据核验者提供的证据，**重新生成受影响的章节**。重试 2 次后仍然失败时，返回最好的草稿版本，并用警告块明确列出所有不一致之处，不能悄悄发布已知错误的断言。

没有 DOI、没有 arXiv 记录、检索无结果或返回 `not_found`，都只说明本次无法核实，**不是伪造证明**。这些情况是 `cannot-verify`：暂时性检索故障记 MED-WARN，来源不可访问或现有检索不足记 LOW-WARN；不得仅凭检索缺位记 HIGH-WARN 或 FAIL。

数值或方向矛盾默认记 HIGH-WARN。只有请求中的 `author_alternative` 给出了具名且具体的替代解释，能够说明差距时，才可记为 EXPLAINED；空白或含糊的替代解释不能降级。经权威来源积极证明伪造的引文绝不能记为 EXPLAINED。

## 输出契约

每个适用本规则的技能，都必须在响应中包含结构化的完成后核验块。该块可以由用户折叠，并按需显示：

```markdown
## 完成后核验

**提取断言数：** N
**reviewed：** R（独立上下文中的 `claim-verifier` 代理）
**supported：** S
**contradicted：** C
**cannot-verify：** V
**EXPLAINED：** E
**not-verifiable-claim-type：** T（不计入 reviewed）
**unreviewed / 核验器错误：** U（均不计入 reviewed 或 cannot-verify）
**严重度计数：** HIGH-WARN：H | MED-WARN：M | LOW-WARN：L
**核验结果：** PASS | PARTIAL | FAIL → 已重新生成

### 已支持项

| ID | 断言 | 证据 |
|----|------|------|
| C1 | [断言] | [来源与位置] |

### 无法核验项（建议用户复核）

- **C4** — [具体原因，例如来源有付费墙]

### 矛盾项（已重新生成）

- **C3** — 原草稿：“N = 10,000”；来源显示：“N = 1,000”。最终答复已更正。

### EXPLAINED（有记录的分歧）

- **C5** — [证据、差距及该断言的具体 `author_alternative`]
```

## 核验失败时默认阻止交付

- 如果核验代理报错、返回畸形输出或超时，**不要悄悄发布草稿。**必须显示以下提示：
  > 「完成后核验失败（核验器错误：…）。草稿未经独立检查。请把输出视为暂定。」
- 这与开始前检查的失败时默认拒绝约定相对应。流程开始出错时，幻觉核验最有价值；此时静默失败的代价也最高。

## 退出选项

在 `/lit-review`、`/research-ideation`、`/respond-to-referees` 和 `/interview-me` 中，`--no-verify` 标志会跳过完成后核验。它适用于对速度敏感的迭代，或用户本人正在阅读来源材料的情况。每个技能的参数提示都必须写明这个退出选项。`/review-paper` 是例外：它没有 `--no-verify`，而是通过 `--no-novelty-check` 直接跳过新颖性探查。只要运行了探查，就必须执行完成后核验。

## 交叉引用

- `.codebuddy/agents/claim-verifier.md` —— 独立上下文的核验器。
- `.codebuddy/rules/review-fencing.md` —— 同一纪律的环境一侧：独立上下文并不能阻止审读者访问当前仓库中的文件。
- `.codebuddy/skills/verify-claims/SKILL.md` —— 面向用户的包装，用于对任意文本做临时核验。
- `.codebuddy/rules/orchestrator-protocol.md` —— 开始前检查（输入一侧）：`RUN_CONFIG` 的开始前报告，以及各技能的 `## Phase 0` 开始前报告。
- `.codebuddy/rules/cross-artifact-review.md` —— 跨产物审查依据预先定义的检测信号识别论文与代码的依赖；完成后核验检查草稿中的事实性断言。
- `.codebuddy/rules/summary-parity.md` —— 反对枚举式摘要与其正文漂移的规则；完成后核验是草稿内容上的事实等价物。
