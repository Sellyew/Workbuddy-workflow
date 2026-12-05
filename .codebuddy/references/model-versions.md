<!-- CURRENT: default | lite | reasoning -->
<!-- 本平台的模型层是**三档**，不是具体型号：default / lite / reasoning。
     上游这一行原本写的是「Fable 5.1 | Opus 5.5 | Sonnet 5 | Haiku 4.5」，
     并配一张含价格、上下文长度、最低 CLI 版本的表格。那些事实属于 Claude Code，
     在本平台不成立；把它们留在这里，就是本仓库自己的门禁要抓的那种
     「把已失效的说法当作当前事实呈现」。 -->

# 当前模型档位标准（唯一维护位置）

**最后核对：** 2026-10-29
**到期：** 2027-04-27 —— 过了这个日期，时效门禁会失败，直到重新核对为止。

本文件是**唯一**写明本平台模型档位的地方。模板里其余一切都应抽象地引用档位（「`reasoning` 档」「`lite` 档」），或者指到这里；**不要在任何地方硬编码模型型号**。

顶部那条机器可读的 `<!-- CURRENT: ... -->` 标记由检查器解析——改档位名就同步改它。

## 三档

| 档位 | 用来做什么 | 什么时候**不要**用 |
|---|---|---|
| `reasoning` | 高判断力：期刊编辑、审稿人、事实核查、对抗式批评、TikZ 空间推理 | 机械任务（改名、格式转换、抽取）不需要高判断力，使用 `reasoning` 只会增加运行成本 |
| `default` | 审读与批评的默认档：R 代码审查、版面审计、校对、AI 腔审计、Beamer↔Quarto 翻译 | 如果一次判断失误的代价高于使用 `reasoning` 再运行一次的成本，就使用 `reasoning` |
| `lite` | 机械任务：文件改名、引文格式转换、TikZ 抽取、文献库校验、查找替换 | 任何需要「读完整份材料再下结论」的任务 |

**没有第四档。** 模型档位和思考强度分别设置：`model:` 决定选哪个模型，`effort`（`minimal`–`max`）决定同一档内思考多深。代理可以设置 `effort`，技能不能设置。详见 [`../rules/model-routing.md`](../rules/model-routing.md)。

## 上游层级到本平台档位的映射

这张表只用于**读上游文档时做换算**，不是本仓库的配置——本仓库的配置就是 `model:` 里的三档。

| 上游层级 | 本平台 | 判断依据（不是名字，是职责） |
|---|---|---|
| Fable | `reasoning` | 上游把它留给人类亲自操盘的最难长程任务；本平台没有「第四个更贵的档」可对应，需要时就选 `reasoning` 并缩小上下文 |
| Opus | `reasoning` | 上游用它跑高判断力代理；本仓库的 9 个代理钉在这里 |
| Sonnet | `default` | 上游审读/批评的默认档；本仓库 8 个代理钉在这里 |
| Haiku | `lite` | 上游机械劳动档；本仓库 2 个代理钉在这里 |
| `effort: low/medium/high/xhigh/max` | **同名保留，但用于设置思考强度，不用于选择模型档位** | 代理 frontmatter 的 `effort:` 会被读取，并施加到子代理会话的思考预算；技能里写它无效 |

## 怎么改档位

改代理或技能 frontmatter 里的 `model:` 字段，取值只能是 `default` / `lite` / `reasoning`。

```yaml
---
name: quarto-fixer
model: default
---
```

写完跑一遍归一化脚本，确认没有残留的旧档位名：

```bash
python scripts/normalize-model-tiers.py --dry-run    # 应当报 0 个文件需要改
```

## 谁在把关

- `scripts/normalize-model-tiers.py`：把 `opus` / `sonnet` / `haiku` / `inherit` 归一化到三档，并删除技能 frontmatter 中无效的 `effort:`；代理 frontmatter 中的 `effort:` 必须保留，因为平台会读取并应用它。脚本具有幂等性：可以重复运行，重复运行不会继续改动已经归一化的文件。
- `scripts/check-spec-conformance.py`：把 `effort` 标为「技能里无对应语义」的提示项——技能加载器不读它。（`model` **不在**这个名单里：技能写了它，加载器会拿它对模型目录校验。）
- `scripts/check-model-versions.sh`（上游原件）：在 POSIX bash 环境下解析本文件的 `<!-- CURRENT: ... -->` 标记。由于本仓库的档位名不含版本号，该脚本在本仓库不会执行有效的版本号校验，但仍会返回通过；因此这个通过结果不能作为模型版本已核验的证据。保留它只是为了让上游同步后的检查流程仍能运行。
