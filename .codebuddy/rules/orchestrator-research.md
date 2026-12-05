---
paths:
  - "scripts/**/*.R"
  - "explorations/**"
  - "Figures/**/*.R"
---

# 研究项目编排器（简化版）

**R 脚本、模拟和数据分析使用这个简化循环，不启用完整的多代理编排器。**

## 简化循环

```
R / analysis task (user-requested)
  │
  Step 1: IMPLEMENT — Execute plan steps
  │
  Step 2: VERIFY — Run code, check outputs
  │         R scripts: Rscript runs without error
  │         Simulations: set.seed reproducibility
  │         Plots: PDF/PNG created, correct format
  │         If verification fails → fix → re-verify
  │
  Step 3: SCORE — Apply quality-gates rubric
  │
  └── Score >= applicable threshold? (60 exploration / 80 promoted)
        YES → Done (commit when user signals)
        NO  → Fix blocking issues, re-verify, re-score
```

**质量阈值按任务类型确定：探索性工作采用 60/100；升级为正式产出后采用 80/100。**

**由一个代理完成写作、运行、核验和评分，不并行派出多个审读代理。**只有某个技能明确要求时，例如 `/review-r`、`/simulation-study`，才采用 `orchestrator-protocol.md` 中的多代理并行审读流程。

## 核验清单

- [ ] 脚本无错误运行
- [ ] 所有包在文件顶部加载
- [ ] 没有硬编码的绝对路径
- [ ] 若为随机过程，在顶部调用 `set.seed()` 一次
- [ ] 输出文件创建在预期路径
- [ ] 容差检查通过（如适用）
- [ ] 质量分达到适用阈值：探索性工作为 60/100，正式产出为 80/100
