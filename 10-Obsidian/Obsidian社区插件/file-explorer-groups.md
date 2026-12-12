---
uid: 1796981852160000
title: "Obsidian 插件：File Explorer Groups"
tags: ["文件管理", "界面优化", "导航与状态栏", "obsidian插件"]
description: "在文件浏览器中，将顶层文件夹显示为带名称的分组横幅，并支持可选的拖拽排序。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：File Explorer Groups

> [!Note] 插件名片
> - 插件名称：File Explorer Groups
> - 插件作者：Top Tier Content
> - 插件说明：在文件浏览器中，将顶层文件夹显示为带名称的分组横幅，并支持可选的拖拽排序。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '界面优化', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/top-tier-content/file-explorer-groups)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?file-explorer-groups)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/top-tier-content/file-explorer-groups/master/README.md)



## 概述

File Explorer Groups 将库根目录下的顶级文件夹转化为文件资源管理器中的醒目分组横幅。它不替换原生面板，也不新增侧边栏，而是直接在现有界面中为每个顶级文件夹添加全宽标题，其下的子文件夹则平铺显示，无需额外缩进。这种设计让库的顶层结构一目了然，通过视觉上的区块划分，帮助用户快速定位不同主题或项目的文件集合，解决了大库中顶层目录混杂难辨的痛点。

典型场景包括管理多项目笔记库或按时间归档资料。例如，将“工作”、“个人”和“归档”作为根目录文件夹，插件会自动生成对应的横幅，点击即可折叠或展开内容；或者在整理大量文献时，按年份创建文件夹，通过横幅快速切换不同年度的资料视图，无需在深层目录中反复导航。

相比同类插件，File Explorer Groups 的核心特色在于其轻量性与原生融合度。它不引入新的排序逻辑冲突，且支持手动拖拽调整分组顺序，这一功能通过钩子实现，允许用户自定义顶级文件夹的显示次序。此外，插件完全离线运行，不收集数据，且支持通过 CSS 自定义横幅颜色以适配深浅色主题，保持了与 Obsidian 原生外观的高度一致性。

使用前需注意，手动排序功能依赖于内部代码钩子，因此严禁与其他修改文件排序的插件（如 Custom File Explorer sorting 或 Manual Sorting）同时启用，以免产生冲突。该插件不提供官方支持，以“现状”提供，适合追求简洁、稳定且无需复杂配置的用户；若你需要高度复杂的自定义排序规则或依赖社区技术支持，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


