---
uid: 1796981886293007
title: "Obsidian 插件：Spicy Side Quests"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将待办笔记与《魔兽世界：永恒》的“Spicy Side Quests”插件同步。在这里添加支线任务，在游戏里直接勾选完成。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Spicy Side Quests

> [!Note] 插件名片
> - 插件名称：Spicy Side Quests
> - 插件作者：zednx
> - 插件说明：将待办笔记与《魔兽世界：永恒》的“Spicy Side Quests”插件同步。在这里添加支线任务，在游戏里直接勾选完成。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zednx/spicy-side-quests-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?spicy-side-quests)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zednx/spicy-side-quests-obsidian/master/README.md)



## 概述

Spicy Side Quests 插件旨在解决《魔兽世界：永恒》玩家在游戏外管理任务清单的痛点。它允许你在 Obsidian 笔记中直接添加和编辑“Spicy Side Quests”插件的侧边任务列表，并将这些更改同步到游戏内。核心功能是实现笔记与游戏内任务列表的双向同步，让你在熟悉的 Markdown 环境中规划任务，同时保持游戏内列表的实时更新，无需手动复制粘贴。

想象一下，你在周末整理下周的游戏计划，直接在 Obsidian 中列出想做的侧边任务，比如“收集10 个龙鳞”或“完成特定副本的隐藏成就”。当你进入游戏时，这些任务会自动出现在游戏内的 Spicy Side Quests 插件列表中；反之，如果你在游戏内勾选了某个任务完成，回到 Obsidian 后，笔记中对应的待办事项也会自动标记为已完成。这种工作流特别适合喜欢用笔记软件做长期游戏规划的玩家。

与普通的待办清单插件不同，该插件专注于与特定游戏插件的深度集成，且完全离线运行。它不访问网络，不收集任何遥测数据，也不依赖云端账户，所有同步仅通过本地文件读写实现。此外，插件只修改你指定笔记中的待办行，不会干扰其他内容，确保了数据的安全性和隐私性，适合对数据隐私敏感的用户。

需要注意的是，该插件仅支持桌面端 Obsidian，移动端用户无法使用。它要求你必须在电脑上安装并配置好《魔兽世界》及 Spicy Side Quests 游戏插件，且需要在插件设置中正确指向游戏目录。如果你不玩《魔兽世界：永恒》，或者不需要在游戏内外同步任务列表，这个插件对你没有意义。此外，由于它直接读取和写入游戏文件夹中的特定 Lua 文件，请确保游戏文件路径正确，以避免同步失败。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


