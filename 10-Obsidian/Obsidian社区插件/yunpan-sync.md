---
uid: 1796981843309001
title: "Obsidian 插件：360AI Cloud Sync"
tags: ["文件管理", "备份与恢复", "第三方工具集成", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：360AI Cloud Sync

> [!Note] 插件名片
> - 插件名称：360AI Cloud Sync
> - 插件作者：360aiyunpan
> - 插件说明：
> - 插件分类：['文件管理', '备份与恢复', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/qihoo360/obsidian-yunpan-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?yunpan-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/qihoo360/obsidian-yunpan-sync/master/README.md)



## 概述

360AI Cloud Sync 专为使用 360AI 云盘的用户设计，旨在解决 Obsidian 笔记库与云端存储之间的数据同步问题。它提供完整的双向同步功能，能够自动处理文件的新增、修改、删除、重命名及移动操作。通过建立同步基线，插件仅传输发生变化的内容，确保同步过程高效且精准，同时妥善处理两端同时修改导致的冲突，避免数据静默覆盖。

想象一下，你在电脑上整理完笔记后，无需手动导出或上传，手机端的 Obsidian 会自动获取最新内容；反之，在移动端记录的灵感也能实时同步回桌面端。无论是日常通勤中快速查阅资料，还是多设备间无缝切换工作流，该插件都能确保你的笔记库始终保持一致，让你专注于内容创作而非文件管理。

相比其他同步方案，该插件的一大特色是“冲突不覆盖”机制：当本地和云端同时修改同一文件时，它会保留本地的冲突副本，再应用云端版本，确保数据可追溯。此外，它支持大文件分块传输与断点续传，即使网络中断也能恢复任务，并具备自动续期登录状态的功能，减少频繁授权带来的干扰。

使用前请注意，双向同步会传播删除操作，建议首次同步前备份笔记库。该插件仅适用于拥有 360AI 云盘账号的用户，且移动端自动同步仅在 Obsidian 前台运行时生效。如果你使用的是其他云盘服务，或希望完全离线、不依赖特定云端账号的同步方案，此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


