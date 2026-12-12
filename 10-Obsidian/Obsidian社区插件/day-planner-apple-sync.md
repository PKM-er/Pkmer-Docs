---
uid: 1796981849280000
title: "Obsidian 插件：Day Planner Apple Sync"
tags: ["日历与时间", "任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "预览并选择性同步 Day Planner 日程到 macOS 上的 Apple提醒事项和日历。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Day Planner Apple Sync

> [!Note] 插件名片
> - 插件名称：Day Planner Apple Sync
> - 插件作者：YC Wang
> - 插件说明：预览并选择性同步 Day Planner 日程到 macOS 上的 Apple提醒事项和日历。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuchenwang-leslie/ObsidianPlannerForApple)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?day-planner-apple-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuchenwang-leslie/ObsidianPlannerForApple/master/README.md)



## 概述

Day Planner Apple Sync 允许将 Obsidian 中的日程安排选择性同步至 macOS 的提醒事项和日历。它解决了在 Mac 上规划、在 iPhone 上查看的需求，无需同步整个 Vault。核心功能包括预览待同步条目、逐条选择操作（如添加、跳过或更新），并支持自定义时间范围与时区，实现从笔记到苹果生态的精准迁移。

典型场景如：你在 Obsidian 中用 Day Planner 插件记录了本周的会议和阅读计划，希望这些任务出现在 iPhone 的提醒事项中以便随时查看。另一个例子是，你调整了某项日程的时间，通过“更新现有”选项同步修改，确保苹果端数据与笔记保持一致，而无需手动重新输入。

相比其他同步工具，该插件强调“选择性同步”与“预览机制”，允许用户逐条确认操作，避免误覆盖或重复创建。它支持保留苹果端修改（选择 Skip）或强制更新（Update existing），并提供冲突处理选项。此外，插件不自动执行同步，所有操作需用户主动触发，增强了数据控制力。

使用前需注意：仅支持 Apple Silicon 的 macOS 14+ 系统，且需手动安装一次 helper 组件。该插件为单向同步（Obsidian → 苹果），不会因删除笔记而自动删除苹果端条目。不适合需要双向同步、跨平台（如 Windows/Linux）或完全自动化定时同步的用户。若你依赖手机编辑后回传至笔记，此插件无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


