---
name: verify
description: 在提交前只读运行本仓库的门禁与暂存文件质量检查。用户说“运行门禁”“提交前检查”“验证是否可以提交”或“verify”时使用。只报告结果，不提交、不推送、不暂存、不修复，也不代替用户作决定。
description_zh: 在提交前只读运行本仓库的门禁与暂存文件质量检查。用户说“运行门禁”“提交前检查”“验证是否可以提交”或“verify”时使用。只报告结果，不提交、不推送、不暂存、不修复，也不代替用户作决定。
allowed-tools: ["Bash", "Read"]
---

# /verify —— 提交前的只读检查

本技能运行与 `/commit` 相同的全量门禁和质量评分。真正强制执行检查的是 `.githooks/pre-commit` 与 `/commit`；本技能提供单独的核验入口，不承诺 WorkBuddy 会在每次提交前自动调用它。

## 步骤

1. **确认是否会与 git hook 重复。** 只有以下三个条件同时成立，才可说明“提交时钩子会运行同样检查”，然后停止：
   - `git config --get core.hooksPath` 输出 `.githooks`；
   - `.githooks/pre-commit` 存在，并且 POSIX 上 `test -x` 成功；Windows 上不能仅凭 `test -x` 推断 Git 会执行它，因此不得据此跳过；
   - `git status --porcelain -- .githooks` 为空。钩子本身有改动时必须重新运行，不能把旧钩子的行为当作新钩子的证据。

2. **运行全量门禁：**

   ```bash
   python scripts/backtest.py
   ```

   非零退出即为 FAIL，保留失败门禁的原始输出，不改写为“基本通过”。

3. **在隔离副本中检查暂存文件质量。** `quality_score.py` 可能渲染 `.qmd` 并改写同名 HTML，不能直接在源工作区运行。先创建临时目录，把 `HEAD` 与暂存差异复制进去，再对 `git diff --cached --name-only --diff-filter=ACMR` 列出的每个 `.qmd`、`.tex` 或 `.R` 文件运行评分：

   ```bash
   scratch=$(mktemp -d)
   git archive --format=tar HEAD | tar -x -C "$scratch"
   git diff --cached --binary | git -C "$scratch" apply -
   python "$scratch/scripts/quality_score.py" "$scratch/<file>" --json > "$scratch/report.json"
   ```

   解析 JSON，而不是匹配人类可读输出中的大小写或表情标记：

   ```bash
   python - "$scratch/report.json" <<'PY'
   import json, sys
   reports = json.load(open(sys.argv[1], encoding="utf-8"))
   bad = [r for r in reports if r["score"] < 80 or r.get("unverified")]
   if bad:
       print(json.dumps(bad, ensure_ascii=False, indent=2))
       sys.exit(1)
   PY
   ```

   评分只使用临时副本，完成后清理它，源工作区与索引保持不变。低于 80 分即为 FAIL；`unverified` 数组非空同样为 FAIL，不得把缺少渲染器、Rscript 或检查工具造成的未验证结果当成 PASS。

4. **逐项报告 PASS / FAIL 和证据：**
   - FAIL：不要提交，说明失败项与需要的修复；
   - PASS：只表示当前检查通过，不自动提交；
   - 用户明确要求豁免质量分数时，由 `/commit` 记录 `SKIP_QUALITY_GATE=1` 的理由。不得建议使用 `git commit --no-verify`。

## 不属于本技能的职责

修复失败、写提交标题、选择要提交的内容，以及替用户决定是否提交。缺少解释器、脚本无法运行或结果无法读取都按 FAIL 处理，不能当作通过。
