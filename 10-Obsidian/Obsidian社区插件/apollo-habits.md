---
uid: 1796981844459000
title: "Obsidian 插件：Apollo Habits"
tags: ["任务管理", "图表与可视化", "自动化与AI", "效率工具", "日历与时间", "obsidian插件"]
description: "一个宁静的习惯页面，包含连续记录、图表、照片和留言，还可选配一个由 Claude Code、Codex 或本地模型驱动的 AI 教练。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Apollo Habits

> [!Note] 插件名片
> - 插件名称：Apollo Habits
> - 插件作者：Alex
> - 插件说明：一个宁静的习惯页面，包含连续记录、图表、照片和留言，还可选配一个由 Claude Code、Codex 或本地模型驱动的 AI 教练。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '图表与可视化', '自动化与AI', '效率工具', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wazzomc/apollo-habits)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?apollo-habits)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wazzomc/apollo-habits/master/README.md)



## 概述

Apollo Habits 旨在提供极简且平静的习惯追踪体验，将记录、统计与回顾整合在单一页面中。核心功能包括点击式打卡、日期选择器、连续天数（Streaks）统计、周视图网格以及 26 周热力图。对于量化习惯（如 1-100 分的睡眠评分），它支持折线图展示及 7 日均值计算，让你能直观地看到长期趋势，而非仅仅关注每日是否完成。

典型场景如追踪“每日冥想”或“阅读页数”。你可以为最重要的习惯标记星标，完成所有星标项即视为达成“最低标准日”，从而保护你的连续记录不因偶尔遗漏次要习惯而中断。若某日未达标，插件会发出“不要连续错过两天”的温和提醒。此外，你可以在任意笔记中嵌入代码块，快速查看当前状态、今日待办及本周概览，实现习惯数据与日常笔记的无缝融合。

相比同类插件，其特色在于可选的 AI 教练功能。该功能可基于 Claude Code、Codex 或本地模型（如 Ollama/LM Studio）运行，每早晨读取你过去几周的习惯数据及可选的每日笔记，生成个性化建议或回答“如何回到正轨”等问题。数据隐私是其另一亮点：所有习惯数据存储在库内的普通 Markdown 笔记中，兼容 Obsidian Sync、iCloud 或 Git 同步，且卸载插件后数据依然保留，无需担心数据丢失。

使用前需注意，AI 教练功能仅在桌面端可用，移动端仅支持基础记录与查看。若选择云端 AI（Claude/Codex），需自行安装相应 CLI 工具并登录账户，数据将发送至对应服务商；若极度重视隐私，建议配置本地模型，确保数据不出内网。该插件不适合需要复杂自动化规则、多用户协作或依赖云端 API 实时同步高级分析功能的用户，它更侧重于个人化的轻量级自我管理与反思。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


