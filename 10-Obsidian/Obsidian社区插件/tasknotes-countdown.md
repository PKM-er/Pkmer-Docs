---
uid: 1796981887675000
title: "Obsidian 插件：TaskNotes Countdown"
tags: ["任务管理", "日历与时间", "效率工具", "obsidian插件"]
description: "倒计时追踪 TaskNotes 的截止日期，看看还来不来得及：还剩几步、需要保持什么节奏、什么时候该动手、在等谁。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TaskNotes Countdown

> [!Note] 插件名片
> - 插件名称：TaskNotes Countdown
> - 插件作者：rexxall
> - 插件说明：倒计时追踪 TaskNotes 的截止日期，看看还来不来得及：还剩几步、需要保持什么节奏、什么时候该动手、在等谁。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rexxall/tasknotes-countdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tasknotes-countdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rexxall/tasknotes-countdown/master/README.md)



## 概述

TaskNotes Countdown 专为解决多任务并行时的时间焦虑而设计，它基于 TaskNotes 插件的任务数据，实时计算距离最近截止日期的剩余天数、已消耗的时间比例以及每日所需投入的精力。该插件的核心在于将抽象的截止日期转化为具体的行动指南，通过展示剩余步骤数、所需节奏以及建议的开始时间，帮助用户直观判断当前进度是否可控，从而在任务逾期前做出调整。

假设你同时准备东京大学研究生申请和期末考，插件会在侧边栏或状态栏中列出所有待办事项，并明确标出今天最优先处理的任务。例如，它可能会提示“还有 4 天截止，已消耗 88% 的时间，需每天投入 1.5 小时”，若发现某项工作因时间不足无法按时完成，它会直接显示缺口小时数。此外，对于等待房东回复等外部依赖项，插件会单独列出“Chase”列表，显示已等待天数，提醒用户何时需要跟进。

与仅显示倒计时的普通插件不同，TaskNotes Countdown 具备全局视角，能识别出单个任务看似正常但整体负荷超载的情况。它严格遵循只读原则，绝不修改任何任务数据，所有计算均基于用户设定的时间估算实时生成。此外，它还支持将倒计时卡片渲染为图片以便分享，并允许通过 AI 代理调用相关命令，适合习惯使用自动化工作流的用户。

使用前需确保已安装 TaskNotes 4 及以上版本，并启用 Obsidian 核心的 Bases 插件。若任务未设置时间估算，插件虽能显示步骤和倒计时，但无法计算具体的每日节奏和开始日期。因此，它不适合用于没有明确时间规划或仅需简单提醒的场景，也不支持修改任务状态，仅作为辅助决策的可视化工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


