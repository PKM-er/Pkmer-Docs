---
uid: 1796981845913000
title: "Obsidian 插件：Book Settings"
tags: ["样式与美化", "文件管理", "界面优化", "obsidian插件"]
description: "选择书籍外观和共享设置——笔记文件名，可选集成协调器。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Book Settings

> [!Note] 插件名片
> - 插件名称：Book Settings
> - 插件作者：Material Plugins
> - 插件说明：选择书籍外观和共享设置——笔记文件名，可选集成协调器。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['样式与美化', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/obsidian-material-plugins/obsidian-book-settings)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?book-workspace)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/obsidian-material-plugins/obsidian-book-settings/master/README.md)



## 概述

Book Settings 专注于管理 Obsidian 书库的外观样式与共享设置文件名，是 Book Workspace 更名后的独立组件。它核心负责读取配置目录下的 plugin-settings.json 或 index.md，提供书籍外观偏好及本地显示选项的集中管理。插件通过紧凑的摘要界面引导用户进入详细编辑器，支持对自定义 Markdown 文件名进行草稿编辑、预览与应用，确保配置变更的精确性与安全性，无需依赖外部协调器即可独立运行。

典型场景适用于需要统一调整多本书籍视觉风格或批量规范笔记文件名的用户。例如，当你希望将某系列书籍的封面样式统一为深色模式，或需要将分散的笔记重命名为符合特定文件夹命名规范的格式时，该插件允许你在应用前查看受影响笔记的完整列表，并在发现命名冲突或预览过期时自动拦截操作，避免数据混乱。

相比同类工具，其特色在于严格区分“已应用名称”与“草稿”，并在应用前汇总受影响记录，有效防止误操作。此外，它具备内置的健康检查功能，能直接报告缺失的文件夹笔记或无效的外观配置，无需额外插件支持。若与 Quartz Workspace Sync 配合，可通过 v1 协调 API 实现更高级的发现与监控，但两者保持独立，不强制绑定。

使用前需注意，该插件仅读取配置文件，不会自动迁移笔记或创建新记录，且要求 Obsidian 桌面版 1.13.0 及以上。它不适合需要自动同步远程数据、批量移动笔记实体或复杂工作流自动化的需求，主要聚焦于静态配置的管理与校验。若你的核心需求是笔记内容的自动化处理而非外观与文件名管理，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


