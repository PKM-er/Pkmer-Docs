---
uid: 1796981847967003
title: "Obsidian 插件：Confluence Folder Sync"
tags: ["第三方工具集成", "发布工具", "文件管理", "obsidian插件"]
description: "将仓库文件夹发布到 Confluence Cloud，并预览或导入更改。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Confluence Folder Sync

> [!Note] 插件名片
> - 插件名称：Confluence Folder Sync
> - 插件作者：hyun-seung
> - 插件说明：将仓库文件夹发布到 Confluence Cloud，并预览或导入更改。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '发布工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hyun-seung/confluence-folder-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?confluence-folder-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hyun-seung/confluence-folder-sync/master/README.md)



## 概述

Confluence Folder Sync 允许你将 Obsidian 库中的指定文件夹与 Confluence Cloud 进行双向同步。它支持读取、编辑和分享 Confluence 文档，核心功能在于保持本地笔记与云端内容的结构一致。你可以连接包含嵌套子文件夹和空文件夹的复杂目录，并在桌面端直接预览变更，选择性地导入或上传文档，无需依赖中继服务器或付费附加组件。

典型场景包括团队知识库的本地化管理。例如，你可以将 Confluence 上的项目文档同步到本地 Obsidian 文件夹，利用 Markdown 编辑器修改内容，再选择性上传回云端。另一个例子是当 Confluence 页面更新时，你可以在插件中查看具体变更，决定是覆盖本地笔记还是保留本地修改，从而避免数据冲突。

相比同类插件，该工具强调对富文本内容的完整支持，能够处理表格、代码块和图片引用。对于 Mermaid 图表，它支持将其发布为代码或保留源文件的本地图片。此外，它采用直接连接方式，无需外部命令或中间服务器，且提供独立的备份副本功能，确保附件文件的安全存储，同时普通导入操作不会破坏现有的本地文件夹结构。

使用前需注意，所有手动更改都需要用户明确选择和确认，自动上传功能默认关闭，需单独开启。该插件不适合需要全自动、无干预实时同步的场景，也不支持删除本地已存在的文件夹结构。如果你主要使用移动端 Obsidian 或需要处理非 Confluence Cloud 的其他协作平台，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


