---
uid: 1796981845782009
title: "Obsidian 插件：Blades in the Dark Clocks"
tags: ["图表与可视化", "样式与美化", "效率工具", "obsidian插件"]
description: "从 YAML 代码块中渲染《暗影之刃》风格的进度时钟。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Blades in the Dark Clocks

> [!Note] 插件名片
> - 插件名称：Blades in the Dark Clocks
> - 插件作者：Alex Riviere
> - 插件说明：从 YAML 代码块中渲染《暗影之刃》风格的进度时钟。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '样式与美化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fimion/obsidian-bitd-clocks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bitd-clocks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fimion/obsidian-bitd-clocks/master/README.md)



## 概述

Blades in the Dark Clocks 插件旨在将《暗影之刃》风格的进度时钟直接渲染在 Obsidian 笔记中，解决传统文本记录进度不够直观的问题。其核心机制是基于 YAML 代码块存储时钟状态，确保笔记内容保持纯文本的可读性与可移植性。用户只需在笔记中插入特定的 `clock` 代码块，即可通过简单的键值对定义时钟名称、总切片数及已填充数，插件会自动将其转化为带有扇形分割线和剩余计数的可视化图形，让进度追踪一目了然。

该插件特别适用于跑团记录或项目进度管理。例如，在记录“蓝衣人巡逻警觉度”时，你可以创建一个 4 切片时钟，随着剧情推进逐步填充切片；或者在一个代码块中同时管理多个任务，如“潜入庄园”和“复仇计划”，通过列表形式并列展示不同任务的进度状态。这种布局不仅节省空间，还能让多个关联事件的进度对比更加清晰。

相比其他进度管理工具，该插件最大的特色在于其交互性与链接支持。时钟名称和描述均支持 Markdown 及内部双链，点击即可跳转并显示预览，极大增强了笔记间的关联性。此外，它提供了下拉菜单直接修改填充数和总切片数，变更会实时写回 YAML，无需手动编辑代码。插件还支持通过命令面板快速插入新时钟，或在现有块中点击按钮添加，并允许自定义时钟线条颜色以匹配主题，在桌面端和移动端均可流畅使用。

使用前需注意，插件在保存更改时会重新序列化 YAML，因此代码块内的注释会被移除，建议避免在 `clock` 块内添加注释。此外，该插件专为《暗影之刃》风格的扇形时钟设计，如果你需要的是线性进度条、甘特图或复杂的任务依赖关系管理，此插件可能并不适合。它更侧重于轻量级的状态可视化，而非复杂的项目管理流程。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


