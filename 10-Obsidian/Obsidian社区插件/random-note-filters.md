---
uid: 1796981880323002
title: "Obsidian 插件：Random Note Filters"
tags: ["搜索与排序", "导航与状态栏", "效率工具", "obsidian插件"]
description: "从指定文件夹、标签、属性或当前搜索结果中，随机打开或链接一篇笔记。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Random Note Filters

> [!Note] 插件名片
> - 插件名称：Random Note Filters
> - 插件作者：siulved54
> - 插件说明：从指定文件夹、标签、属性或当前搜索结果中，随机打开或链接一篇笔记。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['搜索与排序', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/perezamadorluisenrique-gif/random-note-filters)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?random-note-filters)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/perezamadorluisenrique-gif/random-note-filters/master/README.md)



## 概述

Random Note Filters 旨在解决 Obsidian 核心“随机笔记”功能范围过大且缺乏筛选的问题。它允许用户根据文件夹、标签、属性或当前搜索结果，从特定子集中随机抽取并打开或链接笔记。除了基本的随机打开功能，它还支持将随机笔记链接直接插入到光标处，极大地简化了笔记间的随机连接过程，让随机浏览变得更具针对性。

典型的使用场景包括重新发现被遗忘的孤立笔记，或者在写作时随机插入相关参考。例如，当你正在撰写一篇关于“项目管理”的笔记时，可以运行“打开带有相同标签的随机笔记”命令，系统会从所有包含该标签的笔记中随机抽取一篇，帮助你获取意想不到的灵感。另一个场景是利用“从搜索结果中打开随机笔记”，先通过搜索框筛选出特定主题的文件，再从中随机抽取，实现基于当前上下文的随机探索。

相比同类插件，Random Note Filters 的核心特色在于其智能的防重复机制和灵活的排除规则。它会自动跳过最近抽取过的笔记（默认20篇，可配置），确保在小范围内能完整遍历后再重复。此外，它支持通过设置排除特定文件夹或标签（包括嵌套标签），有效避免隐私笔记或模板文件被随机选中。插件完全离线运行，支持移动端，且所有数据仅存储在本地，不上传任何内容。

需要注意的是，该插件仅对 Markdown 笔记生效，图片、PDF 等非文本文件不在抽取范围内。此外，依赖核心搜索面板的“从搜索结果中随机”功能，若未来 Obsidian 版本变更内部接口，该特定命令可能失效，但其他功能不受影响。如果你需要基于复杂逻辑（如 Dataview 查询）进行随机抽取，或者需要自动化的批量随机处理，此插件可能无法满足需求，它更侧重于手动触发的即时随机浏览体验。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


