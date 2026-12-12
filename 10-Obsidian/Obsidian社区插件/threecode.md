---
uid: 1796981888255008
title: "Obsidian 插件：threecode"
tags: ["编程与脚本", "导航与状态栏", "编辑工具", "obsidian插件"]
description: "在 Obsidian 中使用 T3 Code，支持笔记上下文和仓库范围内的导航。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：threecode

> [!Note] 插件名片
> - 插件名称：threecode
> - 插件作者：krisspy
> - 插件说明：在 Obsidian 中使用 T3 Code，支持笔记上下文和仓库范围内的导航。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '导航与状态栏', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kriss-spy/obsidian-t3code)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?threecode)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kriss-spy/obsidian-t3code/master/README.md)



## 概述

Threecode 将 T3 Code 工作区直接嵌入 Obsidian，让 AI 智能体与笔记共存于同一界面。它允许你在撰写提示词时，直接从文件浏览器拖入笔记或文件夹，甚至包含未保存的编辑内容，为 AI 提供精准的库内上下文。同时，你可以将 T3 生成的 Markdown 文件直接在 Obsidian 原生编辑器中打开，利用其属性、内部链接和阅读视图进行后续编辑，无需在两个独立应用间切换。

典型场景包括：当你需要基于特定客户反馈撰写产品简报时，可以将相关的“客户声音”笔记直接拖入 T3 对话框，让 AI 结合这些具体数据生成初稿；或者当 AI 生成了新的研究文档，你可以直接点击“在 Obsidian 中打开”，在熟悉的界面中利用 wikilink 补全功能完善内容，最后通过“将草稿返回 T3”命令同步回工作区，实现无缝协作。

相比单纯的聊天插件，Threecode 的核心特色在于深度整合 Obsidian 的库结构。它支持通过笔记别名搜索文件，确保 AI 能准确引用特定笔记；界面颜色、字体可完全跟随 Obsidian 主题，保持视觉统一。此外，它提供独特的“在 Obsidian 中编辑草稿”功能，允许你在原生编辑器中修改 T3 的 Composer 草稿，并将 Wikilink 自动转换为 T3 可识别的文件引用，这是其他插件较少具备的精细化控制能力。

使用前需注意，该插件要求本地已运行 T3 服务器，且不支持 WSL 环境下的 T3 服务器。它仅处理 Markdown、代码和 PDF 预览，Office 文档需另存后用其他应用打开。如果你不需要 AI 辅助，或者希望 AI 操作完全脱离本地库结构、仅处理临时文本，此插件可能过于复杂。它更适合那些希望将 AI 工作流深度嵌入个人知识库管理、且对笔记上下文准确性有较高要求的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


