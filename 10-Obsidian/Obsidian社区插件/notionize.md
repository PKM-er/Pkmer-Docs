---
uid: 1796981875073000
title: "Obsidian 插件：Notionize"
tags: ["界面优化", "效率工具", "第三方工具集成", "obsidian插件"]
description: "Obsidian 里的 Notion 体验 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Notionize

> [!Note] 插件名片
> - 插件名称：Notionize
> - 插件作者：lucasvallerius
> - 插件说明：Obsidian 里的 Notion 体验 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '效率工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/avzlucas/notionize)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?notionize)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/avzlucas/notionize/master/README.md)



## 概述

Notionize 旨在解决从 Notion 迁移至 Obsidian 后，用户因缺乏直觉化编辑体验而产生的不适感。它核心引入了类似 Notion 的斜杠菜单与块级拖拽功能，让用户无需记忆 Markdown 语法即可快速构建笔记结构。最关键的是，该插件在底层保持纯 Markdown 格式，所有操作最终仍写入标准文本，确保笔记的长期可维护性与兼容性。

典型场景如撰写项目计划时，在空行输入 `/` 即可调用待办清单或标题块，通过方向键选择并回车确认，无需手动输入 `#` 或 `- [ ]`。另一场景是整理长文结构，鼠标悬停于段落边缘出现的拖柄，可直接拖动整个块（含其嵌套内容）至新位置，或点击拖柄菜单将其转换为引用块，操作流畅且直观。

相比其他增强编辑体验的插件，Notionize 的特色在于“所见即所得”的语法隐藏机制。在实时预览模式下，编辑中的标题符号、引用标记及代码围栏会自动隐藏，仅显示内容本身，待办事项呈现为可点击的真实复选框，Callout 则实时渲染出对应图标与配色。此外，它支持将文件夹笔记以表格或卡片视图展示，利用 Obsidian 内置 Bases 功能实现轻量级数据管理。

使用前需注意，该插件仅在 Live Preview 模式下生效，若切换至 Source 模式，Markdown 语法将重新可见，这是设计使然。它不适合需要频繁手动编辑底层 Markdown 源码，或依赖复杂双链图谱、代码高亮等高级功能的用户。此外，表格与卡片视图功能依赖 Obsidian 1.9 及以上版本，旧版本用户无法使用此部分能力。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


