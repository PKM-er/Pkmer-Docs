---
uid: 1796981851531005
title: "Obsidian 插件：English Word Boundaries"
tags: ["编辑工具", "文字处理", "obsidian插件"]
description: "在按单词删除或移动时，将单词内部的撇号（如 can't、won't）视为单词的一部分。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：English Word Boundaries

> [!Note] 插件名片
> - 插件名称：English Word Boundaries
> - 插件作者：Adi Ron
> - 插件说明：在按单词删除或移动时，将单词内部的撇号（如 can't、won't）视为单词的一部分。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/adiron/obsidian-english-word-boundaries)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?english-word-boundaries)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/adiron/obsidian-english-word-boundaries/master/README.md)



## 概述

English Word Boundaries 旨在解决 Obsidian 默认将单词内部撇号视为单词边界的问题。在英语中，如 "can't" 或 "won't" 这类包含撇号的缩写词，通常被视为一个完整的单词，但原生编辑器会将其拆分为三个部分。该插件通过修正单词识别逻辑，让光标在按词移动或整词删除时，能正确地将这些缩写词作为一个整体处理，从而消除因标点符号导致的操作碎片化，提升编辑流畅度。

想象你在撰写笔记时，需要快速修正或移动包含 "don't" 的句子。使用默认设置，按一次“删除单词”快捷键只会删掉 "don"，你需要按三次才能清空整个词；而启用插件后，一次按键即可完整删除。同样，当使用方向键按词跳转时，光标会直接跳过 "can't" 到达下一个单词，而不会在撇号处停顿，让长文档的浏览和选区操作更加高效自然。

与同类文本处理工具相比，该插件的核心优势在于其精准的边界识别能力。它不仅支持直撇号，还兼容弯撇号，确保在不同字体或输入法环境下表现一致。更重要的是，它采取了保守策略：仅当撇号位于单词中间时才介入，若撇号出现在单词边缘（如所有格 "dogs'" 或特定专有名词 "'Nduja"），插件会保持 Obsidian 原有的默认行为，避免误判，确保在绝大多数常规英语写作场景中既安全又有效。

需要注意的是，该插件主要针对英语书写习惯优化，对于撇号位于单词开头或结尾的情况（如所有格或特定地名）不做特殊处理，仍视为两个单词。如果你主要书写非英语语言，或者频繁处理大量以撇号开头的专有名词，其效果可能有限。此外，它仅优化单词级的导航与删除操作，不涉及拼写检查或语法分析，因此不适合需要深度语言处理的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


