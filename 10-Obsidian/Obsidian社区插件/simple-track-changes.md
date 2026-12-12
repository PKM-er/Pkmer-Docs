---
uid: 1796981885749008
title: "Obsidian 插件：Simple Track Changes"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "在实时预览和源码模式下，使用 ++新增内容++ 和 %%~~删除内容~~%% 来追踪更改。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Simple Track Changes

> [!Note] 插件名片
> - 插件名称：Simple Track Changes
> - 插件作者：Oivánngí
> - 插件说明：在实时预览和源码模式下，使用 ++新增内容++ 和 %%~~删除内容~~%% 来追踪更改。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aiuanyu/obsidian-track-changes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?simple-track-changes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aiuanyu/obsidian-track-changes/master/README.md)



## 概述

Simple Track Changes 为 Obsidian 的实时预览和源码模式提供了类似 Word 的修订追踪功能。它通过 `++additions++` 标记新增内容，使用 `%%~~deletions~~%%` 保留并标记删除内容，让用户在编辑时能清晰看到每一处改动。插件仅在编辑状态下激活，阅读视图会自动暂停追踪，避免干扰正常阅读。

典型场景包括协作文档审阅或自我修改记录。例如，在整理会议纪要时，你可以直接划掉过时信息并输入新内容，插件会自动将删除部分包裹在注释标记中，新增部分高亮显示。另一个例子是写作润色，当你调整句子结构时，插件会智能合并连续的修改，防止因误触删除键导致标记格式损坏，确保修订历史完整可查。

相比其他同类插件，该插件具备输入法安全机制，在中文输入过程中会延迟包裹操作，直到候选词确定后才执行标记，避免打断输入体验。此外，它支持自动回退机制，若未安装扩展 Markdown 语法插件，会自动使用原生 HTML 标签渲染新增内容，确保兼容性。浮动指示器提供了快速导航、接受或拒绝修改的便捷按钮，提升了审阅效率。

使用前需注意，`++...++` 语法依赖 Extended Markdown Syntax 插件，若未安装则自动切换为 HTML 标签模式，可在设置中强制指定格式。该插件不适合需要复杂版本对比或多人实时协作的场景，它主要服务于单人编辑过程中的局部修订追踪。若你需要完整的文档历史版本管理，建议搭配其他版本控制插件使用，而非仅依赖此插件的临时标记功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


