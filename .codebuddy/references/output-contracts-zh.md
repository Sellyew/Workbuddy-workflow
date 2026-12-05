# 中文输出契约：技能与代理完整清单

> 批次 0，审查基线 `bf421ff`，2026-12-05。本次审查涵盖磁盘上的 **64 个技能和 19 个代理**。每个技能只按 `skills/*/SKILL.md` 计为一个组件，附属 `reference`/`evals` 不另行计数。代理还包括用于最小连通性检查的探针 `ping`。本文件落实 `docs/translation-conventions.md` §1.2，不另立一套翻译原则。

## 1. 分类与结论

| 类别 | 判定 | 后续动作 | 数量 |
|---|---|---|---:|
| A | 没有独立的用户报告模板，也没有需要在本专项中登记的机器输出约定 | 不为凑数而改；代码、命令、路径和原始日志照常保留 | 20 |
| B | 有供用户阅读的模板，但没有共享的机器输出约定 | 将标题、标签、表头、占位说明、错误原因和下一步提示译成中文 | 25 |
| C | 只需保留机器接口或机器产物的原有格式，无需翻译旧的英文用户模板 | 保留精确的 token；用反证测试防止误报 | 6 |
| D | 用户模板与机器契约并存 | 在同一次修改中，将用户可见内容译成中文，保留机器接口，并核对所有使用方 | 32 |

**A=20，B+C+D=25+6+32=63，总计 83。**B、C、D 三类共 63 个组件，以下统称“契约组件”。它们包括需要实际中文化的组件，也包括 C 类中必须显式复核、但可能无需改字的机器契约。A 类 20 个组件不计入这 63 个，但最终扫描仍覆盖全部 83 个组件。这并不表示 63 个文件都必须有改动。分类互斥：只要同一组件同时具有 B 与 C 的特征，就归 D。

## 2. 机器 token 边界

1. **代码围栏不等于免译。** `markdown` 围栏中的报告仍供用户阅读，其中的普通英文标题和说明必须译成中文；`json`、`yaml`、`bash` 等机器输入以及 `text`/`log`/`console` 中的原始输出不重写。
2. **字段名和枚举值逐字保留。** 以下三组标识符均不翻译：
   - 报告标记：`FINDING`、`SCORECARD`、`RUN_CONFIG`。
   - finding schema 字段：`id`、`file`、`line`、`locus`、`lens`、`severity`、`rule`、`claim`、`evidence`、`failing_case`、`suggested_fix`、`mechanical`、`confidence`、`verdict`。
   - 严重度和裁定值：`blocker`、`major`、`minor`、`nit`、`confirmed`。
3. **保留供机器读取的 Scorecard 行。** `Scorecard: N/10` 是供机器读取的独立行，必须保持原有大小写、冒号和 `/10` 格式；其前面或相邻位置的中文报告标题可以翻译。`FINDING`、`json` 代码围栏和裸 JSON 数组同样保留。
4. **完成后独立核验（CoVe）的状态值不译。** 核验者先独立作答，再对照原断言判定。`PASS`、`PARTIAL`、`FAIL`、`EXPLAINED`、`HIGH-WARN`、`MED-WARN`、`LOW-WARN`、`reviewed`、`supported`、`contradicted`、`cannot-verify`、`not-verifiable-claim-type`、`unreviewed` 是状态或计数字段。中文标签可以解释它们，但不得把值本身改成中文。
5. **原始日志不是用户模板。** 编译器、测试器、脚本和子代理的原始日志可含英文，甚至可含历史报告标题；保留原文，并在日志之外用中文说明原因、影响和处理建议。不得为了让扫描通过而改写作为证据的原始日志。
6. **同一写法出现在不同层级时，要分别处理。** Markdown 表头 `Claim`、`Evidence`、`Status` 是可见标签，应译；JSON 键 `claim`、`evidence` 和状态值是机器输入，不译。`Per-lens scorecard` 是可见报告标题，可译；独立的 `Scorecard: N/10` 是供机器读取的行，不可译。
7. **其他必须原样保留的标识，仍按原约定处理。** 尤其是 `translate-to-quarto` 的 `## Phase N`、七维度审查表中每行开头的数字、命令行选项、文件路径以及代理和技能的名称。

## 3. 共享使用方与同步要求

| 契约 | 生成方 | 使用方／校验方 | 必须保持一致的内容 |
|---|---|---|---|
| 审查发现 | `domain-reviewer`、`domain-referee`、`methods-referee`、`editor`、`proofreader`、`quarto-critic`、`r-reviewer`、`r-package-reviewer`、`sim-reviewer`、`slide-auditor`、`tikz-reviewer`、`pedagogy-reviewer` 及并行审读技能 | `finding-schema.json`、`scripts/validate-findings.py`、`orchestration-schemas.md`、`orchestrator-protocol.md` | 末尾裸数组、字段名、严重度、`Scorecard: N/10`；只翻译报告中的说明性文字 |
| 完成后独立核验（CoVe） | `claim-verifier`、`verify-claims`，以及 `lit-review`、`research-ideation`、`respond-to-referees`、`interview-me`、`review-paper`、`grant-proposal`、`preregister`、`data-management-plan`、`respond-to-eval` | `post-flight-verification.md` 与各技能的结果核对和失败时默认拒绝（fail-closed）逻辑 | 状态值和计数语义一致；中文报告不得改变 PASS/PARTIAL/FAIL 门槛 |
| 记忆评审投票 | `promote-memory-council` | `promote-memory` 的五票汇总规则 | `Vote:` 的值只能是 `YES`/`NO`；中文理由不改变票数 |
| 翻译与七遍审查的计数 | `translate-to-quarto`、`seven-pass-review` | `scripts/check-derived-counts.py` | 保留 `## Phase N` 和七行数字表中的定位标记 |
| 测量与原始日志 | `slide-qa.py`、`beamer-qa.py`、编译器、测试运行器 | `visual-audit`、`qa-quarto`、`slide-excellence`、`verifier` 等 | 退出码、路径、原始输出不重写；中文摘要不得冒充原始日志 |
| 最小连通性检查 | `ping` | 调用该代理的一方 | 精确返回 `AGENT-SMOKE-OK`，不得中文化 |

修改任何 D 类生成方时，先在本表找到使用方和校验方；修改共享规则或 schema 时，反向核对所有生成方。不得只改一个文件就宣布契约完成。

## 4. 完整组件清单

下表是唯一的组件清单。测试直接解析本表并与磁盘比对，以免参考文档和测试分别维护名单，逐渐出现不一致。

| 类型 | 组件 | 类别 | 磁盘路径 | 审查结论 |
|---|---|---|---|---|
| skill | `adjudicate-review` | A | `.codebuddy/skills/adjudicate-review/SKILL.md` | 中文流程，无独立旧英文用户模板 |
| skill | `audit-reproducibility` | D | `.codebuddy/skills/audit-reproducibility/SKILL.md` | 报告模板中文化，保留审计状态与日志 |
| skill | `blast-radius` | A | `.codebuddy/skills/blast-radius/SKILL.md` | 无独立输出模板 |
| skill | `capture-environment` | B | `.codebuddy/skills/capture-environment/SKILL.md` | 计算环境报告的可见标题与字段 |
| skill | `challenge` | A | `.codebuddy/skills/challenge/SKILL.md` | 台账规则为主，无独立用户模板 |
| skill | `checkpoint` | B | `.codebuddy/skills/checkpoint/SKILL.md` | 检查点模板及恢复提示中文化 |
| skill | `coauthor-brief` | B | `.codebuddy/skills/coauthor-brief/SKILL.md` | 协作者简报模板中文化 |
| skill | `commit` | A | `.codebuddy/skills/commit/SKILL.md` | 命令与门禁输出不属于用户模板 |
| skill | `compile-latex` | A | `.codebuddy/skills/compile-latex/SKILL.md` | 编译命令和原始日志保留 |
| skill | `compress-session` | B | `.codebuddy/skills/compress-session/SKILL.md` | 会话压缩交接模板中文化 |
| skill | `context-status` | B | `.codebuddy/skills/context-status/SKILL.md` | 会话状态与上下文用量报告中文化 |
| skill | `create-lecture` | B | `.codebuddy/skills/create-lecture/SKILL.md` | 开始前报告和讲义模板中文化 |
| skill | `credible-claims` | A | `.codebuddy/skills/credible-claims/SKILL.md` | 无独立输出模板 |
| skill | `data-analysis` | D | `.codebuddy/skills/data-analysis/SKILL.md` | 开始前报告中文化，代码与原始输出保留 |
| skill | `data-management-plan` | D | `.codebuddy/skills/data-management-plan/SKILL.md` | 将数据管理计划（DMP）报告译成中文，并与 CoVe 状态分层处理 |
| skill | `deep-audit` | D | `.codebuddy/skills/deep-audit/SKILL.md` | 审计报告中文化，FINDING/Scorecard 保留；附属 reference 同步 |
| skill | `deploy` | A | `.codebuddy/skills/deploy/SKILL.md` | 部署命令和日志，无用户模板 |
| skill | `devils-advocate` | B | `.codebuddy/skills/devils-advocate/SKILL.md` | 挑战报告标题、表头和占位说明 |
| skill | `diagnose` | A | `.codebuddy/skills/diagnose/SKILL.md` | 报告字段已为中文，代码/日志不动 |
| skill | `differential-audit` | A | `.codebuddy/skills/differential-audit/SKILL.md` | 无独立旧英文用户模板 |
| skill | `disclosure-check` | B | `.codebuddy/skills/disclosure-check/SKILL.md` | 披露筛查报告中文化，保留判定值 |
| skill | `extract-tikz` | A | `.codebuddy/skills/extract-tikz/SKILL.md` | 编译与转换产物，无用户模板 |
| skill | `grant-proposal` | D | `.codebuddy/skills/grant-proposal/SKILL.md` | 申请书/核验报告中文化，CoVe 状态保留 |
| skill | `hello` | A | `.codebuddy/skills/hello/SKILL.md` | 冒烟输出，无报告模板 |
| skill | `humanize` | B | `.codebuddy/skills/humanize/SKILL.md` | 技能侧发现字段与代理报告同步中文化 |
| skill | `init-research-project` | A | `.codebuddy/skills/init-research-project/SKILL.md` | 初始化文件和命令，无独立报告模板 |
| skill | `interview-me` | D | `.codebuddy/skills/interview-me/SKILL.md` | 研究需求说明中文化，CoVe 状态保留 |
| skill | `issues` | B | `.codebuddy/skills/issues/SKILL.md` | 将 issue 创建、列表展示和关闭结果的提示译成中文 |
| skill | `learn` | B | `.codebuddy/skills/learn/SKILL.md` | 技能骨架的可见说明中文化，frontmatter 保留 |
| skill | `lit-review` | D | `.codebuddy/skills/lit-review/SKILL.md` | 文献综述模板中文化，CoVe 状态保留 |
| skill | `new-diagram` | B | `.codebuddy/skills/new-diagram/SKILL.md` | 用户可见的路径与覆盖提示中文化 |
| skill | `new-skill` | B | `.codebuddy/skills/new-skill/SKILL.md` | 技能创建说明和占位提示中文化 |
| skill | `oracle-review` | A | `.codebuddy/skills/oracle-review/SKILL.md` | 中文裁定流程，无独立旧模板 |
| skill | `pedagogy-review` | A | `.codebuddy/skills/pedagogy-review/SKILL.md` | 具体报告由代理组件负责 |
| skill | `permission-check` | B | `.codebuddy/skills/permission-check/SKILL.md` | 将配置说明、阻塞项和诊断报告译成中文 |
| skill | `power-analysis` | B | `.codebuddy/skills/power-analysis/SKILL.md` | 功效分析报告模板中文化 |
| skill | `preregister` | D | `.codebuddy/skills/preregister/SKILL.md` | 预注册交付与 CoVe 块中文化，状态保留 |
| skill | `promote-memory` | D | `.codebuddy/skills/promote-memory/SKILL.md` | 评议会报告中文化，YES/NO 投票保留 |
| skill | `proofread` | A | `.codebuddy/skills/proofread/SKILL.md` | 用户摘要已为中文，具体模板见 `proofreader` |
| skill | `qa-quarto` | C | `.codebuddy/skills/qa-quarto/SKILL.md` | 保留 `FINDING`、退出码、路径与原始日志的格式 |
| skill | `r-package-check` | B | `.codebuddy/skills/r-package-check/SKILL.md` | 开始前与发布门禁报告模板中文化 |
| skill | `replication-package` | B | `.codebuddy/skills/replication-package/SKILL.md` | 复现包清单模板中文化 |
| skill | `research-ideation` | D | `.codebuddy/skills/research-ideation/SKILL.md` | 研究构想报告中文化，CoVe 状态保留 |
| skill | `respond-to-eval` | D | `.codebuddy/skills/respond-to-eval/SKILL.md` | 评教报告中文化，CoVe 状态保留 |
| skill | `respond-to-referees` | D | `.codebuddy/skills/respond-to-referees/SKILL.md` | 回复报告中文化，CoVe 状态保留 |
| skill | `review-paper` | D | `.codebuddy/skills/review-paper/SKILL.md` | 评审报告译成中文，保留 `FINDING`、`Scorecard: N/10` 和流程图中的机器标识 |
| skill | `review-r` | C | `.codebuddy/skills/review-r/SKILL.md` | 保留代理交接和 `FINDING` 契约的格式 |
| skill | `scaffold-exercises` | B | `.codebuddy/skills/scaffold-exercises/SKILL.md` | 习题集和开始前报告模板中文化 |
| skill | `seven-pass-review` | D | `.codebuddy/skills/seven-pass-review/SKILL.md` | 综合报告中文化，七行数字表、`FINDING`、`Scorecard: N/10` 保留 |
| skill | `simulation-study` | D | `.codebuddy/skills/simulation-study/SKILL.md` | 开始前报告中文化，代码、日志与审查契约保留 |
| skill | `slide-excellence` | D | `.codebuddy/skills/slide-excellence/SKILL.md` | 审读报告中文化，FINDING/Scorecard 与测量日志保留 |
| skill | `stata-replication` | A | `.codebuddy/skills/stata-replication/SKILL.md` | 代码和日志，无独立旧模板 |
| skill | `submission-disclosures` | A | `.codebuddy/skills/submission-disclosures/SKILL.md` | 声明素材，无独立审查报告模板 |
| skill | `syllabus` | B | `.codebuddy/skills/syllabus/SKILL.md` | 教学大纲输出模板中文化 |
| skill | `teach-from-paper` | B | `.codebuddy/skills/teach-from-paper/SKILL.md` | 教学包与开始前报告中文化 |
| skill | `translate-to-quarto` | C | `.codebuddy/skills/translate-to-quarto/SKILL.md` | 保留 Phase 定位标记、QMD、路径和代理交接格式 |
| skill | `triage-inbox` | B | `.codebuddy/skills/triage-inbox/SKILL.md` | 收件箱分诊模板中文化 |
| skill | `vaccinate` | B | `.codebuddy/skills/vaccinate/SKILL.md` | 将资格台账中供人阅读的字段译成中文，保留判定 token |
| skill | `validate-bib` | B | `.codebuddy/skills/validate-bib/SKILL.md` | 文献校验报告中文化，命令与 DOI 保留 |
| skill | `verify` | A | `.codebuddy/skills/verify/SKILL.md` | 只读检查与原始日志，无独立旧模板 |
| skill | `verify-artifact` | A | `.codebuddy/skills/verify-artifact/SKILL.md` | 构建核验与日志，无独立旧模板 |
| skill | `verify-claims` | D | `.codebuddy/skills/verify-claims/SKILL.md` | 用户核验报告中文化，CoVe 字段与状态保留 |
| skill | `visual-audit` | C | `.codebuddy/skills/visual-audit/SKILL.md` | 发现字段使用中文，测量日志与退出码原样保留 |
| skill | `voice-profile` | B | `.codebuddy/skills/voice-profile/SKILL.md` | 语言风格档案的可见标题和说明译成中文 |
| agent | `beamer-translator` | A | `.codebuddy/agents/beamer-translator.md` | 产物是 QMD；无独立用户报告模板 |
| agent | `claim-verifier` | D | `.codebuddy/agents/claim-verifier.md` | 核验报告中文化，CoVe 字段与状态保留 |
| agent | `domain-referee` | D | `.codebuddy/agents/domain-referee.md` | 审稿意见正文译成中文，`FINDING`/`Scorecard: N/10` 保留 |
| agent | `domain-reviewer` | D | `.codebuddy/agents/domain-reviewer.md` | 领域审读报告中文化，FINDING/Scorecard 保留 |
| agent | `editor` | D | `.codebuddy/agents/editor.md` | 编辑信中文化，FINDING/Scorecard 与裁定值保留 |
| agent | `humanize-auditor` | B | `.codebuddy/agents/humanize-auditor.md` | 检测报告中文化，不使用通用 FINDING 契约 |
| agent | `methods-referee` | D | `.codebuddy/agents/methods-referee.md` | 方法审稿报告中文化，FINDING/Scorecard 保留 |
| agent | `pedagogy-reviewer` | D | `.codebuddy/agents/pedagogy-reviewer.md` | 教学审读报告中文化，FINDING/Scorecard 保留 |
| agent | `ping` | C | `.codebuddy/agents/ping.md` | 精确保留 `AGENT-SMOKE-OK` |
| agent | `promote-memory-council` | C | `.codebuddy/agents/promote-memory-council.md` | 保留 `Vote:` 与 YES/NO 机器接口 |
| agent | `proofreader` | D | `.codebuddy/agents/proofreader.md` | 校对意见正文译成中文，`FINDING`/`Scorecard: N/10` 保留 |
| agent | `quarto-critic` | D | `.codebuddy/agents/quarto-critic.md` | 一致性报告中文化，FINDING/Scorecard 保留 |
| agent | `quarto-fixer` | D | `.codebuddy/agents/quarto-fixer.md` | 修复报告中文化，状态与交接接口保留 |
| agent | `r-package-reviewer` | D | `.codebuddy/agents/r-package-reviewer.md` | R 包审读报告中文化，FINDING/Scorecard 保留 |
| agent | `r-reviewer` | D | `.codebuddy/agents/r-reviewer.md` | R 审读报告中文化，FINDING/Scorecard 保留 |
| agent | `sim-reviewer` | D | `.codebuddy/agents/sim-reviewer.md` | 模拟审读报告中文化，FINDING/Scorecard 保留 |
| agent | `slide-auditor` | D | `.codebuddy/agents/slide-auditor.md` | 视觉审读报告中文化，FINDING/Scorecard 保留 |
| agent | `tikz-reviewer` | D | `.codebuddy/agents/tikz-reviewer.md` | TikZ 审读报告中文化，FINDING/Scorecard 保留 |
| agent | `verifier` | D | `.codebuddy/agents/verifier.md` | 验证报告中文化，命令、退出码和原始日志保留 |

## 5. 批次安排与验收门槛

- **批次 0：**建立清单、共享使用方关系图、机器边界和反证框架。
- **批次 1：**完成 `claim-verifier`、`post-flight-verification`、`verify-claims` 的端到端完整流程，并实测四种核查场景。
- **批次 2–5：**完成共享审读、研究复现、教学和会话运维的相关产出；由未参与修改的读者对四组真实样例进行复核。
- **终审修正：**将扫描范围扩展至全部 83 个组件及共享附属文件，并增加对未标注语言的代码围栏和 token 精确格式的检查；A 类也纳入扫描。

每批至少满足以下要求：
- 清单与磁盘一致性测试通过。
- 旧英文模板的阳性对照应能被检出。
- 机器 token、JSON 和原始日志的阴性对照不应被误报。
- 被测目标中不再保留旧的英文用户模板。
- 共享使用方仍使用相同字段和枚举值。

## 6. 测试读取配置

`tests/portability/test_gates.py` 读取以下 JSON，而不是复制组件清单或目标列表。扫描覆盖全部 83 个组件及 `extra_targets`，包括 `markdown`/`md` 围栏和未标注语言的代码围栏；普通正文中的历史名称、机器围栏和原始日志不视为旧英文残留。

<!-- output-contract-test-config -->
```json
{
  "schema_version": 1,
  "expected": {
    "skills": 64,
    "agents": 19,
    "A": 20,
    "B": 25,
    "C": 6,
    "D": 32,
    "pending": 63
  },
  "batch1_targets": [
    ".codebuddy/agents/claim-verifier.md",
    ".codebuddy/rules/post-flight-verification.md",
    ".codebuddy/skills/verify-claims/SKILL.md"
  ],
  "shared_consumers": [
    ".codebuddy/references/finding-schema.json",
    ".codebuddy/references/orchestration-schemas.md",
    ".codebuddy/rules/orchestrator-protocol.md",
    ".codebuddy/rules/post-flight-verification.md",
    "scripts/validate-findings.py",
    "scripts/check-derived-counts.py"
  ],
  "legacy_user_markers": [
    "Claim Verification Report",
    "Post-Flight Verification",
    "Pre-Flight Report",
    "Claims extracted:",
    "Verified independently:",
    "Verification outcome:",
    "Per-claim findings",
    "Claim (draft)",
    "Independent answer",
    "Source hint",
    "Reviewed?",
    "Discrepancies",
    "Unverifiable",
    "Supported",
    "Research question:",
    "Evals loaded:",
    "Numeric items:",
    "Executive verdict",
    "Cross-lens CRITICAL issues",
    "Per-lens scorecard",
    "Revision plan",
    "Critical Issues",
    "Major Issues",
    "Minor Issues",
    "Checklist Summary",
    "Next steps",
    "Open questions",
    "Goal (one sentence)",
    "Where I am",
    "Resume prompt",
    "Summary Verdict",
    "Recommendation:",
    "Cross-Artifact Findings",
    "Scripts reviewed:",
    "Code quality (merged",
    "Paper claim",
    "Code-only issues",
    "Paper-only issues",
    "## Lexicon",
    "## Rhythm",
    "## Openings",
    "## Transitions",
    "## Hedging",
    "## Quirks"
  ],
  "extra_targets": [
    ".codebuddy/skills/deep-audit/references/repo-infrastructure-audit.md",
    ".codebuddy/rules/cross-artifact-review.md"
  ],
  "machine_tokens": [
    "Scorecard: N/10",
    "FINDING",
    "SCORECARD",
    "RUN_CONFIG",
    "PASS",
    "PARTIAL",
    "FAIL",
    "EXPLAINED",
    "HIGH-WARN",
    "MED-WARN",
    "LOW-WARN",
    "reviewed",
    "supported",
    "contradicted",
    "cannot-verify",
    "not-verifiable-claim-type",
    "unreviewed",
    "verdict",
    "confirmed",
    "blocker",
    "major",
    "minor",
    "nit",
    "id",
    "file",
    "line",
    "locus",
    "lens",
    "severity",
    "rule",
    "claim",
    "evidence",
    "failing_case",
    "suggested_fix",
    "mechanical",
    "confidence",
    "YES",
    "NO",
    "AGENT-SMOKE-OK"
  ]
}
```
