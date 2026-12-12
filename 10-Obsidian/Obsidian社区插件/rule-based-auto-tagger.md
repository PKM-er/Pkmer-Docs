---
uid: 1796981882339000
title: "Obsidian 插件：Rule-Based Auto-Tagger"
tags: ["自动化与AI", "效率工具", "数据处理", "obsidian插件"]
description: "对笔记应用本地关键词和正则表达式标签规则，支持批量预览和关键词建议。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Rule-Based Auto-Tagger

> [!Note] 插件名片
> - 插件名称：Rule-Based Auto-Tagger
> - 插件作者：remriel
> - 插件说明：对笔记应用本地关键词和正则表达式标签规则，支持批量预览和关键词建议。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['自动化与AI', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/remriel/obsidian-rule-based-auto-tagger)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rule-based-auto-tagger)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/remriel/obsidian-rule-based-auto-tagger/master/README.md)



## 概述

Rule-Based Auto-Tagger 旨在通过本地化的关键词和正则表达式规则，帮助用户建立可控且统一的标签体系。它完全在 Obsidian 内部运行，不依赖任何大语言模型、网络请求或 API 密钥，确保数据隐私与安全。插件的核心能力是自动扫描笔记正文，根据预设规则匹配特定词汇或模式，并将对应的标签写入笔记的 Frontmatter 或行内位置，从而解决手动打标繁琐且标准不一的问题。

典型的使用场景包括对大量历史笔记进行批量整理，或针对特定项目文件夹进行自动化分类。例如，你可以设置规则让包含“Machine Learning”的笔记自动添加 #ai 和 #ml 标签；或者在撰写会议记录时，当笔记中出现“meeting”一词，插件便会自动标记 #meeting。此外，插件还提供基于词频的关键词建议功能，当你不确定该给当前笔记打什么标签时，它会根据笔记中高频出现的非停用词提供候选列表，辅助你快速决策。

相比依赖云端 AI 的同类插件，该插件最大的特色在于其完全离线运行和规则的可控性。所有匹配逻辑均在本地执行，既保护了数据隐私，又避免了网络延迟。其规则系统支持精确的词组匹配和正则表达式，且能区分大小写，允许用户定义非常细致的分类逻辑。此外，批量操作前均提供预览功能，让你可以在应用更改前确认影响范围，避免误操作。

使用前需注意，正则表达式规则应保持简单以确保执行效率，且插件仅扫描笔记正文而不包括 Frontmatter。它不适合需要高度语义理解或复杂上下文推理的自动打标需求，因为它是基于规则的匹配而非智能生成。如果笔记中存在未闭合的代码块，行内标签可能会被视为代码内容。建议先在小范围文件夹中测试规则，确认无误后再启用全库自动打标或批量操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


