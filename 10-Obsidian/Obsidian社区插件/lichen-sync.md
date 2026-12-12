---
uid: 1796981861429000
title: "Obsidian 插件：Lichen Sync"
tags: ["第三方工具集成", "文件管理", "备份与恢复", "obsidian插件"]
description: "将你的 Lichen 维基笔记与仓库文件夹同步。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Lichen Sync

> [!Note] 插件名片
> - 插件名称：Lichen Sync
> - 插件作者：juprodh
> - 插件说明：将你的 Lichen 维基笔记与仓库文件夹同步。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/juprodh/plugin-lichen-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lichen-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/juprodh/plugin-lichen-sync/master/README.md)



## 概述

Lichen Sync 允许你在 Obsidian 中直接编辑和管理 Lichen 维基。它将每个维基映射为 Vault 中的一个文件夹，每篇笔记对应一个以标题命名的 Markdown 文件。通过同步功能，插件能将 lichen.wiki 上的最新变更拉取到本地文件，同时把你本地的编辑发送回线上，实现双向数据互通，让你无需切换浏览器即可在熟悉的 Obsidian 环境中维护维基内容。

典型场景包括团队知识沉淀或个人笔记备份。例如，你可以将公司内部的 Lichen 维基同步到本地 Vault，利用 Obsidian 强大的双链和图谱功能进行深度整理；或者在离线状态下修改笔记，待网络恢复后一键同步，确保线上维基与本地记录始终一致。对于需要频繁更新内容的用户，这种工作流能显著减少在网页端和笔记软件间切换的繁琐操作。

相比其他同步工具，Lichen Sync 提供了清晰的冲突处理机制。当本地和线上对同一行内容做出不同修改时，系统不会直接覆盖，而是将你的版本保留在带有 "(conflicts)" 后缀的文件夹中并在设置中提示，直到你手动处理。此外，它支持通过移动或重命名文件夹来调整维基结构，且停止同步时会保留现有文件，不会造成数据丢失，这种设计对数据安全性考虑较为周全。

使用前需注意，虽然读取公开维基无需登录，但若要发送编辑，必须使用 Bluesky 或 atproto 账号进行身份验证，且会话信息仅存储在该设备的 Obsidian 秘密存储中。该插件不收集遥测数据，仅连接必要的服务。它不适合需要完全离线、不依赖特定账号体系或希望避免与外部网络服务（如 lichen.wiki 及关联 API）通信的用户，也不适用于非 Lichen 平台的其他维基系统同步需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


