---
uid: 1796981888282001
title: "Obsidian 插件：TickBullet"
tags: ["日历与时间", "编辑工具", "效率工具", "obsidian插件"]
description: "在列表项的短格式和长格式时间戳之间切换，并继承上一个同级项的格式。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TickBullet

> [!Note] 插件名片
> - 插件名称：TickBullet
> - 插件作者：pasio
> - 插件说明：在列表项的短格式和长格式时间戳之间切换，并继承上一个同级项的格式。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pasiooooo/obsidian-tick-bullet)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tick-bullet)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pasiooooo/obsidian-tick-bullet/master/README.md)



## 概述

TickBullet 旨在简化 Obsidian 中列表项的时间戳录入，核心功能是在输入 `-` 后连按两次空格即可快速插入当前时间。在编写正文前，每多按一次空格就能在短格式（如 `12:34`）和长格式（如 `2026-01-01 12:34`）之间切换，无需手动输入或复制粘贴，极大提升了记录效率。

典型场景如记录每日待办或会议笔记。例如，当你快速列出多个任务时，按 `Enter` 新建同级条目会自动沿用上一条的时间格式；若只需标记开始时间，直接输入时间后按 `Enter` 可清除时间但保留列表项，方便后续补充内容。这种设计让时间标记与文本编辑无缝衔接，适合需要频繁记录时间点的场景。

相比同类插件，TickBullet 的特色在于智能继承机制：新建条目时自动匹配上一个同级条目的格式，即使上一条没有时间戳，当前条目也不会强行添加。此外，它支持自定义时间格式的前后缀（如 `[` 和 `]`），并允许通过命令面板灵活更新行首或行尾的时间，提供了更高的格式自由度。

使用前需注意，该插件目前处于 Beta 阶段，未通过 Obsidian 官方人工审核，稳定性可能略逊于成熟插件。它主要服务于列表项的时间标记，若你需要复杂的日期计算、跨笔记时间关联或自动同步系统时间等功能，此插件可能无法满足需求。建议先在小范围笔记中试用，确认其交互习惯符合你的工作流后再全面启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


