---
uid: 1796981845887003
title: "Obsidian 插件：Book Media Editor"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "直接在原地编辑可折叠块，并为 Markdown 笔记添加本地、锚定式的评论线程。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Book Media Editor

> [!Note] 插件名片
> - 插件名称：Book Media Editor
> - 插件作者：Ewin Shen
> - 插件说明：直接在原地编辑可折叠块，并为 Markdown 笔记添加本地、锚定式的评论线程。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/le-soleil-se-couche/book-media-editor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?book-media-editor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/le-soleil-se-couche/book-media-editor/master/README.md)



## 概述

Book Media Editor 旨在解决 Markdown 笔记中内容折叠与局部讨论的痛点。它允许你在实时预览模式下直接编辑折叠块，无需跳出编辑界面。核心功能包括快速创建可折叠的标题块，以及为特定文本添加锚定批注。所有数据均以标准 Markdown 格式存储：折叠块是 Callout，批注则是脚注，确保笔记的兼容性与可移植性，且完全离线运行，不向任何服务器发送数据。

典型场景包括整理长篇文档或书籍笔记。例如，你可以将章节内容折叠，保持笔记整洁；当读到某段精彩论述时，选中文字添加批注，记录灵感或与他人讨论。点击高亮文本或气泡即可展开评论线程，查看回复、修改内容或管理单条评论。此外，通过命令面板可快速插入不同级别的折叠标题，或在 macOS 上使用快捷键高效切换折叠状态，提升长文档的阅读与编辑效率。

相比其他批注插件，该插件的特色在于其“本地化”与“结构化”存储方式。批注直接关联到脚注定义中，选中文字与回复紧密绑定，避免了传统批注脱离原文上下文的尴尬。它支持通过 CSS 类 `book-media-outline` 美化标题样式，并提供了可选的“作品状态”菜单，用于更新笔记属性。此外，若你从 Notion 迁移，可启用“Legacy comments”选项，自动将旧的 `n1`、`n2` 等脚注识别为批注，实现平滑过渡。

使用前需注意，该插件目前仅支持 Obsidian 桌面端 1.15.0 及以上版本，且界面主要使用中文标签。它不适合需要实时多人协作或云端同步批注的场景，因为所有数据均保存在本地 Markdown 文件中。如果你依赖移动端编辑或需要复杂的权限管理功能，此插件可能无法满足需求。此外，由于批注基于脚注实现，过度使用可能导致文件结构复杂，建议保持批注简洁，以维护笔记的可读性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


