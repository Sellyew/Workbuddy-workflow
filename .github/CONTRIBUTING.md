# 贡献指南

本仓库是一份供学术研究者 fork 后按需定制的**模板**。提交回模板的改动应当惠及**所有**用户，而不只是服务于某一个 fork。

## 欢迎哪些贡献

- 修复共享基础设施中的 **缺陷**，包括技能、代理、规则、钩子和脚本。
- 新增可跨学术领域复用的**技能、代理或规则**，例如适用于经济学、生物学、物理学、计算机科学等领域的通用能力。
- 改进**文档**，包括指南、README、示例和故障排查。
- 改进**教学引导**，让入门说明更清楚，提升首次使用体验。
- 集成 **2026 年及以后推出的平台功能**，例如新发布的钩子、frontmatter 字段或其他能力。

## 哪些内容应留在你的 fork 中

- 特定项目的讲义、论文或数据。
- 特定领域的 `domain-reviewer` 内容，例如仅适用于计量经济学或生物学的内容。这类内容请留在你的 fork 中；提交 PR 时，应贡献通用的*模板*，而不是某个具体*实例*。
- 个人偏好，例如你在 `theme-template.scss` 中喜欢的颜色。
- 本机路径、API 密钥和特定机器的设置。

## 提交 PR 前的检查

1. 新功能或较大改动请先**创建 issue**。我们可能已经在处理相关事项，也可能有不同的设计方案。
2. **阅读 [CODEBUDDY.md](../CODEBUDDY.md) 和 [使用指南](https://sellyew.github.io/Workbuddy-workflow/workflow-guide.html)**，确保贡献符合现有模式。
3. **运行验证脚本**，确认不会破坏入门流程：
   ```bash
   ./scripts/validate-setup.sh
   ```
4. 对修改过的每个 `.qmd`、`.tex` 或 `.R` 文件**运行质量评分**：
   ```bash
   python3 scripts/quality_score.py path/to/file
   ```
5. 新增技能或代理时，**至少在 2 个领域中测试并展示测试结果**，证明你的贡献具有通用性。
6. **安装一次提交前自动检查（pre-commit 门禁）：** `./scripts/install-hooks.sh` 会将 `core.hooksPath` 指向 `.githooks/`。此后每次提交都会在本地运行完整的**门禁总检**（12 个门禁，见 `scripts/backtest.sh`）和质量检查（分数须 ≥80）。只有暂存内容涉及钩子、相应的 settings 配置或钩子测试组本身时，才运行钩子测试组。CI 也会运行门禁总检；质量评分依赖 Quarto/R，因此仅在本地运行。
7. 新增功能时，**同步更新相关文档与清单**。新增技能不仅要**在 README 的 `<!-- surface-sync-table: skills -->` 表格中添加对应行**，还要同步更新 `README.md`、`docs/index.html`、使用指南、`templates/skill-template.md` 和 `.codebuddy/skills/commit/SKILL.md` 中的数量表述（即 "NN skills / NN rules" 这类文字）。`./scripts/check-surface-sync.sh` 会同时检查**数量和表格行**，提交 PR 前请运行它。

## PR 规范

- **分支命名**：`feat/short-name`、`fix/short-name`、`chore/short-name`、`docs/short-name`。
- **提交信息**：使用祈使句（如 "add"、"fix"、"refactor"），并在正文中说明*原因*。
- 如果 WorkBuddy 提供了协助，请在 PR 描述中**注明这一点**。
- **使用 PR 模板**（创建 PR 时会自动加载）。
- 如果分支中有许多 WIP 提交，**合并前先压缩提交**。

## 提交前运行 `/deep-audit`

我们使用 `/deep-audit` 检查仓库各处是否出现不一致，例如技能数量、钩子配置和文档引用。创建 PR 前请运行：

```text
/deep-audit
```

如果发现问题，请在同一个 PR 中修复。

## 行为准则

友善待人。学术工作本已不易，不要再用粗鲁的评审增加负担。如果你不同意某个决定，请结合示例说明理由，不要只说「这是错的」。

## 有疑问？

创建 issue，并添加 `question` 标签。
