---
uid: 1796981896381005
title: "Obsidian 插件：Workholic"
tags: ["文件管理", "搜索与排序", "界面优化", "效率工具", "obsidian插件"]
description: "在文件浏览器中显示 frontmatter 里的状态、标题、日期和分类，并按状态、日期和标题对文件进行排序。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Workholic

> [!Note] 插件名片
> - 插件名称：Workholic
> - 插件作者：andromediano
> - 插件说明：在文件浏览器中显示 frontmatter 里的状态、标题、日期和分类，并按状态、日期和标题对文件进行排序。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '搜索与排序', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/andromediano/workholic)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?workholic)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/andromediano/workholic/master/README.md)



## 概述

Workholic 旨在解决 Obsidian 文件列表中信息杂乱、缺乏状态追踪的问题。它通过读取笔记 Frontmatter 中的属性，在文件资源管理器中直接展示任务状态、标题、日期和分类，并支持按状态、系列、日期或标题进行智能排序，让笔记列表从单纯的文件夹结构转变为可视化的任务看板。

典型场景适用于项目管理或习惯追踪。例如，你可以将工作笔记标记为“进行中”或“待审核”，通过不同形状的图标快速识别当前焦点；或者利用“系列”功能，将“每周回顾”笔记按顺序自动排列，确保阅读时按时间线展开，无需手动调整文件顺序。

相比同类插件，Workholic 的特色在于其状态标识采用内联 SVG 而非字体图标，确保在桌面和移动端显示一致，且形状本身即可传达进度，不依赖颜色。此外，它允许通过 CSS 变量深度自定义颜色和图标，并支持将已完成的任务自动淡化，使未完成的工作更加突出，视觉层次更清晰。

需要注意的是，该插件的排序功能基于 Obsidian 内部 API，若未来版本更新导致接口变更，排序和标签可能失效并回退至默认显示，但状态图标仍会保留。另外，排序和标签仅在每个文件夹内独立生效，无法跨整个库进行全局分组；标签显示也仅限于文件资源管理器，在标签页或搜索中仍显示原始文件名。因此，它不适合需要全库统一视图或依赖全局搜索标签的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


