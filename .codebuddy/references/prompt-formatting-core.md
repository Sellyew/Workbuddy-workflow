# 提示词格式化核心 —— 已退役（v2.6）

本文件曾存放 `/prompt` 与 `/prompt-only` 两个技能使用的六段式提示词骨架（Role／Task／Context／Constraints／Output format／Bookend），这两个技能已在 v2.0 退役。文件在 v2.6 被移除，因为其中的脚手架（以禁止为主的约束、固定的行数与句数上限、强制性的收尾自检）正是当前模型会照字面过度执行的规定。当时唯一仍指向本文件的链接也与取代它的规则相互矛盾。

这些做法现由 [`prompt-shaping.md`](../rules/prompt-shaping.md) 规定。本文件仅作为占位页保留，以便历史 CHANGELOG 中的链接仍能解析。
