---
uid: 1796981854412000
title: "Obsidian 插件：Hide Folders and Files"
tags: ["文件管理", "界面优化", "效率工具", "obsidian插件"]
description: "在文件浏览器中隐藏或切换已配置的文件夹和文件。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Hide Folders and Files

> [!Note] 插件名片
> - 插件名称：Hide Folders and Files
> - 插件作者：Anthirayas
> - 插件说明：在文件浏览器中隐藏或切换已配置的文件夹和文件。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jrayas/hide-folders-and-files)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?hide-folders-and-files)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jrayas/hide-folders-and-files/master/README.md)



## 概述

Hide Folders and Files 旨在解决 Obsidian 文件侧边栏杂乱的问题，允许用户配置并隐藏指定的文件夹和文件。它提供了独立的配置列表，支持精确匹配、前缀或后缀匹配，甚至能忽略大小写。通过简单的开关，你可以让特定内容在文件浏览器中暂时消失，保持界面整洁，同时保留随时恢复显示的能力。

典型场景包括隐藏临时草稿或敏感文档。例如，你可以设置隐藏所有以 `_` 开头的文件，将未完成的笔记从主视图中移除；或者隐藏 `attachments` 文件夹，避免大量图片资源干扰阅读体验。当需要处理这些内容时，只需点击侧边栏按钮或执行命令即可快速切换可见性，无需手动逐个查找或移动文件。

相比同类插件，该插件的核心特色是同时支持文件和文件夹的独立隐藏，并修复了名称包含特殊字符（如引号或括号）导致隐藏失效的问题。它采用代码级匹配而非 CSS 选择器，确保兼容性更稳定。此外，它提供“加入 Obsidian 排除列表”选项，使隐藏项从搜索、图谱视图和未链接提及中彻底消失，实现更深度的视觉隔离。

使用前需注意，若开启排除列表功能，请在禁用插件前关闭该选项，以免残留排除条目。该插件目前尚未经过 Obsidian 官方人工审核，且已知限制是 Quick Explorer 兼容模式仅支持文件夹。如果你需要复杂的权限管理或基于内容自动隐藏，此插件并不适合；它主要服务于静态的、基于名称规则的视觉整理需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


