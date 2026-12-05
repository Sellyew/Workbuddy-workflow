# 中文化规范（Translation Conventions）

本文件是本仓库**全部中文文本的统一规范**。任何翻译本仓库文档的人或代理，动手前必须先读完本文件。
违反本文件的翻译即使「读起来更通顺」，也算缺陷——因为本仓库有一批**门禁脚本会读取正文**；改写措辞后，脚本可能匹配不到目标且不显式报错，导致检查失效。

---

## 1. 总原则

1. **只翻译说明文字，不改动机器读取的内容。** 面向人的说明文字译成中文；面向机器的标识符、路径、命令、配置字段、正则、代码原样保留。
2. **保留信息点，不拘泥于英文句界。** 不增删实质内容，不「顺手改进」，不补充原文没有的例子或结论；可以按中文习惯拆句、并句、重组语序和段落。条目数、表格行数、编号必须与原文一致。
3. **术语自然。** 见 §5 术语表；默认译法可按语境调整，不强求逐字唯一。首次出现应写「中文（English）」，后文沿用中文；技术标识符不译。
4. **标题可译，但受 §3 机器锚点约束。** 译了标题就必须同步修正指向它的锚点链接（见 §7）。

### 1.1 中文成稿标准（ZH-01～ZH-10）

- **ZH-01 叙述与清单各归其位。** 解释、论证和因果关系写成连贯段落；只有并列的步骤、条件、选项或发现才用清单。不要把一句正常叙述硬拆成项目符号，也不要把必须逐项核对的内容埋进长段。
- **ZH-02 按中文语序组织。** 先交代对象、条件和范围，再给出动作或结论。拆开英文的多层修饰与从句，必要时调整句序和段序，不保留英文句子的骨架。
- **ZH-03 用动词推动句子。** 优先写清「谁做什么」，把名词化表达改成自然的动词表达；删掉不承担含义的「进行」「实现」「关于」「的」字链和生硬被动句。
- **ZH-04 破折号与括号只在需要时用。** 不因英文有破折号或括号就照搬；能用逗号、冒号或独立句子说清的，就不层层插入。代码、命令、数学记号和必要限定语不在此列。
- **ZH-05 术语服从语境。** §5 是默认译法，不是逐字唯一的模具；同一概念应避免无意义的换名，但可选择符合上下文的自然等义表达。命令、字段、工具名、路径等技术标识符始终原样保留。
- **ZH-06 实质含义不得丢失。** 逐点保住行为主体、条件、否定、范围、语气强度、数字、因果、限制与例外。通顺不能靠删限定、强化断言或把相关关系改写成因果关系来换取。
- **ZH-07 机器锚点是明确例外。** §2～§4 列出的代码、锚点与计数断言优先原样保留；普通说明文字不强制套用固定句式。确需改动受门禁约束的锚点时，必须同步修改检查器并验证所有引用位置；能保留就不要改。
- **ZH-08 触发词写真实中文。** 中文 `description` 要包含目标用户真会说的中文说法，不把英文触发词逐字硬译，也不只保留英文触发词。英文说法可作为补充，不能替代中文触发语。
- **ZH-09 不因难译留下英文整句。** 除代码、机器锚点、原文引语和确有必要的专有表达外，说明文字必须完成中文化。遇到难句就拆分、重组或调整段落，不得把英文原句直接留给读者。
- **ZH-10 成稿做三道核对。** 先对照原文逐点核对信息，再朗读成稿、修掉拗口与歧义，最后对照源码、证据台账或实测结果核对机制断言；不能用「读起来顺」代替事实核验。

### 1.2 用户产出中文契约

所有面向用户的产出都遵守以下边界，包括技能直接回复、生成文档和报告模板：

1. **可见内容默认中文。** 可见标题、提问、错误原因和下一步默认使用自然中文，不把普通英文标签或英文整句留给用户。
2. **只保留真正的机器内容。** 可执行代码、命令、配置、字段、枚举值和 §2～§4 的机器输入原样保留。代码块或行内代码的格式本身不构成豁免：给用户阅读或填写的报告、检查清单与交付说明模板，即使置于 `markdown` 围栏中，其可见标题、标签、占位说明、提问、错误原因和下一步仍须中文；其中的机器锚点不译。
3. **首次术语给出对照。** 专业术语首次出现写「中文（English）」，后文使用中文；技术标识符、路径、命令和原始日志不在此列。
4. **用独立读者验收。** 中文产出按 [`templates/chinese-readability-rubric.md`](../templates/chinese-readability-rubric.md) 复述“做了什么、为什么、结果、下一步”，再检查理解和可执行性；不能用 `/humanize` 或英文 AI 腔检测替代中文读者验收。

---

## 2. 不翻译（原样保留，逐字节不动）

| 类别 | 例子 |
|---|---|
| YAML frontmatter 的键名 | `name:` `description:` `paths:` `tools:` `model:` `allowed-tools:` `argument-hint:` `alwaysApply:` `enabled:` `category:` `tags:` |
| YAML 中的机器值 | `model: lite`、`paths: - "Slides/**/*.tex"`、`allowed-tools: ["Read","Bash"]`、`name: deploy` |
| 可执行代码与机器输入代码块 | ` ```bash ` / ` ```yaml ` / ` ```python ` / ` ```latex ` 围栏内的可执行代码、配置与注释；**用户报告模板不适用本行，按 §1.2 中文化** |
| 行内代码 | 可执行代码、机器输入及技术标识符的 `` `...` `` 内容；用户报告模板中的可见文字按 §1.2 处理 |
| 路径与文件名 | `.codebuddy/rules/quality-gates.md`、`scripts/backtest.py`、`Preambles/header.tex` |
| 命令与参数 | `git commit`、`quarto render`、`xelatex -interaction=nonstopmode`、`--peer`、`--adversarial` |
| 技能 / 代理 / 钩子 / 脚本名 | `/review-paper`、`claim-verifier`、`git-guardrails.py`、`hook-runner.sh` |
| 字段名与枚举值 | `RUN_CONFIG`、`subagent_type`、`verdict: "confirmed"`、`mechanical: true` |
| 判定词（保留大写英文） | `PASS` / `REVISE` / `BLOCK` / `CRITICAL` / `MAJOR` / `MINOR` / `FINDING` / `SCORECARD` / `NEEDS-HUMAN` / `JUDGE-HALLUCINATED` |
| 工具名 | `Read` `Write` `Edit` `MultiEdit` `Bash` `Grep` `Glob` `Agent` `Task` `Skill` |
| 模型层名 | `Opus` `Sonnet` `Haiku` `Fable`（层名保留；本平台映射见 `.codebuddy/rules/model-routing.md`） |
| 外部专有名词 | GitHub、Quarto、Beamer、TikZ、LaTeX、XeLaTeX、RevealJS、Stata、CRAN、DOI、BibTeX |
| URL、DOI、引文条目 | 全部原样 |
| HTML 注释标记 | `<!-- ... -->` 内的**标记本身**；标记内的说明文字可译，但 `<!-- BEGIN rubric` / `<!-- END rubric` / `<!-- CURRENT:` / `<!-- model-allow -->` 这些**关键字不得改动** |
| Markdown 结构 | 表格分隔行 `|---|`、列表符号、引用符号 `>`、围栏 |

---

## 3. 机器锚点（结构标识，**必须保持英文原样**）

以下字符串由 `scripts/` 下的门禁脚本用正则抓取。如果翻译这些字符串，对应检查可能因匹配不到目标而判定失败，也可能不再覆盖该处却不显式报错。

| 锚点 | 位置 | 抓取者 | 必须保持的样子 |
|---|---|---|---|
| `## Phase N` | `.codebuddy/skills/translate-to-quarto/SKILL.md` | `check-derived-counts.py: n_translate_phases()` | 标题以 `Phase ` + 数字开头，如 `## Phase 1 — …` |
| `## Pattern N` | `guide/workflow-guide.qmd` | `check-derived-counts.py: n_patterns()` | 标题以 `Pattern ` + 数字开头，如 `## Pattern 7 — …` |
| `## Econ Top-5` | `.codebuddy/references/journal-profiles.md` | `n_econ_journals()` | 该二级标题**整行英文原样**（其下 `### ` 子标题数量即画像数） |
| `## Rung N — …` | `.codebuddy/references/verification-ladder.md` | `n_rungs()` | 每个阶梯标题以 `## Rung ` 开头，如 `## Rung 0 — Qualify the checker` |
| `**N. 标题。**` | `.codebuddy/references/research-agent-laws.md` | `n_laws()` | 每条法则段落以 `**数字.` 开头，**数字与点不可省**，如 `**1. …**` |
| `<!-- BEGIN rubric … -->` … `<!-- END rubric -->` | `.codebuddy/rules/quality-gates.md` | `rubric_parity()` | 标记之间的表格是 `scripts/quality_score.py --print-rubric` 的**生成物**，必须逐字节保留英文，**禁止翻译、禁止重排、禁止加空行** |
| `<!-- CURRENT: … -->` | `.codebuddy/references/model-versions.md` | `check-model-versions.sh` | 整行原样 |
| `\| N \|` 行首数字 | `.codebuddy/skills/seven-pass-review/SKILL.md` | `n_seven_pass()` | 七遍审读的表格每行以 `\| 数字 \|` 开头 |
| `\| `--flag` \| …` | 各 `SKILL.md` | `check-skill-integrity.py` | 参数说明表格每行首格必须是 `` `--flag` ``（见 §6） |

---

## 4. 受门禁约束的可计数断言：**标准中文措辞**

这些句子陈述「本模板有多少个 X」，被抓取后与磁盘实际数量比对。中文措辞必须**逐字**使用下表右列，否则该处将不再受门禁检查，并导致检查失败。

| 语义 | 必须写成（`N` 为阿拉伯数字） | 说明 |
|---|---|---|
| 门禁数量 | `N 个门禁` | 指 `scripts/backtest.sh` 的检查器数量 |
| 翻译阶段数 | `N 个翻译阶段` | `translate-to-quarto` 的阶段总数 |
| 期刊画像数 | `Top-5 期刊画像` | 数字紧跟 `Top-`，不要写「五大」 |
| 法则条数 | `N 条法则` | 指 `research-agent-laws.md` |
| 阶梯级数 | `N 级阶梯` | 指 `verification-ladder.md` 的 Rung 数 |
| 七遍审读的子代理数 | `N 个独立上下文子代理` | 必须是「独立上下文」四字连写 |
| 钩子测试用例数 | `N 个用例，秒级运行` | 逗号用中文全角；「秒级运行」四字连写；用于 CHANGELOG 当期段落与指南 |
| 工作流模式数 | `N 个模式构成参考书架` | 用于指南与落地页 |
| TikZ 片段数 | `N 个开箱即用的 TikZ 片段` | 用于指南 |
| 清单复合句 | `本模板 N 个代理、N 个技能、N 条规则、N 个钩子` | 四项齐全、顺序不变、用顿号分隔 |

清单复合句另有一个合法简写：`N 个技能、N 个专用代理、N 条规则`（落地页 og:description 用）。

> 不得因难译保留英文整句。优先原样保留表中的计数锚点，把周围说明文字按中文习惯重写；若确需改动锚点，必须同步修改检查器并验证所有引用位置，否则该计数断言将不再受门禁检查。

---

## 5. 术语表

下表给出默认译法，不要求在所有语境中逐字唯一。可按上下文选用自然、等义的中文表达，但同一概念不要无故换名；技术标识符不译。

| English | 中文 | 备注 |
|---|---|---|
| skill | 技能 | 指 `.codebuddy/skills/*/SKILL.md`；`/foo` 形式的调用名不译 |
| agent / subagent | 代理 / 子代理 | subagent 亦作「子代理」 |
| rule | 规则 | |
| hook | 钩子 | |
| gate / checker | 门禁 / 检查器 | |
| backtest | 门禁总检 | 指 `scripts/backtest.sh` 整套 |
| quality gate | 质量门禁 | |
| plan mode | 计划模式 | |
| fresh context | 独立上下文 | |
| fan-out | 并行派发 | |
| reduce | 汇总归并 | |
| loop-until-dry | 无新增问题轮次 | 停止规则按原协议写清连续轮数与发现范围 |
| dry round | 无新增问题的一轮 | 没有新增 CRITICAL/MAJOR 的一轮 |
| ledger | 台账 | 指 `quality_reports/qualification/LEDGER.md` |
| provenance | 溯源 | |
| reproducibility | 可复现性 | |
| replication package | 复现包 | |
| preregistration | 预注册 | |
| estimand | 估计目标 | |
| identification | 识别策略 | |
| robustness | 稳健性 | |
| Monte Carlo | 蒙特卡洛 | |
| coverage | 覆盖率 | 统计语境 |
| oracle | 外部裁判 | 指 external oracle |
| referee | 审稿人 | |
| disposition | 审稿取向 | |
| adversarial | 对抗式 | |
| rubric | 评分细则 | |
| findings | 审查发现 | 单条为「发现」 |
| checkpoint | 检查点 | |
| handoff | 交接 | |
| scratch | 草稿区 | |
| placeholder | 占位符 | |
| single source of truth | 唯一权威来源 | 指唯一维护位置；其他文档链接或引用，不另建可能漂移的通用清单 |
| root of trust | 信任根 | |
| guardrail | 防线 | |
| pre-flight | 开始前检查 | |

---

## 6. 技能与代理 frontmatter 细则

### 6.1 `description`

- **译成中文，触发词也要中文化。** 写入目标用户真会说的中文短语；英文触发词可作为补充保留，不能替代中文触发语。例如：
  `description: 把 Quarto \`.qmd\` 幻灯片渲染为 HTML 并同步到 \`docs/\`。用户说 "deploy"、"publish the slides"、"发布幻灯片"、"推上线" 时使用。`
- 长度上限 1024 字符（`check-spec-conformance.py` 强制）。
- 可另加 `description_zh:`，内容与中文 `description` 一致；不加也合规。

### 6.2 `name`

**永不翻译。** 必须与目录名一致（`NAME_RE` 只接受 `[a-z0-9-]`）。

### 6.3 参数说明的写法（`check-skill-integrity.py` 会校验）

参数必须写成**行内代码**，并放在表格首格或列表项开头：

```markdown
| 参数 | 作用 |
|---|---|
| `--peer` | 启用同行评审流程 |

- `--adversarial` 开启对抗式审读
```

不要只在说明文字中提及参数（如「也可以用 `--peer` 参数」）；这种写法不算已记录，门禁会报 `argument-hint advertises … never mentions`。

### 6.4 `allowed-tools`

原样保留，不译、不增删。

### 6.5 代理 frontmatter

`name` / `tools` / `model` 原样；`model` 只能是 `default` / `lite` / `reasoning`（本平台三档）。`description` 译成中文。

---

## 7. 锚点链接

若翻译了被 `[…](file.md#anchor)` 指向的标题：

1. 按 GitHub 规则重算锚点：转小写 → 去标点（保留 `\w`、空格、连字符；中文属 `\w`）→ 空格变 `-`。
   例：`## 技能总表` → `#技能总表`；`## Phase 1 — 开始` → `#phase-1--开始`。
2. 用新锚点改写**所有**指向它的链接（含其他目录里的文件）。
3. 本文件 §3 的机器锚点标题若被链接指向，链接里的锚点仍按**翻译后**的标题计算，但标题里被锚定的英文串不动。

`scripts/check-skill-integrity.py` 的**锚点解析检查**会验证这些链接。

---

## 8. 交付自检（每次翻译完必须做）

```bash
python scripts/check-spec-conformance.py      # frontmatter 合规
python scripts/check-skill-integrity.py       # 参数/工具/锚点一致性
python scripts/check-links.py                 # 链接与引用
python scripts/check-derived-counts.py        # 可计数断言
```

四项检查都通过才算翻译完成。任一项失败时，先核对自己的措辞是否偏离 §3/§4，再检查脚本是否有问题。
