---
uid: 1796981853042002
title: "Obsidian 插件：GameDeck"
tags: ["效率工具", "搜索与排序", "第三方工具集成", "文件管理", "obsidian插件"]
description: "本地游戏库与游玩日志。支持搜索 Steam、PlayStation、Nintendo、Xbox、Epic 和 GOG，记录游玩时长，并保留普通的 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GameDeck

> [!Note] 插件名片
> - 插件名称：GameDeck
> - 插件作者：fjordor-dev
> - 插件说明：本地游戏库与游玩日志。支持搜索 Steam、PlayStation、Nintendo、Xbox、Epic 和 GOG，记录游玩时长，并保留普通的 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '搜索与排序', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fjordor-dev/gamedeck)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gamedeck)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fjordor-dev/gamedeck/master/README.md)



## 概述

GameDeck 是一款专为 Obsidian 打造的本地化游戏库与游玩日志插件，旨在解决玩家分散记录游戏进度、时长及心得的痛点。它允许你在笔记库中构建可视化的游戏收藏，支持浏览封面网格或紧凑列表，并记录每次游玩的时长与备注。核心功能涵盖多平台游戏搜索、游玩会话日志、年度通关目标追踪以及总时长统计，让你将普通 Markdown 笔记转化为结构化的个人游戏档案，实现数据完全本地化存储。

典型场景包括整理你的 Steam 或 PlayStation 收藏。例如，你可以直接在“Find Game”标签页搜索某款新发售的游戏，预览其封面、平台及商店链接，确认后一键生成带有 YAML 前置元数据的笔记。随后，每次游玩结束后，在详情面板记录本次时长和简短心得，插件会自动累加总时长，并可选择将关键条目同步到你的每日笔记中，方便回顾当天的游戏活动。

相比其他通用笔记插件，GameDeck 的特色在于无需 API Key 即可搜索 Steam、PlayStation、Nintendo、Xbox、Epic 和 GOG 六大平台，且支持 100% 离线手动添加游戏。它内置轻量级封面压缩技术，自动将封面图压缩至 50KB 以下以节省空间，并提供“一键获取缺失封面”功能。此外，它还集成了 Steam游玩时长同步、快速链接（如 ProtonDB、HowLongToBeat）以及可折叠的 Obsidian 调用块模板，兼顾了数据管理与深度笔记需求。

使用前需注意，虽然插件支持离线使用，但在线搜索、封面下载及 Steam 同步功能需要网络连接。若你仅希望记录纯文本游戏评论，不涉及时长统计或封面管理，该插件可能显得功能冗余。此外，Steam 时长同步需自行配置 SteamID64 和免费的 Web API Key。对于追求极致隐私、完全断网环境且不需要封面视觉展示的用户，直接使用原生 Markdown 列表可能更为轻量。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


