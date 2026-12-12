---
uid: 1796981852042005
title: "Obsidian 插件：Feierabend"
tags: ["任务管理", "文件管理", "自动化与AI", "效率工具", "obsidian插件"]
description: "一键或定时自动将已完成的任务移至归档笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Feierabend

> [!Note] 插件名片
> - 插件名称：Feierabend
> - 插件作者：jimpeterle
> - 插件说明：一键或定时自动将已完成的任务移至归档笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['任务管理', '文件管理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jimpeterle/Feierabend)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?feierabend)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jimpeterle/Feierabend/master/README.md)



## 概述

Feierabend 旨在解决每日待办事项堆积的问题，核心功能是将已完成的勾选任务从主待办笔记中移至归档笔记。它支持通过侧边栏按钮或命令面板一键执行，也可设定固定时间自动运行。次日打开笔记时，你只需关注尚未完成的任务，保持列表清爽，避免被历史已完成项干扰。

典型场景适用于每日工作复盘。例如，下班前点击图标，所有标记为完成的“回复工单”或“更新配置”会被移至归档，并自动附上完成日期。若启用自动归档，设定在 17:00 执行，即使当时 Obsidian 处于关闭状态，下次启动时也会自动补全当天的归档操作，确保记录不遗漏。

相比其他任务管理插件，Feierabend 的特色在于对子任务的处理逻辑：当父任务完成时，其下方的缩进子项会一并归档，保持结构完整。此外，归档后的任务会保留删除线样式，并追加醒目的完成日期标记，既保持了视觉整洁，又方便日后追溯具体完成时间，无需额外插件辅助。

使用前需注意，该插件仅识别标准的 `- [x]` 格式任务，其他标记方式无效。若你在多台设备间使用 Obsidian Sync，务必只在其中一台设备上启用自动归档功能，以防止多端同时写入导致文件冲突。它不适合需要复杂项目管理、甘特图或跨笔记依赖追踪的用户，仅专注于单一待办列表的清理与归档。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


