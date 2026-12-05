---
paths:
  - "explorations/**"
---

# 探索目录规程

**所有实验性工作都先放进 `explorations/`。**绝不能直接放进生产目录。

## 目录结构

```
explorations/
├── ACTIVE_PROJECTS.md
├── [project]/
│   ├── README.md          # Goal, status, findings
│   ├── R/                 # Code (use _v1, _v2 for iterations)
│   ├── scripts/           # Test scripts
│   ├── output/            # Results
│   └── SESSION_LOG.md     # Progress notes
└── ARCHIVE/
    ├── completed_[project]/
    └── abandoned_[project]/
```

## 生命周期

1. **创建**：运行 `mkdir -p explorations/[name]/{R,scripts,output}`，并从 `templates/exploration-readme.md` 创建 README。
2. **开发**：所有工作都在探索目录内完成。
3. **决策：**

   - **升级为正式产出**：先把升级后的代码复制到 `R/`、`scripts/`；确认质量分不低于 80 且测试通过后，再把整个探索项目目录移到 `ARCHIVE/completed_[project]/`。代码必须清晰。
   - **继续探索**：在 README 中记录下一步。
   - **放弃**：附上说明，移到 `ARCHIVE/abandoned_[project]/`，并使用 `templates/archive-readme.md`。

## 升级清单

- [ ] 质量分 >= 80
- [ ] 所有测试通过
- [ ] 结果在容差内可复现
- [ ] 不了解项目内部细节的读者也能读懂代码
- [ ] README 说明了做法与发现
