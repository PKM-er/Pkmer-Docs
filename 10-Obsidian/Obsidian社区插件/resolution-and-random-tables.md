---
uid: 1796981881793006
title: "Obsidian 插件：Resolution and Random Tables"
tags: ["表格", "任务管理", "效率工具", "obsidian插件"]
description: "在笔记里用随机表掷骰子，问问神谕，或者按等级掷任务，把每次结果直接写进笔记里，就像在行内代码里敲 `pick:loot`、`oracle:+` 或 `task:4` 那样。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Resolution and Random Tables

> [!Note] 插件名片
> - 插件名称：Resolution and Random Tables
> - 插件作者：matalina
> - 插件说明：在笔记里用随机表掷骰子，问问神谕，或者按等级掷任务，把每次结果直接写进笔记里，就像在行内代码里敲 `pick:loot`、`oracle:+` 或 `task:4` 那样。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['表格', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/matalina/obsidian-resolution-random-tables)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?resolution-and-random-tables)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/matalina/obsidian-resolution-random-tables/master/README.md)



## 概述

Resolution and Random Tables 允许你在笔记中通过内联代码直接执行随机判定，涵盖随机表抽取、神谕问答及任务难度检定。它支持 `pick:loot`、`oracle:+` 和 `task:4` 等指令，将原本需要手动查表或掷骰的过程自动化。每次渲染时，指令会立即执行一次并将结果写入笔记，替代原有的代码块，确保笔记最终呈现为纯文本，无需依赖插件即可阅读。

该插件特别适合桌面角色扮演游戏（TRPG）的跑团记录或创意写作。例如，在记录战斗时，你可以直接输入 `task:4` 来判定角色是否成功开锁，插件会自动计算难度等级并给出“成功”或“失败”的结果；或者在探索场景中使用 `oracle:+` 询问“门是否锁着”，根据设定的概率快速获得“是”或“否”的回应，从而保持叙事节奏的连贯性。

其核心特色在于表格即数据，你只需在普通 Markdown 笔记中编写带有标题的表格，插件即可识别并用于抽取。它支持嵌套表格、动态难度调整以及基于成功程度的细分结果（如“大成功”或“大失败”）。此外，所有数据均存储在本地库中，不发起任何网络请求，且支持自定义结果表，允许用户定义从 DC 偏移计算的具体反馈文本，灵活性高于许多仅支持固定骰池的同类插件。

需注意，指令在笔记渲染时即刻生效且不可重滚，因此若模板中包含大量指令，打开模板时会自动执行并覆盖内容，建议将模板存放在不常阅读的位置或用代码块包裹。该插件不适合需要频繁重掷、实时交互或复杂脚本逻辑的场景，仅适用于一次性生成静态结果的记录需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


