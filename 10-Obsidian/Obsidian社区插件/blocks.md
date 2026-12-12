---
uid: 1796981845823002
title: "Obsidian 插件：Blocks"
tags: ["模板与链接处理", "第三方工具集成", "自动化与AI", "效率工具", "obsidian插件"]
description: "在 Obsidian 之外也能用的嵌入功能。把代码块、章节或整篇笔记以纯 Markdown 形式复制到别处，内容会自动保持同步更新。这样，AI 智能体、GitHub 以及其他应用读到的就是实际文本，而不是一个链接。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Blocks

> [!Note] 插件名片
> - 插件名称：Blocks
> - 插件作者：Raindown
> - 插件说明：在 Obsidian 之外也能用的嵌入功能。把代码块、章节或整篇笔记以纯 Markdown 形式复制到别处，内容会自动保持同步更新。这样，AI 智能体、GitHub 以及其他应用读到的就是实际文本，而不是一个链接。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '第三方工具集成', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rainpour/obsidian-blocks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?blocks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rainpour/obsidian-blocks/master/README.md)



## 概述

Blocks 插件旨在解决 Obsidian 嵌入链接在外部环境中失效的问题。它允许你将笔记中的特定块、章节或整篇内容，以纯 Markdown 文本的形式复制到其他笔记中。与普通嵌入不同，这些副本会随源内容的编辑自动同步更新，确保数据始终一致。这意味着你只需维护单一数据源，即可在所有副本中保持最新状态，无需手动同步或重复输入。

典型场景包括将关键决策同步至项目文档，或让 AI 助手直接读取笔记内容。例如，在会议纪要中标记“周五发布 v2”这一项，将其引用到任务清单中。当你在原纪要中修改日期时，任务清单中的文本会自动更新。另一个例子是将笔记中的表格复制到 GitHub README 中，这样在 GitHub 页面上看到的是实际的表格数据，而非无法解析的 Obsidian 链接，便于团队协作和代码审查。

相比传统嵌入，Blocks 的核心优势在于跨平台可读性。AI 代理、Git 版本控制、GitHub 以及其他 Markdown 应用都能直接读取其中的文本内容，而不是看到一串无效的链接。此外，它复用了 Obsidian 原生的块 ID 机制，无需学习新的语法。如果启用了功能更强大的 Raindown 插件，Blocks 会自动停用，因为 Raindown 已包含其全部功能并支持更多组件。

使用前需注意，若笔记内容包含空行，需使用 HTML 注释语法包裹引用标记，以便插件准确识别复制范围。该插件不适合仅在 Obsidian 内部阅读笔记的用户，因为原生嵌入已能满足需求。它主要服务于那些需要笔记在 Obsidian 之外被其他工具、AI 或版本控制系统读取的场景。如果不需要跨应用共享文本内容，安装此插件可能并无必要。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


