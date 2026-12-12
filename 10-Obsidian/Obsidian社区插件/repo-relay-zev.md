---
uid: 1796981853474000
title: "Obsidian 插件：GitHub Relay"
tags: ["第三方工具集成", "文件管理", "备份与恢复", "obsidian插件"]
description: "连接 GitHub 文件夹，离线同步笔记，并保存带有 Markdown 阅读视图的独立仓库。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitHub Relay

> [!Note] 插件名片
> - 插件名称：GitHub Relay
> - 插件作者：Zev
> - 插件说明：连接 GitHub 文件夹，离线同步笔记，并保存带有 Markdown 阅读视图的独立仓库。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/princewth/Obsidian-GitHub_Sync_Zev_V2)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?repo-relay-zev)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/princewth/Obsidian-GitHub_Sync_Zev_V2/master/README.md)



## 概述

GitHub Relay 让你无需安装 Git 客户端，即可在 Obsidian 中直接打开 GitHub 仓库的子文件夹进行编辑与同步。它支持连接指定分支和路径，自动下载更新并保留离线访问能力。你可以像编辑本地笔记一样修改 Markdown 文件，原生链接、反向链接和图谱索引均能正常工作，修改后可手动或自动批量提交回 GitHub。

典型场景包括：将 GitHub 上的项目文档或团队知识库映射到本地 Obsidian 中，利用其强大的搜索和图谱功能进行阅读与整理，修改后直接同步回云端；或者在通勤、出差等无网络环境下，提前下载好笔记子树，离线编辑后待网络恢复再同步。此外，它还能将当前 Vault 的完整快照保存为独立仓库，生成带导航的阅读视图，方便分享或归档。

相比其他 Git 同步插件，GitHub Relay 的核心特色在于其冲突处理机制：它能自动合并非重叠的文本修改，对重叠冲突提供可视化对比与手动选择，且不会在笔记中插入合并标记。此外，它具备“独立 Vault 快照”功能，能生成保留 Wiki 链接和反向链接的 GitHub 可读副本，这在同类插件中较为少见。其工作区控制台还提供状态灯、冲突计数等直观反馈，提升同步过程的可控性。

需要注意的是，该插件仅同步选定的子树，不支持整个仓库的完整克隆，且对文件类型和大小有限制（默认单文件 10MB）。它不复制本地 Obsidian 配置、Token 或缓存，因此不适合用于备份整个 Vault 环境。若你的需求是频繁处理二进制大文件、需要完整的 Git 历史管理，或依赖复杂的 .gitignore 规则，此插件可能无法满足。此外，快照功能会将 Vault 中所有支持的笔记打包，保存至公共仓库前务必仔细审查文件列表，避免泄露隐私。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


