---
uid: 1796981877280000
title: "Obsidian 插件：Personal Google Tasks"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在右侧边栏查看即将到期的 Google 任务。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Personal Google Tasks

> [!Note] 插件名片
> - 插件名称：Personal Google Tasks
> - 插件作者：thanhpp
> - 插件说明：在右侧边栏查看即将到期的 Google 任务。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/thanhpp/obsidian-tasks)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?personal-google-tasks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/thanhpp/obsidian-tasks/master/README.md)



## 概述

Personal Google Tasks 是一款专为桌面端设计的 Obsidian 插件，旨在将 Google 任务列表直接集成到右侧边栏中。它按本地日历的截止日期对任务进行分组展示，支持在“今天”与“未来七天”两种视图间切换，并可独立选择是否显示昨天未完成的条目。任务按列表和标题排序，已完成的任务会保留在列表中，用户可通过再次勾选复选框来撤销完成状态，从而方便地管理日常待办事项。

典型的使用场景包括每日晨间规划与短期任务追踪。例如，你可以开启“今天”视图，快速浏览当日必须处理的事项，并在 Obsidian 笔记旁直接勾选完成；或者在周五查看“未来七天”视图，预览下周的工作安排。若开启“显示昨天”选项，还能回顾前一天遗留的任务，确保没有遗漏任何截止日期的工作，实现笔记与任务管理的无缝衔接。

相比其他仅能读取或同步任务的插件，该插件提供了更精细的时间范围控制与状态管理。它每五分钟自动刷新一次数据，保持信息实时性，但不会将任务标题写入笔记文件，仅作为侧边栏文本展示。此外，它明确过滤掉已清除、已删除、无日期以及严重逾期的任务，确保侧边栏界面整洁，只呈现真正需要关注的当前及近期任务，避免信息过载。

使用前需注意，该插件仅支持桌面端，且配置 Google OAuth 流程较为复杂，可能需要手动创建客户端 ID 或依赖内置公共客户端。它不适合需要移动端同步、希望将任务内容直接写入笔记正文，或对凭据存储有极高自动化要求的用户。鉴于其涉及敏感凭据存储，用户需自行选择内存、Linux 密钥环或 SSH 密钥文件等安全模式，并理解断开连接不会自动撤销 Google 授权，需手动在 Google 账户中操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


