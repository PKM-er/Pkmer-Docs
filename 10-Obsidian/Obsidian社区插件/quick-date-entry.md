---
uid: 1796981879917003
title: "Obsidian 插件：Quick Date Entry"
tags: ["日历与时间", "编辑工具", "快捷键", "效率工具", "obsidian插件"]
description: "在编辑笔记时，通过快捷方式或键盘友好的日历快速插入日期。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Quick Date Entry

> [!Note] 插件名片
> - 插件名称：Quick Date Entry
> - 插件作者：leoray
> - 插件说明：在编辑笔记时，通过快捷方式或键盘友好的日历快速插入日期。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '编辑工具', '快捷键', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/leoray1990/obsidian-quick-date-entry)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?quick-date-entry)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/leoray1990/obsidian-quick-date-entry/master/README.md)



## 概述

Quick Date Entry 旨在解决在 Markdown 编辑器中手动输入日期繁琐且易出错的问题。它允许用户在笔记编辑状态下，通过输入特定触发字符（默认为 `@`）直接唤出日历或常用日期列表。用户无需离开编辑器，即可通过键盘方向键、字母快捷键或鼠标选择日期，系统会实时预览即将插入的文本格式，确认后自动替换触发字符，极大提升了记录时间信息的效率。

典型场景如撰写日记或项目日志时，快速插入“今天”、“昨天”或“下周一”等相对日期；或者在制定计划时，需要插入“下个月最后一天”或“两周后的周五”等复杂计算日期。例如，你可以直接输入 `@` 并选择预设的“下个月最后一天”，插件会自动计算并插入 `2023-10-31`（假设当前为2023年9月），无需手动计算或查询日历。

相比同类插件，其核心特色在于强大的自定义能力与纯键盘操作体验。它支持使用 Moment.js 公式定义复杂的日期逻辑，如 `moment().add(1, "quarter").startOf("quarter").add(14, "days")` 来插入下季度第15天。此外，用户可自由拖拽排序常用日期，并自定义多种日期格式（如 `YYYY年M月D日`），界面支持中英文切换，且完全离线运行，设置保存在本地库中。

使用前请注意，该插件主要服务于需要频繁插入结构化日期的用户。如果你仅偶尔记录日期，或习惯使用系统原生日期选择器，此插件可能显得冗余。此外，高级公式功能依赖对 Moment.js 语法的了解，配置不当可能导致计算结果不符合预期。插件未提供自动同步云端日期的功能，所有操作均基于本地时间，不适合需要跨时区自动转换或与其他日历应用深度集成的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


