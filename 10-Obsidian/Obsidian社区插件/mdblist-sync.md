---
uid: 1796981865093000
title: "Obsidian 插件：MDBList Sync"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "把你的 MDBList 关注列表、片单、观看历史和评分同步到笔记里。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MDBList Sync

> [!Note] 插件名片
> - 插件名称：MDBList Sync
> - 插件作者：nik
> - 插件说明：把你的 MDBList 关注列表、片单、观看历史和评分同步到笔记里。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nikonhub/obsidian-mdblist-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mdblist-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nikonhub/obsidian-mdblist-plugin/master/README.md)



## 概述

MDBList Sync 将你在 MDBList 上维护的观影清单、自定义列表、观看历史及评分数据，同步为 Obsidian 中的 Markdown 笔记。每一部影片或剧集对应一个独立文件，包含标题、年份、类型等元数据，并标记是否已看、具体评分及所属列表。通过这种结构化的属性，你可以利用 Dataview 或 Obsidian Bases 轻松筛选出“想看”、“已看”或特定高分作品，从而将分散的在线记录转化为本地可检索的个人影视库。

想象你刚在 MDBList 上将《奥本海默》加入“科幻经典”列表并打了 9 分，运行同步后，Obsidian 中对应的笔记会自动更新 `lists` 和 `rating` 属性。或者，当你想回顾上个月看过的所有电影时，只需在笔记库中筛选 `watched_at` 在特定日期范围内的文件即可。这种工作流特别适合那些习惯用在线工具管理片单，又希望利用 Obsidian 强大的笔记关联和查询能力来深度整理观影心得的用户。

与仅能导出静态文本的工具不同，该插件支持通过 LiquidJS 模板自定义文件名格式，例如自动将标题转换为小写 slug 或添加年份后缀，以适配不同的文件管理习惯。同步过程是单向且安全的，插件仅从 MDBList 读取数据，不会修改在线内容，且 API密钥通过 Obsidian 的 SecretStorage 本地加密存储，无遥测或数据上传行为。此外，同步会保留你手动添加的笔记正文和自定义属性，确保个人笔记内容不会在更新时被覆盖。

需要注意的是，该插件仅同步电影和剧集的主条目，不包含具体的季和集信息，因此不适合需要精细管理剧集进度的用户。同步是手动触发的，不会自动后台运行，且需要有效的 MDBList API 密钥。如果你不需要将在线片单导入本地进行二次编辑或复杂查询，或者你的主要需求是记录剧集观看进度而非整体影片评价，这款插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


