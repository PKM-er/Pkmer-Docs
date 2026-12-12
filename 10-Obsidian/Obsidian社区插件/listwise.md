---
uid: 1796981862075000
title: "Obsidian 插件：Listwise"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "移动、缩进、折叠和编辑列表项及其子项，支持多项目选区和多光标操作。提供大纲风格的列表编辑体验，每个操作仅对应一步撤销。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Listwise

> [!Note] 插件名片
> - 插件名称：Listwise
> - 插件作者：vlwkaos
> - 插件说明：移动、缩进、折叠和编辑列表项及其子项，支持多项目选区和多光标操作。提供大纲风格的列表编辑体验，每个操作仅对应一步撤销。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/vlwkaos/obsidian-listwise)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?listwise)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/vlwkaos/obsidian-listwise/master/README.md)



## 概述

Listwise 旨在解决 Obsidian 原生 Markdown 列表缺乏大纲式编辑体验的问题。它让普通列表具备类似 Workflowy 或 Logseq 的交互能力，支持移动、缩进、折叠以及连同子项一起编辑列表项。核心优势在于，它无需改变笔记格式，你的内容依然是任何编辑器都能读取的纯 Markdown 文本，同时实现了“一次操作一步撤销”的精准控制。

典型场景包括快速重构笔记层级或整理复杂任务列表。例如，当你选中多个列表项时，可以直接按 Tab 或 Shift+Tab 将它们整体缩进或提升层级，其子项会自动跟随移动；或者在编辑长列表时，通过拖拽项目符号将某个条目及其子项直接移动到另一个父项内部，无需手动剪切粘贴或调整缩进。

相比同类插件，Listwise 的特色在于对多光标和多选区的支持，所有结构操作都能同步作用于多个光标位置。此外，它能完美保留有序列表的起始编号（如 `3.` 保持为 `3.`），并支持混合使用制表符和空格、以及列表项间存在空行的情况。由于命令 ID 与 Outliner 插件一致，从 Outliner 迁移用户无需重新记忆快捷键，且 Listwise 在移动列表时能保留折叠状态，操作更流畅。

使用前需注意，如果你正在使用 Outliner 插件，必须先禁用它，因为两者处理相同的按键，同时启用会导致冲突。Listwise 目前主要面向桌面端，拖拽功能仅限桌面使用，移动端虽可添加命令图标但尚未充分测试。如果你已经习惯 Outliner 且没有多光标编辑需求，或者不需要保留有序列表起始编号，那么 Listwise 可能并非必需，因为 Outliner 更为成熟稳定。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


