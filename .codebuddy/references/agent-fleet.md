# 代理组清单

18 个专项子代理，各自负责什么、跑在哪个模型档位（[`model-routing.md`](../rules/model-routing.md)），以及由哪个技能派发它。当并行审读技能需要按不同审查视角选择代理时，可以从本表查到各代理的职责、模型档位和派发技能。审读器是**只读**的（它们按 [`orchestration-schemas.md`](orchestration-schemas.md) 报告 `FINDING`）；只有修复者会编辑文件。

> **让本表与 `.codebuddy/agents/*.md` 的 frontmatter（`model:` 与 `effort:`）以及 `model-routing.md` 保持同步。** 文档一致性门禁会数代理数量，但还不会逐行比对本表，所以新增代理或改档位时要更新它。（本文件是 `references/` 下的文件，因此它本身不算作一个代理。另有一个用于最小连通性检查的 `ping` 探针不在代理组内。）

> **[WorkBuddy 适配 · 2026-10-30] 模型档位与思考强度分别设置，模型档位只有三档。**
> 上游那张表按模型层级（Opus / Sonnet / Haiku）分节、用 `effort` 调强度。本平台：
> 子代理按 frontmatter 的 `model:` 取 `reasoning` / `default` / `lite` 三档之一；
> `effort:`（`minimal`–`max`）控制同一档内的思考强度，经
> `setOverrideThinking(reasoningEffort)` 设置子代理会话的思考预算。因此，下表在档位之外也标出 `effort`。
>
> 这就是上游「审读／批评 = Sonnet + `effort: high`、应用／翻译 = Sonnet + `effort: medium`」
> 的对应物：两组代理可以同属 `default` 档，但通过不同的 `effort` 值区分强度。把关代理则同时设置为
> `reasoning` + `effort: high`。
>
> **一个反例记在这里。** 2026-10-30 早些时候曾判定「代理的 `effort:` 不被读」，并据此
> 删掉 18 个文件的该字段、把四份文档改写成「本平台没有 effort 轴」。那个判断只查了
> 代理**名录**的 schema（`agentMetadataSchema`）、没查加载器 `parseAgentFile()`，是错的；
> 字段已原样恢复。证据链见 [`platform-facts.md`](platform-facts.md)。

## 高判断档 —— `reasoning`

如果这些代理把存在严重问题的产物误判为「看起来没问题」，代价会很高，例如编辑直接拒稿、引用捏造或交付有偏估计量。不要为了省钱降档（[`model-routing.md`](../rules/model-routing.md) 反模式）。

| 代理 | `effort` | 职责 | 读/写 | 使用审稿取向分类 | 派发方 |
|---|---|---|---|---|---|
| `editor` | `high` | 初审、审稿人遴选、编辑综合 | 只读 | 选择审稿取向 | `/review-paper --peer` / `--variance` |
| `domain-referee` | `high` | 实质审稿人（贡献、定位、外部效度） | 只读 | 是（6 分法分类） | `/review-paper --peer` |
| `methods-referee` | `high` | 方法论审稿人（按论文类型区分识别／推断） | 只读 | 是（6 分法分类） | `/review-paper --peer` |
| `claim-verifier` | `high` | 独立上下文 CoVe 核验者（引用、数字、新颖性） | 只读 | 否 | `/verify-claims`，`/lit-review` · `/research-ideation` · `/respond-to-referees` · `/review-paper --peer` 的落地后检查；幻觉门禁 |
| `domain-reviewer` | `medium` | 对幻灯片或稿件某节做领域实质审读（5 个透镜；**模板——需自行定制**） | 只读 | 否 | `/slide-excellence`、`/seven-pass-review`（方法透镜） |
| `quarto-critic` | `medium` | 对抗式 Beamer↔Quarto 一致性批评者 | 只读 | 否 | `/qa-quarto`、`/slide-excellence`（一致性） |
| `tikz-reviewer` | `medium` | 基于度量的 TikZ 碰撞／美观审查 | 只读 | 否 | `/slide-excellence`（若有 TikZ）、`/extract-tikz`、`/new-diagram` |
| `sim-reviewer` | `medium` | 蒙特卡洛审查（DGP／估计目标、MCSE、覆盖率对真值） | 只读 | 否 | `/simulation-study` |
| `verifier` | `medium` | 端到端编译／渲染／部署验证门禁 | 只读 | 否 | `/commit` |

## 审读／批评档 —— `default`

这些审查任务需要读懂内容并作出判断，但不需要最高档模型，因此统一使用 `default` 档和 `effort: high`。

| 代理 | `effort` | 职责 | 读/写 | 派发方 |
|---|---|---|---|---|
| `r-reviewer` | `high` | R 代码质量、可复现性、惯用法 | 只读 | `/review-r`、`/slide-excellence`（若有 R）、`/data-analysis` |
| `r-package-reviewer` | `high` | R 包的 CRAN 就绪度（DESCRIPTION／NAMESPACE／roxygen／testthat／政策） | 只读 | `/r-package-check` |
| `slide-auditor` | `high` | 视觉布局审查（溢出、字体、间距） | 只读 | `/slide-excellence`（`/visual-audit` 内联跑同样的检查） |
| `proofreader` | `high` | 语法、错字、溢出、术语 | 只读 | `/proofread`、`/slide-excellence`、`/seven-pass-review`（散文透镜） |
| `pedagogy-reviewer` | `high` | 叙事弧线、前置要求、算例、记号、节奏 | 只读 | `/pedagogy-review`、`/slide-excellence` |
| `humanize-auditor` | `high` | AI 腔调特征检测（10 类） | 只读 | `/humanize` |

## 应用／翻译档 —— `default`

与上一节同档位，但 `effort` 降到 `medium`：它们**应用**别人已经做出的判断，不自己做判断；分开列也因为它们**写文件**，只有这两个代理拥有写权限。

| 代理 | `effort` | 职责 | 读/写 | 派发方 |
|---|---|---|---|---|
| `quarto-fixer` | `medium` | 应用 `quarto-critic` 的差异、重新渲染、验证 | **写入** | `/qa-quarto` |
| `beamer-translator` | `medium` | Beamer→Quarto 逐页翻译 | **写入** | `/translate-to-quarto` |

## 机械／投票档 —— `lite`

| 代理 | `effort` | 职责 | 读/写 | 派发方 |
|---|---|---|---|---|
| `promote-memory-council` | `low` | 对 `[LEARN]` 提升做五批评者投票（通用性／时效性／冗余度／证据／格式） | 只读 | `/promote-memory` |

## 审稿取向分类法

只有审稿人（`domain-referee`、`methods-referee`）以及给它们派活的 `editor` 使用审稿取向分类。6 分法分类是：**STRUCTURAL · CREDIBILITY · MEASUREMENT · POLICY · THEORY · SKEPTIC**。`--peer` 抽 2 个；`--variance N` 抽 N 个（有放回，N≥3 时至少 1 个 SKEPTIC）；`--stress` 强制 SKEPTIC×2。取向在启动前的 `RUN_CONFIG` 里就已固定；启动后不能再询问审稿人或更改已固定的取向。

## 交叉引用

- [`.codebuddy/rules/model-routing.md`](../rules/model-routing.md) —— 三档的理由 + 不得降档的反模式。
- [`.codebuddy/rules/orchestrator-protocol.md`](../rules/orchestrator-protocol.md) —— 代理组如何扇出、归并、裁决。
- [`.codebuddy/references/orchestration-schemas.md`](orchestration-schemas.md) —— 每个审读器返回的 `FINDING`／`SCORECARD` 形状。
- [`.codebuddy/references/platform-facts.md`](platform-facts.md) —— 「agent 的 `effort:` 被读」的证据与核查日期，以及 2026-10-30 那次错误判断的撤回记录。
