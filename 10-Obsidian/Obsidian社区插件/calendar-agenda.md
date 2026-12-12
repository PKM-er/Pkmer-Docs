---
uid: 1796981846195002
title: "Obsidian 插件：Calendar Agenda"
tags: ["日历与时间", "第三方工具集成", "效率工具", "obsidian插件"]
description: "嵌入由 Power Desk 日历账户支持的只读每日日程。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Calendar Agenda

> [!Note] 插件名片
> - 插件名称：Calendar Agenda
> - 插件作者：bobthearsonist
> - 插件说明：嵌入由 Power Desk 日历账户支持的只读每日日程。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bobthearsonist/obsidian-calendar-agenda)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?calendar-agenda)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bobthearsonist/obsidian-calendar-agenda/master/README.md)



## 概述

Calendar Agenda 允许你在 Obsidian 笔记中嵌入只读的每日日程视图，直接读取已通过 Power Desk 插件连接好的日历账户。它不处理账号登录或存储凭证，而是利用 Power Desk 的内存数据与缓存，将全天的日程安排以代码块形式展示在任意笔记中。你只需在笔记里插入 `calendar-agenda` 代码块，并指定日期参数（如 `today` 或具体日期），即可实时查看当天的会议、事件及状态指示，无需离开笔记界面即可掌握当日安排。

典型场景包括在每日笔记中嵌入 `date: today`，让当天的日程自动更新，方便晨间规划；或者在文件名以 `YYYYMMDD` 开头的会议记录笔记中，使用默认的 `note` 模式，自动提取文件名中的日期并显示对应日程。例如，你在“20231027-产品评审”笔记中插入该代码块，插件会自动识别日期并展示当天的评审会议、地点及加入链接，让你快速回顾或准备会议内容。

与同类插件相比，Calendar Agenda 的核心特色在于其完全只读的架构，它绝不会创建、编辑或删除任何事件，确保数据安全。它支持按日历来源显示不同颜色的色条和行背景，便于区分不同日历源的事件，同时提供手动刷新功能及直接跳转至 Power Desk 设置的入口。此外，当数据源无法刷新时，它仍能显示缓存的事件，保证基本可用性，并支持根据 Power Desk 设置本地化显示日期和 12/24 小时制时间。

使用前请注意，该插件强依赖 Power Desk 插件，必须确保 Power Desk 已启用且至少连接了一个日历源，否则无法获取数据。它仅适合需要快速查看日程的用户，不适合需要直接在笔记中管理、修改或创建日历事件的场景。如果你希望双向同步日程或进行复杂的事件编辑，此插件无法满足需求，建议结合其他日历管理工具使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


