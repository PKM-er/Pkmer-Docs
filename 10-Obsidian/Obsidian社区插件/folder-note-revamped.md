---
uid: 1796981852713002
title: "Obsidian 插件：Folder Note Revamped"
tags: ["文件管理", "界面优化", "效率工具", "obsidian插件"]
description: "把每个文件夹都变成一篇独立的笔记，现在还支持自动卡片和布局选项。这是 xpgo 原版“文件夹笔记”插件的重制版本。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Folder Note Revamped

> [!Note] 插件名片
> - 插件名称：Folder Note Revamped
> - 插件作者：samplayskeys
> - 插件说明：把每个文件夹都变成一篇独立的笔记，现在还支持自动卡片和布局选项。这是 xpgo 原版“文件夹笔记”插件的重制版本。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/samplayskeys/obsidian-folder-note-revamped-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?folder-note-revamped)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/samplayskeys/obsidian-folder-note-revamped-plugin/master/README.md)



## 概述

Folder Note Revamped 将每个文件夹转化为独立的笔记，解决 Obsidian 中文件夹本身无法直接编辑内容的痛点。它允许你为任意文件夹创建、打开和管理专属笔记，并支持三种存放方式：在文件夹内部、外部或作为索引文件。插件能保持文件夹名与笔记名同步，提供可定制的初始内容模板，并支持一键将现有笔记转换为文件夹笔记，从而将你的知识库转变为层级化的笔记系统。

典型场景包括为项目文件夹建立总览页，或为图片集合生成卡片视图。例如，你可以利用 `ccard` 代码块在笔记中自动生成文件夹内容的卡片式概览，支持自定义列数、样式和图片前缀。对于包含大量图片的文件夹，使用 `{{FOLDER_BRIEF_LIVE}}` 可实时渲染所有笔记的卡片视图，无需手动整理，极大提升了视觉化管理效率。

相比原版插件，该版本修复了兼容性问题，并引入了强大的 `ccard` 布局系统，能在任意笔记中展示文件夹结构。它与 Waypoint 插件配合良好，后者可为文件夹笔记生成自动目录，使文件夹链接出现在 Obsidian 关系图中，弥补了 `ccard` 代码块不被图谱识别的不足。此外，它提供了更灵活的设置选项，如自定义创建笔记的快捷键和自动重命名功能。

需注意，自动重命名功能仍处于实验阶段，可能偶尔失效，需手动修正。若你主要依赖图谱视图来管理文件夹间的链接关系，单独使用 `ccard` 可能不够，需搭配 Waypoint。此外，从原版迁移时需手动复制配置文件，且不能同时启用两个插件，以免冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


