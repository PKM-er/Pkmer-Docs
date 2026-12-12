---
uid: 1796981849093000
title: "Obsidian 插件：Date Compass"
tags: ["日历与时间", "编辑工具", "模板与链接处理", "obsidian插件"]
description: "按你说话的方式输入日期，并链接到你的日期笔记。——此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Date Compass

> [!Note] 插件名片
> - 插件名称：Date Compass
> - 插件作者：carlesba
> - 插件说明：按你说话的方式输入日期，并链接到你的日期笔记。——此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '编辑工具', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/carlesba/obsidian-date-compass)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?date-compass)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/carlesba/obsidian-date-compass/master/README.md)



## 概述

Date Compass 让 Obsidian 用户能够用自然语言直接输入日期短语，并将其自动转换为指向对应日期笔记的链接。它支持英语和西班牙语，能识别如“last wed”或“every mon for 4 weeks”等复杂表达，生成具体的日期链接或一系列周期性链接。此外，它统一接管了每日、每周、每月、每季度和每年笔记的设置，确保所有功能对“2026-W48”这类时间标识的理解保持一致，取代了 Periodic Notes 插件的部分功能。

想象你在写周计划时，只需输入 `@every wed for 4 weeks`，插件就会自动生成接下来四个周三的笔记链接，方便你快速回顾或规划。或者在记录项目进度时，输入 `today to fri` 即可生成从当天到周五的所有日期链接，无需手动计算或逐个创建笔记。这种即时转换极大提升了笔记间的关联性，让时间维度的组织变得直观且高效。

与同类插件相比，Date Compass 的核心优势在于其强大的序列和范围解析能力。它不仅能处理简单的相对日期，还能理解“every other wed for 3 months”这样的交替周期，或“W48 to W50”这样的周数范围。当输入的词在英语和西班牙语中有歧义时（如 `mar`），插件会列出所有可能含义供用户选择，绝不随意猜测。这种精确性和多语言支持，使其在处理复杂时间序列时更加可靠。

需要注意的是，该插件目前未通过 Obsidian 官方的人工审核。它主要服务于需要频繁创建和链接日期笔记的用户，如果你仅使用简单的每日笔记功能，可能不需要如此复杂的解析引擎。此外，对于超过 366 天的日期范围，插件会拒绝生成链接，因此不适合用于生成极长周期的自动链接。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


