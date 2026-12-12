---
uid: 1796981886808001
title: "Obsidian 插件：Swipe Triage"
tags: ["移动端优化", "效率工具", "自动化与AI", "文件管理", "界面优化", "obsidian插件"]
description: "把任意文件夹里的笔记，或是多卡片 Markdown 摘要，一键变成手机友好的滑动卡片，方便你快速人工或借助 AI 进行筛选。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Swipe Triage

> [!Note] 插件名片
> - 插件名称：Swipe Triage
> - 插件作者：Scott Cragun
> - 插件说明：把任意文件夹里的笔记，或是多卡片 Markdown 摘要，一键变成手机友好的滑动卡片，方便你快速人工或借助 AI 进行筛选。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['移动端优化', '效率工具', '自动化与AI', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/scottiebakana/obsidian-swipe-triage)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?swipe-triage)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/scottiebakana/obsidian-swipe-triage/master/README.md)



## 概述

Swipe Triage 将 Obsidian 中的任意文件夹转化为移动端友好的滑动卡片界面，旨在解决大量笔记或摘要难以快速处理的问题。其核心功能是通过左右上下四个方向的滑动手势，对笔记进行即时分类、移动或标记状态，让繁琐的整理工作变得像刷社交媒体一样直观高效。

典型场景包括处理每日接收的网页剪藏或 AI 生成的阅读摘要。例如，你可以将 `Clippings` 文件夹设为滑动队列，向右滑动表示“保留”并自动归档到指定文件夹，向左滑动表示“丢弃”并移至回收站。对于包含多个条目的长文摘要，插件支持将每个二级标题识别为独立卡片，滑动操作仅更新该条目的状态标记，而不影响其他内容。

相比同类插件，Swipe Triage 的最大特色在于其配置透明且兼容 AI 工作流。所有设置存储在文件夹内的纯文本 `_deck.md` 文件中，不仅方便跨设备同步，还能被 AI 工具读取。插件提供“复制 AI 提示词”功能，可让外部脚本或大模型按照你的分类标准自动生成符合格式的笔记，形成从生成到人工筛选的完整闭环。

使用前需注意，该插件主要面向手动或半自动的分拣场景，不适合需要复杂逻辑判断或批量自动化的需求。此外，虽然默认操作可撤销，但“移至回收站”的操作在切换界面后需从回收站恢复。若你的笔记结构非常复杂，或不需要移动端滑动体验，仅依赖桌面端批量操作，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


