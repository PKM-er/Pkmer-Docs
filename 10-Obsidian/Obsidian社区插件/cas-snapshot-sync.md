---
uid: 1796981846578000
title: "Obsidian 插件：CAS Snapshot Sync"
tags: ["备份与恢复", "安全与隐私", "第三方工具集成", "obsidian插件"]
description: "支持 S3 兼容存储和 WebDAV 的内容寻址加密快照同步。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CAS Snapshot Sync

> [!Note] 插件名片
> - 插件名称：CAS Snapshot Sync
> - 插件作者：muchstarlight
> - 插件说明：支持 S3 兼容存储和 WebDAV 的内容寻址加密快照同步。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '安全与隐私', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/muchstarlight/snapshot-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cas-snapshot-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/muchstarlight/snapshot-sync/master/README.md)



## 概述

CAS Snapshot Sync 是一款专为 Obsidian 打造的多端同步插件，支持 Windows、macOS、Linux、Android 及 iOS 全平台。其核心功能是将笔记同步至 S3 兼容存储（如 Cloudflare R2、阿里云 OSS）或 WebDAV 网盘，并采用内容寻址技术确保数据一致性。插件默认开启 AES-256-GCM 端到端加密，确保笔记在上传前已加密，云端存储方无法直接读取内容，为个人数据提供了一层额外的安全屏障。

典型使用场景包括跨设备无缝衔接与数据灾难恢复。例如，你可以在办公室电脑上编辑笔记，回家后通过手机 Obsidian 自动拉取最新内容，无需手动传输文件。若某次编辑导致笔记内容损坏或误删，你可以利用插件的“浏览与恢复历史”功能，预览云端保留的历史快照，一键恢复单个文件或整库回退到特定时间点，避免数据永久丢失。

相比传统同步方案，CAS Snapshot Sync 引入了三路合并机制与冲突历史归档。当多台设备同时修改同一篇笔记时，插件不会静默覆盖，而是自动备份旧版本至本地 `.sync-history/` 文件夹，并生成 `.conflict` 副本供用户对比，确保内容不丢失。此外，它支持通过 `.zip` 文件快速导出和导入配置，方便在不同设备间迁移设置，且支持通过 `.syncignore` 文件自定义排除特定文件，灵活性较高。

使用前需注意，若启用加密，务必妥善保存加密口令，因为该口令不会上传云端，一旦丢失，云端加密数据将永久无法解密恢复。同时，同一云端路径不可混用加密与非加密模式。该插件不适合需要实时协作编辑的场景，因为它主要面向个人笔记的单向或双向同步，而非多人实时共同编辑文档。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


