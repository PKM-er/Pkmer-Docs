---
uid: 1796981849183000
title: "Obsidian 插件：Date Suggest"
tags: ["日历与时间", "编辑工具", "效率工具", "obsidian插件"]
description: "通过 @ 触发符快速插入日期。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Date Suggest

> [!Note] 插件名片
> - 插件名称：Date Suggest
> - 插件作者：JP
> - 插件说明：通过 @ 触发符快速插入日期。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jd-paul/obsidian-date-suggest)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?date-suggest)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jd-paul/obsidian-date-suggest/master/README.md)



## 概述

Date Suggest 旨在解决在笔记中手动输入日期繁琐且易出错的问题。其核心功能是通过输入 `@` 触发符，快速唤起日期建议菜单，支持一键插入今天、明天或昨天的日期，也可通过可视化日历弹窗选择任意特定日期，极大简化了日期录入流程。

典型使用场景包括日常日志记录与任务规划。例如，在撰写日记时，只需输入 `@` 并选择“Today”，即可自动填入当前日期；在制定计划时，若启用了自然语言功能，输入 `@next monday` 能直接计算出下周一的具体日期并插入，无需手动推算日历。

相比同类插件，Date Suggest 的特色在于其灵活性与智能触发机制。它支持自定义 Moment.js 格式字符串，允许用户决定日期的显示样式；同时具备智能触发逻辑，仅在空白后或行首激活，避免误触。此外，它支持将日期包裹为 Obsidian 双链链接，并可保留别名，方便后续通过链接跳转或检索。

使用前需注意，该插件依赖 Moment.js 进行日期格式化，若需自然语言解析（如“3天后”）需手动开启相应设置。它主要服务于快速插入单一日期或时间戳的需求，不适合需要复杂日期范围计算、周期性事件提醒或高级日历视图管理的场景。若你的工作流侧重于时间块管理或甘特图展示，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


