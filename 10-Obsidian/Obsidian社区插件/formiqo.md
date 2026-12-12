---
uid: 1796981852826000
title: "Obsidian 插件：Formiqo"
tags: ["样式与美化", "编辑工具", "文字处理", "obsidian插件"]
description: "让 Markdown 更美观。粘贴时自动修复格式错误的 Markdown，统一文档规范，并优化阅读视图体验。—— 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Formiqo

> [!Note] 插件名片
> - 插件名称：Formiqo
> - 插件作者：Somonor Hong
> - 插件说明：让 Markdown 更美观。粘贴时自动修复格式错误的 Markdown，统一文档规范，并优化阅读视图体验。—— 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cachewraith/formiqo)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?formiqo)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cachewraith/formiqo/master/README.md)



## 概述

Formiqo 专为解决从 ChatGPT、GitHub 或网页复制 Markdown 后格式错乱的问题而设计。它能在粘贴瞬间自动修复转义的表格符号、缺失的分隔行以及错误的列表符号，同时提供手动整理笔记格式的命令。该插件完全在本地运行，不依赖网络或 AI 服务，确保数据隐私，并能在阅读视图中优化表格、代码块和标题的视觉呈现，让笔记看起来更整洁专业。

典型场景包括：当你从 AI 助手复制包含表格的回复时，Formiqo 会自动将转义的 `\|` 转换为标准表格，并补全缺失的单元格；或者当你从 Stack Overflow 复制代码和列表时，它能将网页特有的项目符号转换为标准的 Markdown 列表。此外，你可以通过命令快速整理整篇笔记的空行、标题间距和引用格式，无需手动调整每个细节。

相比其他格式化工具，Formiqo 的核心特色在于“安全设计”。它严格区分内容类型，绝不修改代码块、数学公式、Frontmatter 或 HTML 标签，避免破坏笔记的核心数据。每次操作前都会校验结果，若发现任何文字或数字被意外更改，则自动取消操作。此外，它提供可选的“Studio 风格”，能在阅读和编辑模式下呈现类似代码编辑器的清晰排版，且所有视觉设置均可通过 CSS 自定义。

需要注意的是，Formiqo 不修复单个 `#` 开头的标题（因与 Obsidian 标签冲突），也不处理行中间粘贴或多光标粘贴的情况。阅读视图的样式增强仅适用于渲染后的笔记，不影响实时预览模式。如果你主要处理纯文本笔记，或对代码块内部的格式有特殊要求，该插件可能不是最佳选择，因为它专注于修复外部粘贴进来的 Markdown 结构问题。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


