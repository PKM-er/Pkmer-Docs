---
uid: 1796981886934010
title: "Obsidian 插件：SyncNode"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "选择性 WebDAV 导入与可选上传。严格限定在指定文件夹内，下载笔记和媒体文件，并可选择性上传。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SyncNode

> [!Note] 插件名片
> - 插件名称：SyncNode
> - 插件作者：Eugene Dwarf
> - 插件说明：选择性 WebDAV 导入与可选上传。严格限定在指定文件夹内，下载笔记和媒体文件，并可选择性上传。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/eugenedwarf/SyncNode)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?syncnode)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/eugenedwarf/SyncNode/master/README.md)



## 概述

SyncNode 是一款专为 Obsidian 设计的单向 WebDAV 同步插件，旨在解决自动化采集笔记时的数据安全风险。它采用严格的“只拉取、不上传”架构，仅从服务器下载指定文件夹内的笔记和媒体文件，绝不触碰库中其他个人私密内容。这种隔离机制有效防止了双向同步可能导致的隐私泄露、误删服务器文件以及库结构混乱等问题，确保你的本地数据始终处于绝对安全状态。

该插件非常适合构建自动化知识收集流程。例如，你可以将 Telegram 机器人、RSS 阅读器或 n8n 工作流生成的笔记推送到 WebDAV 服务器，SyncNode 会自动将其拉取到库中的专属文件夹。同时，它支持每日笔记模板引擎，能自动汇总过去 24 小时内新增的笔记、任务和附件，生成结构化的日报，极大提升了信息整理的效率。

相比 Remotely Save 或 LiveSync 等主流双向同步工具，SyncNode 的核心优势在于其“单向隔离”特性。它内置了 5 线程并发下载池，加速初始同步过程，并配备交互式配置向导和连接诊断功能，简化了服务器配置难度。此外，它支持将媒体文件自动路由至独立附件文件夹，保持笔记目录整洁，同时确保 Obsidian 原生链接正常显示，兼顾了性能与易用性。

需要注意的是，SyncNode 仅支持从 WebDAV 服务器拉取数据，不具备将本地笔记上传至服务器的功能，因此不适合需要双向实时备份或多人协作编辑的场景。如果你依赖 Git 进行版本控制，或需要确保本地修改能同步回云端，此插件无法满足需求。此外，它主要面向桌面和移动端用户，配置时需确保服务器支持标准的 WebDAV 协议。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


