---
uid: 1796981882430000
title: "Obsidian 插件：S3 Journal Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "仅支持 S3 的同步功能，带有操作日志和版本历史。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：S3 Journal Sync

> [!Note] 插件名片
> - 插件名称：S3 Journal Sync
> - 插件作者：chuyu
> - 插件说明：仅支持 S3 的同步功能，带有操作日志和版本历史。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chuyunauth/s3-journal-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bucket-journal-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chuyunauth/s3-journal-sync/master/README.md)



## 概述

S3 Journal Sync 专为 Obsidian 桌面端设计，通过私有 S3 兼容存储桶实现笔记同步。其核心在于可重放的操作日志机制，不仅同步文件内容，还完整保留笔记的版本历史。插件会在桶根目录生成可读副本以便浏览，并支持空文件夹同步，确保目录结构在云端与本地保持一致。

典型场景包括多设备间的笔记协作与备份。例如，你可以在电脑上编辑笔记后，手机或其他桌面设备连接同一私有桶即可获取更新；若误删文件，可通过版本历史功能从云端恢复。对于需要严格数据隔离的用户，该插件允许完全掌控同步数据，无需依赖第三方同步服务，适合对隐私敏感的个人知识库管理。

相比 Remotely Save 等同类插件，S3 Journal Sync 强调操作日志的可追溯性，支持精细化的版本合并与冲突处理，如 Markdown 内容自动合并及冲突片段保留原稿。它还具备严格的边界保护，拒绝符号链接路径，并明确区分同步数据与独立备份。插件不收集遥测数据，凭据仅存储在本地安全存储中，且明确提示非端到端加密，提醒用户保持桶的私有性。

使用前需注意，该插件仅支持桌面端，且要求使用专用空桶或已有同步记录的桶，不会自动接管桶内已有文件。单文件上限 64 MiB，单轮同步最多处理 99 个变更，超出则暂停。它不适合需要移动端同步、端到端加密或自动清理历史版本的用户。若桶内标记丢失，同步会停止，需从备份排查，切勿手动清空桶或补写标记。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


