---
uid: 1796981876129006
title: "Obsidian 插件：OpenProject Sync"
tags: ["第三方工具集成", "任务管理", "效率工具", "obsidian插件"]
description: "将 OpenProject 的工作包、属性以及 Markdown 描述同步到你的仓库中。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OpenProject Sync

> [!Note] 插件名片
> - 插件名称：OpenProject Sync
> - 插件作者：IzzDarki
> - 插件说明：将 OpenProject 的工作包、属性以及 Markdown 描述同步到你的仓库中。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '任务管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/izzdarki/obsidian-openproject-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?openproject-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/izzdarki/obsidian-openproject-sync/master/README.md)



## 概述

OpenProject Sync 将 OpenProject 中的工作包同步为 Obsidian 笔记，实现项目管理数据与个人知识库的联动。它通过 API 读取工作包的属性、状态及 Markdown 描述，自动在 Vault 中创建或更新对应笔记。核心功能在于单向同步机制，确保 OpenProject 作为唯一数据源，Obsidian 仅作为只读视图，避免双向编辑导致的数据冲突。

典型场景适用于需要结合外部项目管理工具与本地笔记的用户。例如，你可以设置过滤器，将“分配给我的”或“已逾期”的工作包同步到特定文件夹，方便在 Obsidian 中快速查看待办事项。另一个例子是同步特定项目的任务详情，利用映射规则将 OpenProject 的截止日期、负责人等字段转化为 Obsidian 属性，便于后续通过 Dataview 等插件进行二次统计或可视化。

该插件的特色在于高度灵活的过滤与映射能力。过滤器支持组合多种条件，如项目、指派人、日期阶段及自定义 JSON 逻辑，满足不同维度的数据筛选需求。映射规则允许用户自定义 OpenProject 字段到 Obsidian 属性的转换方式，包括直接复制、值映射、布尔判断及时间格式标准化。此外，插件通过 OpenProject ID 而非文件名识别笔记，允许用户自由重命名笔记而不破坏同步链接，且不会覆盖或删除非同步来源的笔记。

使用前需注意，同步是严格单向的，在 Obsidian 中修改笔记内容不会反向更新 OpenProject。你需要拥有 OpenProject 账户及有效的 API Token，且插件仅连接你配置的实例，不发送任何笔记内容或遥测数据。它不适合需要双向同步、在 Obsidian 中直接编辑并回写 OpenProject 的场景，也不适用于没有 OpenProject 实例或无法获取 API 权限的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


