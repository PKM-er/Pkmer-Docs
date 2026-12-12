---
uid: 1796981875822003
title: "Obsidian 插件：OmniFocus Bridge"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将 OmniFocus 4 Pro 的项目和任务同步到你的仓库，并支持将修改写回。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OmniFocus Bridge

> [!Note] 插件名片
> - 插件名称：OmniFocus Bridge
> - 插件作者：Christian Reinhardt
> - 插件说明：将 OmniFocus 4 Pro 的项目和任务同步到你的仓库，并支持将修改写回。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xyndox/omnifocus-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?omnifocus-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xyndox/omnifocus-sync/master/README.md)



## 概述

OmniFocus Bridge 旨在解决任务管理工具与笔记软件之间数据割裂的问题，实现 OmniFocus 4 Pro 与 Obsidian 库的双向同步。它将 OmniFocus 中的项目、任务和标签镜像为 Markdown 文件，同时支持在 Obsidian 中直接完成任务、切换标记或设置日期，并将这些变更写回 OmniFocus。此外，它提供侧边栏视图和仪表盘，让用户无需切换应用即可概览今日待办、收件箱及项目进度，保持工作流的连贯性。

典型场景包括在撰写日记或项目笔记时，通过代码块嵌入实时任务列表，例如插入 `due-today` 视图以查看当日截止事项，或在光标处插入每日任务摘要。另一个场景是利用“快速添加”功能，在 Obsidian 中直接创建新任务并自动关联到当前文件对应的项目，无需打开 OmniFocus 应用。这种集成让笔记内容与实际执行的任务紧密关联，便于回顾和规划。

相比同类插件，其特色在于深度的双向交互与灵活的视图定制。不仅支持自动同步和增量更新，还允许通过 `omnifocus` 代码块在任意笔记中渲染过滤后的任务列表，支持列表或表格格式。生成的 Markdown 文件包含兼容 Dataview 的 frontmatter 和 Emoji 元数据，增强了数据查询能力。此外，隐私保护到位，所有数据仅在本机通过 macOS 自动化接口传输，无网络访问或遥测。

使用前需确保在 macOS 系统上运行，且必须安装 OmniFocus 4 Pro 版本，因为免费版不支持所需的 JavaScript 自动化接口。该插件仅适用于 macOS 桌面端，Windows、Linux 及移动端用户无法使用。如果你不需要将任务数据写入 Obsidian，或希望使用其他任务管理工具，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


