---
uid: 1796981844342005
title: "Obsidian 插件：Anniversary Reminder"
tags: ["日历与时间", "效率工具", "obsidian插件"]
description: "提醒你仓库里记录的纪念日。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Anniversary Reminder

> [!Note] 插件名片
> - 插件名称：Anniversary Reminder
> - 插件作者：conchoidal
> - 插件说明：提醒你仓库里记录的纪念日。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/grindylow/obsidian-anniversaries)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?anniversary-reminder)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/grindylow/obsidian-anniversaries/master/README.md)



## 概述

Anniversary Reminder 是一款轻量级插件，旨在解决 Obsidian 中纪念日记录繁琐且难以集中查看的问题。它通过扫描笔记的 YAML frontmatter 字段，自动提取并汇总所有纪念日条目，生成按月份和日期排序的列表。用户只需在笔记头部添加 `anniversary` 属性即可录入数据，支持使用 `????` 等占位符表示未知年份，无需像任务管理插件那样强制填写完整日期或手动勾选生成未来实例。

典型场景包括管理家庭重要日期或历史事件回顾。例如，你可以在“结婚纪念日”笔记的 frontmatter 中写入 `anniversary-wedding: "1835-07-08"`，插件会自动识别分类并显示“Wedding”标签；若需查看近期安排，可在代码块中加入 `happens before in two weeks` 指令，快速筛选出未来两周内即将发生的纪念日，方便提前规划。

相比 Tasks 或 Data 插件，该插件无需编写复杂的查询代码，也避免了任务插件对完整日期的硬性依赖，操作更为直观。其特色在于支持基于 Tasks 语法的灵活时间过滤，允许用户自定义参考日期（如 `today 2001-01-01`）来模拟不同时间点的视图，并自动计算已知年份的纪念日距今多少年，使历史回顾更加直观。

需要注意的是，该插件仅支持公历，且仅读取 frontmatter 中的数据，不支持解析笔记正文中的纪念日内容，这是为了性能考虑的设计决策。因此，如果你习惯在正文中随意记录日期，或需要处理农历、希伯来历等非公历系统，此插件可能无法满足需求。此外，它不提供通知推送功能，仅作为静态列表展示，适合偏好手动查阅的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


