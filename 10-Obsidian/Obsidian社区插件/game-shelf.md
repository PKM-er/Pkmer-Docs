---
uid: 1796981853029000
title: "Obsidian 插件：Game Shelf"
tags: ["文件管理", "效率工具", "任务管理", "obsidian插件"]
description: "创建游戏笔记，整理你的待玩清单，并在本地 Markdown 仓库中记录游玩日志。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Game Shelf

> [!Note] 插件名片
> - 插件名称：Game Shelf
> - 插件作者：tetsuya dev jp
> - 插件说明：创建游戏笔记，整理你的待玩清单，并在本地 Markdown 仓库中记录游玩日志。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '效率工具', '任务管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tetsuya-dev-jp/obsidian-game-shelf)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?game-shelf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tetsuya-dev-jp/obsidian-game-shelf/master/README.md)



## 概述

Game Shelf 将游戏发现、本地愿望单管理与个人游玩日志整合进 Obsidian，通过生成标准 Markdown 笔记来记录游戏信息。它利用 Games Never Die 或 IGDB 数据源自动填充封面、评分及平台标签，让你无需依赖外部服务器或额外插件，即可在本地库中筛选、筛选并按状态管理游戏收藏，实现从搜索到归档的一站式流程。

典型场景包括：在决定购买某款游戏前，快速搜索其日文或英文元数据，预览封面与发行日期以确认版本；或在游玩过程中，直接通过插件界面记录带日期的游玩条目与时长，这些日志会自动累加至笔记属性中，方便日后回顾。你甚至可以在笔记中自由添加攻略链接、截图或心得，所有数据均保存在本地文件中，完全离线可用。

相比其他笔记插件，Game Shelf 的核心特色在于其“源数据刷新”机制。当游戏信息更新时，插件会对比源数据与当前笔记，智能识别并保留你手动编辑过的内容、个人评分及日志，避免覆盖自定义修改。此外，它支持高度自定义的文件夹结构、文件名模板及属性名称，且无需 Dataview 等依赖，生成的笔记在禁用插件后依然保持完整可读性。

需要注意的是，使用英文数据源（IGDB）必须自行配置 Twitch 应用凭证，而日文数据源（Games Never Die）则无需额外设置。该插件不适合需要复杂数据可视化、自动跨库同步或依赖特定数据库结构的用户。若你主要追求纯文本记录且不需要自动抓取游戏元数据，或希望完全避免任何 API 密钥配置，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


