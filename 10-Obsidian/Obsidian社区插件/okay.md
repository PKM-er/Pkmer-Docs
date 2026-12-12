---
uid: 1796981875728006
title: "Obsidian 插件：okay"
tags: ["第三方工具集成", "效率工具", "日历与时间", "obsidian插件"]
description: "将 Okay应用中的每日笔记和项目笔记导入到你的仓库中，并在你输入 # 时自动推荐 Okay 标签。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：okay

> [!Note] 插件名片
> - 插件名称：okay
> - 插件作者：recode
> - 插件说明：将 Okay应用中的每日笔记和项目笔记导入到你的仓库中，并在你输入 # 时自动推荐 Okay 标签。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hokujiro/okay-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?okay)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hokujiro/okay-obsidian/master/README.md)



## 概述

okay 插件旨在将 okay 应用中的每日笔记和项目笔记同步至 Obsidian 库中，实现数据的集中管理。它会自动拉取并更新 okay 中的日记和项目文档，使其在 Obsidian 中以标准 Markdown 文件形式呈现。此外，当你在笔记中输入井号时，插件会优先推荐 okay 应用中的标签，方便快速引用已有的分类体系，从而打通两个平台间的内容与标签生态。

典型的使用场景包括日常复盘与项目归档。例如，你可以直接在 Obsidian 中浏览和编辑从 okay 同步来的每日日记，将其作为 Obsidian 的每日笔记使用；或者将 okay 中记录的项目进度文档导入库中，与其他本地笔记建立双向链接。这种同步机制允许你在不打开 okay 应用的情况下，通过 Obsidian 查看过去在 okay 中记录的生活反思或工作进展，保持知识管理的连续性。

与其他单纯的导入插件不同，okay 插件提供的是持续性的单向同步服务。它会在 Obsidian 启动及每隔几分钟自动刷新数据，确保库中的文件始终与 okay 服务器保持一致。值得注意的是，该插件的界面完全采用西班牙语，这与 okay 应用本身的语言设定保持一致。同时，它支持将 Obsidian 库中最高频使用的 15 个标签反向同步回 okay 账户，实现了标签体系的双向互补，这在同类插件中较为少见。

使用前需注意，该插件需要拥有 okay 账户并登录才能工作。`okay/` 文件夹由插件独占管理，任何在该文件夹内的手动编辑都会在下次同步时被覆盖，因此请勿直接修改同步生成的文件。此外，由于数据流向是单向的（okay 写入，Obsidian 读取），如果你希望直接在 Obsidian 中创建新的 okay 日记或项目，此插件无法满足需求。它更适合那些希望以 okay 为主要记录入口，并希望在 Obsidian 中进行统一查阅和关联的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


