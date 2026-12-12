---
uid: 1796981850753000
title: "Obsidian 插件：Done Task"
tags: ["任务管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "自动将已完成的任务（连同其子任务和标题上下文）移动到通过 frontmatter 开启该功能的笔记中的“Done”标题下。可与 Tasks 插件配合使用。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Done Task

> [!Note] 插件名片
> - 插件名称：Done Task
> - 插件作者：Kian Paimani
> - 插件说明：自动将已完成的任务（连同其子任务和标题上下文）移动到通过 frontmatter 开启该功能的笔记中的“Done”标题下。可与 Tasks 插件配合使用。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kianenigma/obsidian-done-task)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?done-task)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kianenigma/obsidian-done-task/master/README.md)



## 概述

Done Task 旨在解决 Obsidian 笔记中已完成任务混杂在待办列表中的问题，其核心功能是自动将已勾选的任务归档。该插件会识别笔记中所有已完成的根任务，将其连同嵌套的子任务以及原有的标题层级上下文，统一移动至笔记底部的 `## Done` 区域。这一机制确保你的笔记主体始终只展示当前待处理的事项，保持列表的整洁与聚焦，同时通过保留标题路径，让你能清晰追溯每个归档任务原本所属的项目或周计划。

典型的使用场景包括周计划或项目管理的日常维护。例如，在“第 49 周工作”笔记中，当你勾选了“准备 Q1 路线图”及其所有子任务后，插件会自动将该任务块移至底部 Done 区，并保留“工作”这一标题层级。对于包含多个子任务的复杂项目，如“计划旅行”，你可以选择让每个完成的子任务立即归档，或者等待整个任务树全部完成后一并移动，从而灵活适应不同的任务管理节奏。

相比其他同类插件，Done Task 的特色在于其精细的上下文保留机制与安全性。它不仅移动任务，还完整复制任务所在的标题路径，避免归档后丢失来源信息。此外，它与流行的 Tasks 插件深度兼容，能自动识别并保留由 Tasks 插件生成的完成日期标记。插件采用严格的“仅当所有子任务完成才移动”或“即时移动子任务”两种策略，且对代码块、重复任务替换等复杂情况具有极高的容错性，多次运行也不会产生重复或错误。

使用前需注意，该功能仅在笔记 Frontmatter 中显式添加 `done-task: true` 时生效，这是一种按需启用的设计。它主要处理标准的 Markdown 复选框列表，对于编号列表、引用块或 Callout 中的任务不予处理。如果你希望任务完成后立即从列表中彻底删除，或者需要跨笔记的全局任务视图，此插件可能不是最佳选择，因为它专注于单篇笔记内的局部归档整理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


