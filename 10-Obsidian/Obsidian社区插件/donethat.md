---
uid: 1796981850756000
title: "Obsidian 插件：DoneThat"
tags: ["效率工具", "任务管理", "日历与时间", "obsidian插件"]
description: "将 DoneThat 记录的工作添加到你的每日笔记中：按项目和任务统计的时间。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：DoneThat

> [!Note] 插件名片
> - 插件名称：DoneThat
> - 插件作者：DoneThat
> - 插件说明：将 DoneThat 记录的工作添加到你的每日笔记中：按项目和任务统计的时间。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['效率工具', '任务管理', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/donethatai/donethat-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?donethat)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/donethatai/donethat-obsidian/master/README.md)



## 概述

DoneThat 是一款专为 Obsidian 设计的插件，旨在将外部时间追踪工具 DoneThat 中记录的工作数据同步至你的每日笔记。它会自动汇总当天在 DoneThat 中记录的总工时，并详细列出每个项目及具体任务所消耗的时间。通过这种机制，你的每日笔记不再仅仅是待办事项列表，而是真实反映你当日实际工作分布的日志，让时间投入一目了然。

典型的使用场景是当你结束一天的工作，或需要回顾过去某天的时间分配时。例如，你可以运行命令将当天的数据写入当前打开的笔记，查看自己在“网站开发”项目上花费了四小时，而在“客户支持”上花费了两小时半。这种结构化的数据展示，能帮助你清晰复盘时间去向，识别时间黑洞，从而优化后续的工作安排。

相比其他仅做简单链接或手动记录的插件，DoneThat 的核心特色在于其非侵入式的更新机制。它通过特定的标记块来管理内容，每次更新仅替换标记之间的数据，绝不会干扰你笔记中的其他文字。此外，它支持自动同步功能，在 Obsidian 打开期间，每隔 30 分钟（可配置）自动刷新当天笔记的数据，确保你看到的工时记录始终是最新的，无需频繁手动操作。

使用前需注意，该插件强依赖于 DoneThat 服务，你需要拥有 DoneThat 账户，且 API 访问权限属于其付费核心计划及以上版本，免费用户无法使用。此外，它仅同步 DoneThat 中的数据，如果你使用其他时间追踪工具，此插件不适用。若你不需要将时间数据自动整合进笔记，或不愿为 API 权限付费，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


