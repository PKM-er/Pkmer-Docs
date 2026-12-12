---
uid: 1796981856513000
title: "Obsidian 插件：HTML Flashcards"
tags: ["学习与教育", "效率工具", "ANKI", "obsidian插件"]
description: "在笔记中用不可见的 HTML 标记来标记间隔重复闪卡，并采用 FSRS 调度算法。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HTML Flashcards

> [!Note] 插件名片
> - 插件名称：HTML Flashcards
> - 插件作者：fabsch225
> - 插件说明：在笔记中用不可见的 HTML 标记来标记间隔重复闪卡，并采用 FSRS 调度算法。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学习与教育', '效率工具', 'ANKI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fabsch225/obsidian-flashcards)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?html-flashcards)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fabsch225/obsidian-flashcards/master/README.md)



## 概述

HTML Flashcards 允许在普通笔记中直接创建间隔重复闪卡，无需导出至外部应用。卡片通过不可见的 HTML 标记行定义，在阅读视图中隐藏，在实时预览中显示为低调标签，源码模式下可见。卡片内容支持标准 Markdown，因此数学公式、高亮、链接和代码块均能正常渲染。插件采用 Anki 同款的 FSRS 算法进行调度，确保复习计划的高效与科学性，并支持桌面、平板及手机多端同步使用。

典型场景包括整理专业笔记时嵌入知识点。例如，在拓扑学笔记中，可将“同伦的定义”设为正面，下方的数学推导设为背面；或者在复习覆盖空间时，利用“卡片区块”功能，将每个小标题作为问题，其下的解释作为答案。此外，若答案仅为一个 Callout（如定理框），插件会自动剥离 Callout 语法，仅展示核心内容，保持界面整洁。

相比同类插件，其核心优势在于卡片完全融入笔记流，且完美兼容 Obsidian 的渲染管线。它支持通过 `id` 属性固定卡片身份，即使大幅修改标题或移动笔记位置，复习历史也不会丢失。此外，插件深度集成 Obsidian 的 Bases 功能，提供类似 Anki 的卡片浏览器，支持按状态筛选、排序及暂停特定卡片，极大提升了管理大量卡片的灵活性。

使用前需注意，标记行必须独立成行且后接空行，否则会被解析为原始 HTML 而非卡片。若同时修改标题和答案，或移动卡片并编辑内容，建议添加 `id` 属性以保留历史记录。该插件不适合需要复杂多媒体（如视频、音频）作为卡片内容的用户，也不适合希望完全脱离笔记结构、在独立应用中管理卡片的人群。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


