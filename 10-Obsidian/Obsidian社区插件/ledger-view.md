---
uid: 1796981861171000
title: "Obsidian 插件：Ledger Viewer"
tags: ["编辑工具", "数据处理", "效率工具", "obsidian插件"]
description: "用 VSCode 风格的语法高亮打开并编辑 Ledger CLI 文件（.ledger）。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ledger Viewer

> [!Note] 插件名片
> - 插件名称：Ledger Viewer
> - 插件作者：qnosuke
> - 插件说明：用 VSCode 风格的语法高亮打开并编辑 Ledger CLI 文件（.ledger）。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/qnosuke/ledger-view)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ledger-view)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/qnosuke/ledger-view/master/README.md)



## 概述

Ledger Viewer 专为在 Obsidian 中处理 Ledger CLI 纯文本会计文件而设计，支持 `.ledger`、`.ldg` 等多种扩展名。它基于 CodeMirror 6 提供完整的编辑体验，包括行号、多光标、撤销重做及自动换行。插件移植了 VSCode 的语法高亮规则，并严格遵循 VSCode 的 Dark+ 和 Light+ 配色方案，能随 Obsidian 的主题自动切换，确保在查看账目时拥有清晰、一致的视觉体验。

该插件适合需要频繁查阅或修改个人账目的用户。例如，你可以直接在笔记库中打开月度账本文件，利用高亮功能快速定位日期、金额和账户名称，无需切换至外部编辑器。对于使用 hledger 或 Ledger 的用户，它让“笔记即账本”的工作流更加流畅，支持在移动端和桌面端无缝编辑，满足随时随地记录收支的需求。

相比同类插件，Ledger Viewer 的一个显著优势在于其对混合行的高亮处理。当一行中既有指令（如 `account`）又有注释时，VSCode 原版扩展可能会丢失整行颜色，而本插件能保留关键字和账户的高亮，仅将尾部注释着色，提升了复杂账目文件的阅读效率。此外，它具备自动保存和外部变更自动重载功能，能有效配合同步工具，减少数据冲突风险。

需要注意的是，该插件主要服务于 Ledger 语法的可视化与编辑，并不提供账目统计、图表生成或数据导出等分析功能。如果你的核心需求是复杂的财务分析或报表生成，此插件可能无法满足。此外，虽然支持自动保存，但在进行大规模重构或敏感数据操作时，建议手动备份或确认保存状态，以确保数据安全性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


