---
uid: 1796981853379007
title: "Obsidian 插件：Git On-Demand Sync"
tags: ["文件管理", "第三方工具集成", "移动端优化", "备份与恢复", "obsidian插件"]
description: "通过 REST API 与私有的 GitHub 或 GitLab 仓库同步纯文本仓库文件，并在内存中按需加载或上传图片，实现移动端零磁盘占用。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Git On-Demand Sync

> [!Note] 插件名片
> - 插件名称：Git On-Demand Sync
> - 插件作者：Tongchai Choemcharung
> - 插件说明：通过 REST API 与私有的 GitHub 或 GitLab 仓库同步纯文本仓库文件，并在内存中按需加载或上传图片，实现移动端零磁盘占用。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '移动端优化', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/noniva/obsidian-git-ondemand-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gitlab-ondemand-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/noniva/obsidian-git-ondemand-sync/master/README.md)



## 概述

Git On-Demand Sync 专为移动端用户设计，解决在手机上同步 Obsidian 仓库时占用大量磁盘空间的问题。它通过 REST API 直接同步 `.md`、`.canvas` 和 `.txt` 等文本文件，完全跳过 `.git` 目录和仓库中的图片下载，实现零持久化图片存储。同时支持 GitHub 和 GitLab，包括企业版和自托管实例，让你能在不克隆完整仓库的情况下，安全地读写私有仓库中的笔记内容。

典型场景是你在通勤路上用手机记录灵感或阅读笔记。例如，当你打开一篇包含远程图片的笔记时，插件会利用 IntersectionObserver 懒加载图片到内存中，仅在需要时显示，而不占用手机存储空间。若你在手机上拍摄照片并粘贴进笔记，插件会自动将其压缩为 WebP 格式并直接上传至仓库，随后清理本地临时文件，确保手机存储始终清爽。

相比传统 Git 插件，其核心特色在于“按需加载”与“智能缓存”。它采用双层缓存机制，将已查看的图片存入内存 LRU 缓存和可选的 Web Cache API，并提供一键清除缓存功能。此外，它具备未使用图片清理功能，可扫描笔记中未被引用的远程图片并生成缩略图预览供你确认删除。遇到冲突时，它会将移动端修改隔离到特定分支，便于你在桌面端进行三方合并，避免数据丢失。

使用前请注意，该插件要求移动端初始同步时本地必须为空，以防意外覆盖现有文件。你需要配置 Personal Access Token 以获取读写权限。它不适合需要频繁离线编辑大量本地图片的用户，因为图片始终依赖网络加载。若你的主要需求是桌面端的多端同步，且已使用原生 Git 工具，则无需启用此插件的桌面测试模式，以免产生冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


