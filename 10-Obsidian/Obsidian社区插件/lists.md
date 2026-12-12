---
uid: 1796981862172000
title: "Obsidian 插件：Live Lists"
tags: ["文件管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "自动保持更新的列表。将文件夹中的笔记、带特定标签的笔记或来自基础库的笔记，以纯 Markdown 格式列出，这样 AI 智能体、GitHub 及其他应用读取的是列表本身，而非查询语句。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Live Lists

> [!Note] 插件名片
> - 插件名称：Live Lists
> - 插件作者：Raindown
> - 插件说明：自动保持更新的列表。将文件夹中的笔记、带特定标签的笔记或来自基础库的笔记，以纯 Markdown 格式列出，这样 AI 智能体、GitHub 及其他应用读取的是列表本身，而非查询语句。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rainpour/obsidian-lists)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lists)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rainpour/obsidian-lists/master/README.md)



## 概述

Live Lists 解决动态查询结果无法被外部应用读取的问题。它会在笔记中直接生成并维护纯 Markdown 格式的列表，确保当笔记新增、重命名或删除时，列表内容自动同步更新。无论是按文件夹、标签还是属性筛选，插件都能将查询结果转化为标准的 Markdown 链接或表格，让列表始终反映库中的最新状态。

典型场景包括构建个人知识库索引或管理阅读清单。例如，在笔记中写入 `List: folder: books`，插件会自动列出该文件夹下所有笔记的链接；若使用 Bases 视图，可通过 `List: [[Books.base]]` 将复杂的表格数据直接写入笔记。这样，你无需手动维护索引页，只需关注内容本身，列表便会随库的变化自动调整。

与 Bases 或 Dataview 等仅在内显示结果的插件不同，Live Lists 生成的内容是静态的纯文本。这意味着 AI 助手、GitHub、Git 差异对比以及任何支持 Markdown 的应用都能直接读取列表内容，而非看到无法执行的查询代码。此外，它支持将 Bases 的复杂视图（含过滤、排序）导出为笔记内容，且当启用同系列的 Raindown 插件时，Live Lists 会自动让位以避免冲突。

使用前需注意，若仅在 Obsidian 内部阅读笔记，Bases 已足够，无需此插件。它主要服务于需要跨应用共享索引的场景。另外，对于 Bases 中无法解析的公式过滤条件，插件会显示警告并忽略相关列。如果你的需求是生成静态网站或复杂图表，建议直接考虑功能更全面的 Raindown 插件，因为 Live Lists 是其子集。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


