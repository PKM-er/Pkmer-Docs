---
uid: 1796981887308000
title: "Obsidian 插件：Tag Section Collector"
tags: ["搜索与排序", "文字处理", "效率工具", "obsidian插件"]
description: "查找包含指定标签的标题区块，并将你选中的内容以 Markdown 格式复制。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tag Section Collector

> [!Note] 插件名片
> - 插件名称：Tag Section Collector
> - 插件作者：thejifa
> - 插件说明：查找包含指定标签的标题区块，并将你选中的内容以 Markdown 格式复制。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['搜索与排序', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/coreynasfell/tag-section-collector)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tag-section-collector)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/coreynasfell/tag-section-collector/master/README.md)



## 概述

Tag Section Collector 旨在解决从大量笔记中快速提取特定主题内容的需求。它通过识别笔记中带有指定标签的标题段落，将这些分散的内容集中展示，并允许用户勾选后一键复制为 Markdown 格式。该插件的核心逻辑是“只读不写”，它仅读取笔记内容并复制到剪贴板，绝不会修改或移动原始笔记，确保你的知识库结构保持原样。

假设你正在整理一份关于“项目管理”的周报，而相关经验分散在多篇日常记录中。你可以运行该插件，选择 `#project` 标签，在弹出的列表中勾选最近几篇笔记里包含该标签的章节，点击复制后直接粘贴到周报文档中。或者，当你需要汇总所有标记为 `#idea` 的灵感片段时，它也能帮你快速收集这些碎片化信息，无需手动翻阅和复制粘贴。

与 Tag Summary 或 Tag Buddy 等同类插件不同，后者通常是将带有标签的段落汇总生成一个新的笔记文件，而 Tag Section Collector 专注于“标题段落”的提取，且提供高度灵活的格式控制。你可以选择是否保留标题行、是否添加源文件链接、是否移除标签本身，甚至调整标题层级以适配粘贴目标。这种“复制而非生成”的模式，让你能更自由地决定内容最终去向，无论是粘贴到另一篇笔记、邮件还是外部文档。

使用前需注意，标签匹配是大小写敏感的，`#Faith` 和 `#faith` 被视为不同标签。默认情况下，它不会匹配笔记顶部 YAML 区域中的标签，如需包含需手动开启设置。此外，该插件不适合那些希望自动将提取内容合并进现有笔记或创建新汇总笔记的用户，因为它仅负责复制文本。如果你需要的是自动归档或批量生成报告，可能需要寻找其他具备写入功能的插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


