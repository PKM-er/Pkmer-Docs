---
uid: 1796981880716000
title: "Obsidian 插件：Recent Files Bases"
tags: ["文件管理", "搜索与排序", "界面优化", "obsidian插件"]
description: "以自定义 Bases 视图查看你最近打开的文件，并与仓库中的其他文件一起进行筛选和排序。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Recent Files Bases

> [!Note] 插件名片
> - 插件名称：Recent Files Bases
> - 插件作者：Greg Fox
> - 插件说明：以自定义 Bases 视图查看你最近打开的文件，并与仓库中的其他文件一起进行筛选和排序。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '搜索与排序', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/greg-fox/recent-files-bases)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?recent-files-bases)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/greg-fox/recent-files-bases/master/README.md)



## 概述

Recent Files Bases 将最近打开的文件记录转化为 Obsidian Bases 视图，解决了传统侧边栏插件无法与库内其他内容统一过滤和排序的痛点。它通过内部列表追踪文件访问顺序，并注册为一种新的 Bases 视图类型。该视图严格遵循“最近优先”原则进行排序，无视 Base 文件中预设的其他排序规则，同时支持显示你在 Base 属性菜单中选择的任意属性字段。

典型使用场景包括构建动态的个人工作台。例如，你可以创建一个指向“工作”文件夹的 Base，添加 Recent files 视图后，即可看到该文件夹下最近访问的笔记，且仅包含符合该文件夹范围的文件。另一个例子是结合标签过滤，创建一个基于“#待办”标签的 Base，从而快速定位最近处理过的待办事项，无需在海量笔记中手动搜索。

相比仅提供侧边栏列表的同类插件，Recent Files Bases 的核心特色在于其深度集成 Bases 生态系统的能力。它允许用户将最近文件列表与特定的文件夹、标签或属性过滤器结合，实现“范围限定内的最近访问”。此外，它支持通过滑块限制显示条目数量，并可选显示相对时间戳（如“5分钟前”），鼠标悬停即可查看完整时间。所有数据仅存储在插件内部，不会修改笔记的 Frontmatter 或文件内容。

使用前需注意，插件仅追踪打开或编辑过的文件，且受“最大追踪文件数”限制（默认 500 个）。如果 Base 指向的文件夹内追踪到的文件少于滑块设定的上限，显示数量会受限于实际追踪到的文件数。此外，该插件不适合需要长期归档历史访问记录或希望将访问数据写入笔记元数据以便其他插件读取的用户，因为它的数据是易失性的内部状态，且不提供导出功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


