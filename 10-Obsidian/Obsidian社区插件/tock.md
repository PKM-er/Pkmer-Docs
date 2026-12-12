---
uid: 1796981890279000
title: "Obsidian 插件：Tock"
tags: ["日历与时间", "第三方工具集成", "效率工具", "obsidian插件"]
description: "用 tock 命令行时间追踪器，从你的笔记里追踪时间。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tock

> [!Note] 插件名片
> - 插件名称：Tock
> - 插件作者：kriuchkov
> - 插件说明：用 tock 命令行时间追踪器，从你的笔记里追踪时间。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['日历与时间', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kriuchkov/tock-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tock)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kriuchkov/tock-obsidian/master/README.md)



## 概述

Tock 插件旨在解决在 Obsidian 中记录时间需要频繁切换窗口的问题。它直接调用系统已安装的 tock 命令行工具，让你无需离开笔记界面即可启动、停止或查看时间活动。核心功能包括可视化的周/日日历、侧边栏实时状态、任务行内的时间追踪，以及嵌入笔记中的动态代码块，所有数据均与你的 tock 后端实时同步。

典型场景如：在每日笔记中，点击任务前的播放按钮即可开始计时，任务旁会实时显示耗时；或者在周报笔记中插入 `tock report --week` 代码块，自动生成包含项目汇总和每日时间线的统计报表。此外，你可以直接在日历视图中查看过去一周的时间分配，并点击具体活动块查看详细信息。

相比其他纯笔记类计时插件，Tock 的最大特色是它不存储独立数据，而是作为 tock 的图形前端。这意味着你在 Obsidian 中的操作会同步到终端、菜单栏应用或 MCP 服务器，反之亦然。它支持通过文件监听自动刷新数据，确保状态始终最新，且代码块内容只读，不会意外修改你的时间日志。

使用前请注意，该插件仅支持桌面端，且必须预先安装并配置好 tock 2.x 命令行工具。它不适合那些希望完全独立于外部工具、仅依赖 Obsidian 内部数据库记录时间的用户，也不适合移动端用户。如果未正确配置 tock 路径或缺少特定功能支持，部分高级特性（如文件监听或提醒通知）可能无法正常工作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


