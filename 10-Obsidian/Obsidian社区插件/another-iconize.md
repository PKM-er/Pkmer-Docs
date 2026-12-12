---
uid: 1796981844374009
title: "Obsidian 插件：another-iconize"
tags: ["样式与美化", "文件管理", "界面优化", "obsidian插件"]
description: "在文件浏览器中为文件和文件夹显示图标：可按类型和扩展名、按规则，或逐个设置。仓库同步后，图标位置依然准确无误。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：another-iconize

> [!Note] 插件名片
> - 插件名称：another-iconize
> - 插件作者：somebodil
> - 插件说明：在文件浏览器中为文件和文件夹显示图标：可按类型和扩展名、按规则，或逐个设置。仓库同步后，图标位置依然准确无误。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['样式与美化', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/somebodil/another-iconize)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?another-iconize)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/somebodil/another-iconize/master/README.md)



## 概述

another-iconize 旨在解决 Obsidian 文件列表中图标单一的问题，它允许用户根据文件类型、扩展名、自定义规则或单个文件来设置图标。插件默认会为文件夹和各类文件（如笔记、图片、PDF）分配基础图标，用户可在此基础上进行个性化调整，让文件浏览器的视觉呈现更加清晰直观。

典型场景包括按年份归档笔记或批量管理代码文件。例如，你可以设置规则让所有以“2024”命名的文件夹显示日历图标，或者为 `.ts` 和 `.js` 文件统一指定代码图标。此外，针对特定文件，你可以通过右键菜单直接输入 Emoji 或选择 Lucide 图标库中的图形，快速实现单个文件的视觉标记。

该插件的核心特色在于其同步友好的数据存储机制。它仅将用户修改过的图标配置写入数据文件，启动 Obsidian、开关插件或增删文件时均不产生写入操作。这种设计避免了多设备同步时因频繁写入导致的冲突，确保图标设置在同步后依然准确，且能自动适配其他设备带来的文件变更。

需要注意的是，图标显示依赖于 Obsidian 内置的 Lucide 图标库及其他插件提供的图标。如果某设备缺少特定图标，该位置将显示为空，但设置本身不会丢失。此外，该插件主要服务于视觉美化与快速识别，并不具备文件重命名或批量移动等文件管理功能，若需深度文件操作，建议搭配其他工具使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


