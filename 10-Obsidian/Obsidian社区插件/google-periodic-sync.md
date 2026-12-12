---
uid: 1796981853800000
title: "Obsidian 插件：Google Periodic Sync"
tags: ["日历与时间", "任务管理", "第三方工具集成", "obsidian插件"]
description: "在周期笔记中渲染 Google 日历，并与 Google 任务同步 Tasks 插件的行。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Google Periodic Sync

> [!Note] 插件名片
> - 插件名称：Google Periodic Sync
> - 插件作者：Peiheng Lu
> - 插件说明：在周期笔记中渲染 Google 日历，并与 Google 任务同步 Tasks 插件的行。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['日历与时间', '任务管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/peihenglu/obsidian-google-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?google-periodic-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/peihenglu/obsidian-google-sync/master/README.md)



## 概述

Google Periodic Sync 将 Google 日历事件直接渲染到 Obsidian 笔记中，并实现 Obsidian Tasks 插件与 Google Tasks 的双向同步。它通过代码块展示指定日期或周次的日程，同时自动筛选并同步符合特定规则的任务，让本地笔记与云端数据保持一致，无需手动复制粘贴。

典型场景包括：在每日笔记中插入代码块，自动显示当天的会议和日程，方便规划时间；或者将标记为高优先级的任务同步到 Google Tasks，在手机或网页端查看时，勾选完成状态会自动同步回 Obsidian，确保多端任务状态统一。

相比其他同类插件，它支持双向同步且能保留 Tasks 插件的复杂语法，如重复任务和截止日期。此外，它允许用户自定义同步规则，例如仅同步特定标签或今日到期的任务，并支持在 iPad 和桌面端运行，适合需要跨设备管理日程和任务的用户。

使用前需注意，该插件仍处于活跃开发阶段，行为可能随版本更新变化。你需要自行在 Google Cloud 控制台创建 OAuth 客户端并配置密钥，且必须安装 Tasks 插件才能启用任务同步。如果你只需要单向查看日历，或不想处理复杂的 OAuth 配置，此插件可能过于繁琐；另外，若你已有其他同步 Google 任务的插件，需先禁用旧插件以避免数据冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


