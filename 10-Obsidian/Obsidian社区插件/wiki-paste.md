---
uid: 1796981896173002
title: "Obsidian 插件：Wiki Paste"
tags: ["编辑工具", "文字处理", "学术与科研", "obsidian插件"]
description: "保留复制的 Wiki 文本，转换网页和 AI 生成的 LaTeX 公式，并增强 Obsidian 中 Canvas 和 Markdown 的粘贴体验。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Wiki Paste

> [!Note] 插件名片
> - 插件名称：Wiki Paste
> - 插件作者：xfjbnlsnflb
> - 插件说明：保留复制的 Wiki 文本，转换网页和 AI 生成的 LaTeX 公式，并增强 Obsidian 中 Canvas 和 Markdown 的粘贴体验。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文字处理', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hawaka6667-dev/obsidian-wiki-paste)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wiki-paste)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hawaka6667-dev/obsidian-wiki-paste/master/README.md)



## 概述

Wiki Paste 主要解决从网页和 AI 聊天界面复制内容到 Obsidian 时格式混乱的问题。它核心功能是自动将网页渲染的数学公式（如 KaTeX、MathJax）和 AI 回复中的 LaTeX 代码，转换为 Obsidian 原生的 `$...$` 或 `$$...$$` 格式。同时，它优化了 Canvas 画布的操作体验，支持卡片自动扩展以适配内容大小，并允许在 Canvas 卡片与 Markdown 笔记之间直接复制粘贴内容，避免了传统剪贴板在两者间转换时的格式丢失或手动调整。

典型场景包括：当你从 Wikipedia 或知乎复制包含复杂公式的段落时，直接粘贴即可得到干净的行内或块级公式，无需手动清理转义字符；或者在整理 AI 助手（如 ChatGPT、Claude）的回答时，插件会自动识别并转换其中的数学符号，确保笔记中的公式显示正常。此外，在 Canvas 中制作思维导图或知识图谱时，你可以直接复制多个卡片并粘贴到另一张画布或 Markdown 文件中，插件会自动处理分隔符和嵌入图片，大幅减少手动排版时间。

相比其他仅处理文本粘贴的插件，Wiki Paste 的特色在于对 Canvas 工作流的深度集成和智能编辑快捷键。它提供了类似 OneNote 的 `Ctrl+A` 渐进式选中（先选当前行，再选全文），以及 `Alt+↑/↓` 快速移动选中行，这些功能在 Markdown 和 Canvas 编辑器中均有效。此外，它还能自动补全 `%%` 注释符号，提升编写效率。这些细节设计使得它在处理混合了代码、公式和画布元素的复杂笔记时，比通用粘贴插件更顺手。

使用前请注意，该插件主要优化粘贴行为，若你依赖特定的“粘贴为纯文本”习惯，建议在设置中关闭相关转换选项，以免干扰原有工作流。它不适合需要保留原始 HTML 结构或进行复杂网页逆向工程的用户，因为其核心目标是生成干净的 Obsidian Markdown。另外，部分实验性功能（如显示粘贴选项弹窗）默认关闭，如需使用请在设置中手动开启。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


