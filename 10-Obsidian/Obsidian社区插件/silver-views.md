---
uid: 1796981885577005
title: "Obsidian 插件：SILVER Views"
tags: ["样式与美化", "界面优化", "obsidian插件"]
description: "针对 SILVER 主题的“按视图持久化背景预设”：霓虹彩虹 + 标志性配色，绑定到各个窗格，文件切换、分屏或重启后依然保留。- 本插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SILVER Views

> [!Note] 插件名片
> - 插件名称：SILVER Views
> - 插件作者：>dr.kb<
> - 插件说明：针对 SILVER 主题的“按视图持久化背景预设”：霓虹彩虹 + 标志性配色，绑定到各个窗格，文件切换、分屏或重启后依然保留。- 本插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bkornpob/obsidian-silver-views)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?silver-views)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bkornpob/obsidian-silver-views/master/README.md)



## 概述

SILVER Views 专为 SILVER Cat 主题设计，允许用户为工作区内的每个视图独立设置背景色调。它提供霓虹紫、蓝、绿、黄、红以及银色主副色等预设选项，让每个面板拥有独特的视觉风格。这些设置会持久保存，即使切换文件、拆分窗口或重启软件，背景颜色依然保持不变，从而在保持 SILVER 主题整体美学的同时，实现个性化的视觉区分。

典型场景包括多任务并行处理时，你可以为不同的笔记面板分配不同的霓虹色，例如将正在编辑的代码文件设为霓虹蓝，而将阅读中的文档设为霓虹绿，通过颜色快速识别当前焦点。另一个场景是长期项目追踪，你可以为特定项目的笔记固定一种颜色，如银色主色，使其在复杂的标签页布局中一眼可辨，无需依赖文件名或图标来区分内容。

相比其他仅支持全局背景修改的方案，SILVER Views 的核心特色在于“按视图持久化”。它利用 Obsidian 的工作区布局 ID 记忆每个面板的偏好，确保设置不会因窗口拖拽或标签页移动而丢失。此外，它仅作用于主编辑区，侧边栏保持 SILVER 主题默认外观，避免了界面视觉混乱。插件还支持通过右键菜单、命令面板或自定义快捷键快速切换背景，操作便捷且无需离开当前工作流。

使用前必须安装并启用 SILVER Cat 主题，否则插件添加的类名和变量无法被渲染，你将看不到任何变化。该插件仅支持桌面端（Windows, macOS, Linux），且只针对主工作区视图生效，侧边栏无法自定义。如果你使用的是其他主题，或者希望在移动端使用此功能，该插件并不适用。此外，它不包含网络请求或遥测数据，所有数据仅存储在本地插件文件夹中，适合注重隐私的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


