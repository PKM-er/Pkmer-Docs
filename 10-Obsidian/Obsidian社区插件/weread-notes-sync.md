---
uid: 1796981896105001
title: "Obsidian 插件：WeRead Dashboard"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "浏览微信读书的阅读数据，并将个人高亮和笔记同步为 Markdown 格式。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WeRead Dashboard

> [!Note] 插件名片
> - 插件名称：WeRead Dashboard
> - 插件作者：Zhanghan
> - 插件说明：浏览微信读书的阅读数据，并将个人高亮和笔记同步为 Markdown 格式。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/qingeneral/obsidian-weread-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?weread-notes-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/qingeneral/obsidian-weread-notes/master/README.md)



## 概述

WeRead Dashboard 将微信读书的书架、阅读统计及个人笔记引入 Obsidian，核心功能是把云端数据同步为本地 Markdown 文件。它通过官方接口获取你的阅读数据，并在插件面板内提供中文界面，让你直接在 Obsidian 中浏览书籍列表、查看阅读时长统计，以及管理高亮和书评。该插件旨在打通微信读书与个人知识管理库，使分散在移动端的阅读痕迹能够沉淀为可编辑、可检索的本地文档。

典型场景包括定期整理读书笔记和回顾阅读习惯。例如，你可以每周末打开面板，点击“同步全部笔记”，将最近一周的高亮和想法导出到指定文件夹，随后在“我的整理”区域补充自己的思考；或者在“阅读统计”页查看按周或按月划分的阅读日历，直观地评估自己的阅读节奏，并据此调整接下来的书单计划。

相比仅支持单向导入的同类工具，该插件具备增量同步机制，再次同步时只更新标记之间的内容，保留你在文件中手动添加的笔记。此外，面板内置了本地缓存，在网络不佳时仍可展示最近七天的数据，且支持对书架和笔记列表进行多条件筛选与分页浏览，提升了大量书籍管理时的操作效率。

使用前需确保拥有微信读书账号及对应的 Skill API 密钥，并配置到插件设置中。该插件不适合需要离线完全隔离或频繁修改原始 API 返回结构的开发者，也不支持下载附件文件，仅同步文本内容。若你主要依赖微信读书的社交功能或希望直接在 Obsidian 内阅读电子书全文，此插件可能无法满足需求，它更侧重于数据同步与笔记管理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


