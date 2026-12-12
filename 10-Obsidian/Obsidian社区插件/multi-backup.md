---
uid: 1796981868979000
title: "Obsidian 插件：Multi Backup"
tags: ["备份与恢复", "文件管理", "第三方工具集成", "安全与隐私", "obsidian插件"]
description: "将你的仓库备份到本地文件夹、Git 托管平台、WebDAV、S3 以及云盘，并支持通过一个主要目标进行可选的双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Multi Backup

> [!Note] 插件名片
> - 插件名称：Multi Backup
> - 插件作者：xiaofeng hong
> - 插件说明：将你的仓库备份到本地文件夹、Git 托管平台、WebDAV、S3 以及云盘，并支持通过一个主要目标进行可选的双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['备份与恢复', '文件管理', '第三方工具集成', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hong-da/Obsidian-multi-backup)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?multi-backup)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hong-da/Obsidian-multi-backup/master/README.md)



## 概述

Multi Backup 允许将 Obsidian 库同时备份到多个位置，包括本地文件夹、Git 托管服务、WebDAV、S3 兼容存储及云盘。其核心优势在于支持指定其中一个目标为主备份点，实现设备间的双向同步，其余目标则作为单向备份，确保数据在任何时候都可随时恢复。

典型场景如：你希望将笔记同步到手机和电脑，同时保留一份云端副本。你可以将 GitHub 设为主备份点，实现两端实时双向同步；同时将 AWS S3 设为次要目标，仅用于单向归档。若某台设备误删文件，可直接从 S3 恢复，无需担心影响其他设备。

相比同类插件，Multi Backup 强调“安全设计”：同步失败绝不会修改本地文件，且覆盖或删除前会自动将旧版本移至 `.trash/multi-backup/` 目录。此外，它支持自动定时同步、冲突文件保留双版本供手动选择，并提供可移植设置，方便在新设备上快速迁移配置（不含敏感凭证）。

注意：本地文件夹目标仅限桌面端使用；OneDrive 和 Google Drive 目前不支持。若你仅需单向备份且无需双向同步，或依赖尚未支持的云盘服务，此插件可能不适用。首次同步前请确认各设备已正确设置主备份点，以避免意外数据变更。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


