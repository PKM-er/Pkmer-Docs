---
uid: 1796981879855003
title: "Obsidian 插件：Quark Note Sync"
tags: ["文件管理", "第三方工具集成", "移动端优化", "备份与恢复", "obsidian插件"]
description: "通过夸克网盘在 Windows 和 Android 之间同步笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Quark Note Sync

> [!Note] 插件名片
> - 插件名称：Quark Note Sync
> - 插件作者：Skyone
> - 插件说明：通过夸克网盘在 Windows 和 Android 之间同步笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '移动端优化', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/18030838922/quark-note-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?quark-note-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/18030838922/quark-note-sync/master/README.md)



## 概述

Quark Note Sync 旨在解决 Obsidian 笔记在 Windows 电脑与 Android 手机之间无法自动同步的痛点。它通过夸克网盘作为中转站，利用 HTTPS 直连方式，实现 Markdown 笔记、Canvas 画板及普通附件的双向同步。用户无需依赖特定的云服务客户端，只需在两端登录同一夸克账号，即可让笔记数据在设备间实时流动，确保无论使用何种终端，都能访问最新版本的文档内容。

典型场景适用于通勤或外出时的快速查阅与编辑。例如，你在 Windows 电脑上修改了项目计划文档，开启定期同步后，手机上的 Obsidian 会自动拉取更新；反之，你在地铁上用手机记录灵感，回到办公室后电脑端也能立即看到这些新增内容。此外，该插件支持将网盘中的视频、PDF 或图片直接插入笔记，在移动端甚至能直接播放流媒体视频，无需先下载大文件，极大提升了移动办公的流畅度。

相比其他同步方案，该插件提供了更精细的同步控制与冲突处理机制。它允许用户自定义同步范围，排除不需要的文件夹，并支持“按需下载附件”以节省本地存储空间。当多端同时编辑产生冲突时，插件会保留本地副本供用户对比，支持手动合并文本片段。此外，它具备版本历史回溯功能，可以查看云端文件的修改记录并恢复旧版本，有效防止误操作导致的数据丢失。

使用前需注意，该插件依赖夸克网盘的非官方 Web API，若官方接口变动或账号权限调整，可能导致登录或同步中断，建议定期更新插件以维持兼容性。此外，移动端同步依赖 Obsidian 原生 HTTPS 桥接，需确保设备网络环境正常。如果你需要跨平台（如 macOS 或 Linux）同步，或希望完全脱离第三方网盘服务进行端到端加密同步，此插件可能不是最佳选择，因为它主要聚焦于 Windows 与移动端（Android/iOS）之间的夸克生态闭环。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


