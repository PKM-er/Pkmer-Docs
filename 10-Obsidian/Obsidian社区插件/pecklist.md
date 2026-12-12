---
uid: 1796981877173003
title: "Obsidian 插件：PeckList"
tags: ["任务管理", "第三方工具集成", "日历与时间", "obsidian插件"]
description: "与你的 PeckList 服务器双向同步带标签的任务行：标题、日期、优先级、标签、重复设置及完成状态。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PeckList

> [!Note] 插件名片
> - 插件名称：PeckList
> - 插件作者：KillSwitch10
> - 插件说明：与你的 PeckList 服务器双向同步带标签的任务行：标题、日期、优先级、标签、重复设置及完成状态。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/killswitchio/pecklist-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pecklist)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/killswitchio/pecklist-obsidian/master/README.md)



## 概述

PeckList 实现了 Obsidian 笔记与自托管 PeckList 服务器之间的双向任务同步。它允许你直接在笔记中使用 Tasks 插件格式编写任务，只要添加 `#pecklist` 标签，任务便会自动同步到 PeckList。同步内容涵盖标题、日期、优先级、标签、重复规则及完成状态，确保你在任何设备上的修改都能实时反映在另一端。

想象一下，你在电脑上规划工作项目，将任务标记为 `#pecklist/Work`，这些任务随即出现在手机端的 PeckList 应用中。出门在外时，你可以直接在手机上勾选完成或修改截止日期，回到电脑前打开笔记，会发现对应的任务行已自动更新。这种无缝体验让你无需在两个应用间手动复制粘贴，保持了工作流的连贯性。

相比其他仅支持单向同步或依赖云端服务的插件，PeckList 的核心特色在于完全自托管和数据隐私。所有数据仅在你指定的服务器与 Obsidian 之间传输，无任何遥测或第三方上传。此外，它提供了强大的“任务管理器”视图，能集中展示所有同步状态、未同步项及仅存在于服务器端的任务，并支持批量操作，极大提升了任务管理的透明度与控制力。

使用前需注意，该插件要求你自行部署 PeckList 服务器并拥有相应账号，且必须安装 Tasks 插件作为依赖。它不适合那些希望使用公共云端任务服务、不愿维护自建服务器，或仅需简单待办提醒而无需复杂双向同步功能的用户。若你的需求仅仅是记录待办事项，无需跨设备精细同步，此插件可能显得过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


