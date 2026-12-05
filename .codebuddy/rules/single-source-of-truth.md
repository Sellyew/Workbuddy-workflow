---
paths:
  - "Figures/**/*"
  - "Quarto/**/*.qmd"
  - "Slides/**/*.tex"
---

# 唯一权威来源：执行协议

**Beamer `.tex` 文件是所有内容的权威来源，其余产物都由它派生。**

## SSOT 链

```
Beamer .tex (SOURCE OF TRUTH)
  ├── extract_tikz.tex → PDF → SVGs (derived)
  ├── Quarto .qmd → HTML (derived)
  ├── Bibliography_base.bib (shared)
  └── Figures/LectureN/*.rds → plotly charts (data source)

NEVER edit derived artifacts independently.
ALWAYS propagate changes from source → derived.
```

---

## TikZ 同步检查（强制）

**在 Quarto 幻灯片中使用任何 TikZ SVG 之前，先确认它与当前 Beamer 源一致。**

### 差异检查流程

1. 从 Beamer `.tex` 文件读取 TikZ 块。
2. 从 `Figures/LectureN/extract_tikz.tex` 读取对应块。
3. 逐一比对每个坐标、标签、颜色、不透明度和锚点。
4. 只要发现任何差异，就从 Beamer 更新 `extract_tikz.tex`，重新编译并重新生成 SVG。
5. 完成上述步骤后，才能在 QMD 中引用该 SVG。

### 何时重新提取

出现以下任一情况时，重新提取全部 TikZ 图：
- 自上次提取后，Beamer `.tex` 文件被修改过。
- 开始一次新的 Quarto 转换。
- 收到任何与 TikZ 相关的质量问题报告。
- 准备提交任何包含 QMD 改动的内容。

---

## 环境对齐（强制）

**开始转换前，每个 Beamer 环境都必须有对应的 CSS。**

1. 扫描 Beamer 源，列出所有自定义环境。
2. 逐一对照主题 SCSS 文件。
3. 只要发现任何环境在 SCSS 中缺失，就先创建对应样式，再开始翻译。

---

## 内容保真清单

```
[ ] 页数：Beamer 帧数＝Quarto 幻灯片数
[ ] 数学：每个公式的记号完全一致
[ ] 引文：每个 \cite 在 Quarto 中都有对应的 @key
[ ] 环境：每个 Beamer 框都有对应的 CSS
[ ] 图片：每个 \includegraphics 都有对应的 SVG 或 plotly 图
[ ] 不得新增 Beamer 中没有的幻灯片
[ ] 不得遗漏 Beamer 中的任何内容
```
