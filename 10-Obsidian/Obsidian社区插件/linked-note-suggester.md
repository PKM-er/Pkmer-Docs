---
uid: 1796981861950002
title: "Obsidian 插件：Linked Note Suggester"
tags: ["模板与链接处理", "搜索与排序", "效率工具", "obsidian插件"]
description: "基于内容相似度，为你推荐可链接的相关笔记，并在插入前供你确认。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Linked Note Suggester

> [!Note] 插件名片
> - 插件名称：Linked Note Suggester
> - 插件作者：Atlas Creative
> - 插件说明：基于内容相似度，为你推荐可链接的相关笔记，并在插入前供你确认。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '搜索与排序', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-linked-note-suggester)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?linked-note-suggester)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-linked-note-suggester/master/README.md)



## 概述

Linked Note Suggester 旨在解决笔记库中链接建立困难的问题，它通过内容相似度分析，自动推荐与当前笔记相关的其他笔记。核心功能是基于关键词匹配或可选的嵌入向量技术，在插入链接前提供预览界面，让你能够确认哪些建议值得添加，从而高效地构建笔记间的关联网络。

想象一下，当你撰写一篇关于“机器学习”的笔记时，插件会扫描整个库，找出其他提及该主题或相关概念的笔记，并在弹窗中列出这些候选项。你可以勾选那些确实相关的笔记，选择将链接插入到光标处，或者统一追加到笔记末尾的“## Related”部分。这种流程避免了手动搜索和记忆笔记名称的繁琐，让知识连接变得更加直观和快速。

相比许多直接插入链接的插件，Linked Note Suggester 强调“先审查后插入”的工作流，提供了带简短理由的复选框界面，让你对每条建议有完全的控制权。它支持纯本地关键词模式，无需任何 API 即可使用，保护隐私；若需更精准的语义匹配，也可配置嵌入 API。此外，用户还可以自定义排除特定文件夹、调整最大建议数量和最低匹配分数，以适应不同的库结构。

需要注意的是，若启用嵌入模式，笔记内容会被发送到你配置的 API 端点，因此涉及敏感信息时应谨慎选择模式或端点。该插件不适合那些希望完全自动化、无需人工确认链接插入的场景，也不适合笔记库极小、手动查找链接成本极低的用户。对于追求链接质量、希望保持库内结构清晰且重视隐私控制的用户，它是一个值得尝试的工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


