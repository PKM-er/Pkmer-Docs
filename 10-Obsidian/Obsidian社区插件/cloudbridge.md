---
uid: 1796981847249009
title: "Obsidian 插件：CloudBridge"
tags: ["第三方工具集成", "备份与恢复", "文件管理", "obsidian插件"]
description: "通过你的 Cloud Bridge 账户，将仓库同步到 20 多种云盘——包括 Yandex Disk、Google Drive、VK Cloud、Dropbox、Telegram、iCloud 等等。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CloudBridge

> [!Note] 插件名片
> - 插件名称：CloudBridge
> - 插件作者：Nwcd
> - 插件说明：通过你的 Cloud Bridge 账户，将仓库同步到 20 多种云盘——包括 Yandex Disk、Google Drive、VK Cloud、Dropbox、Telegram、iCloud 等等。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '备份与恢复', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nw-cd/cloudbridge-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cloudbridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nw-cd/cloudbridge-obsidian/master/README.md)



## 概述

CloudBridge 的核心价值在于打破 Obsidian 对特定云存储服务的依赖，让你能将笔记库同步到 Yandex Disk、Google Drive、Dropbox、Telegram 等 20多种云端服务。它通过 CloudBridge 账户作为中间层，实现双向同步，确保你在不同设备或不同 Obsidian 实例中的编辑能实时互通。无论是手动触发还是自动定时同步，该插件都能将你的本地笔记库镜像到所选云端的指定文件夹中，解决多设备间数据一致性的痛点。

典型场景包括跨平台协作与多端备份。例如，你在一台电脑上使用 Obsidian 编写笔记，另一台设备通过 Telegram 或 Dropbox 访问同一云端文件夹，即可获取最新内容；或者当你在云端直接修改了某篇笔记，本地 Obsidian 会在下次同步时自动拉取更新。此外，如果你希望将笔记中的图片嵌入到网页或分享给他人，可以使用“云端附件”功能，一键将本地图片上传至云端并自动替换为公开链接，无需手动处理文件路径。

相比其他同步插件，CloudBridge 的特色在于其广泛的云存储兼容性和冲突处理机制。当本地和云端同时修改同一文件时，系统会保留较新的版本，并将旧版本保存为带有时间戳的冲突文件，避免数据丢失。状态栏会实时显示同步进度和最后同步时间，让你对数据状态一目了然。这种基于 WebDAV 和 REST API 的混合架构，使得它不仅能同步文本，还能有效管理附件资源，提供了比单纯文件覆盖更安全的同步体验。

使用前需注意，该插件需要 CloudBridge 账户及 API 访问权限，且默认不同步删除操作，即本地删除文件不会导致云端文件消失，除非你手动开启“传播删除”选项。因此，它不适合需要严格镜像（即本地与云端完全一致，包括删除操作）的用户，也不适合希望完全离线或不想依赖第三方中转服务的场景。如果你仅使用单一云服务商且已有官方同步方案，此插件可能显得多余；但对于需要灵活切换云存储或多端混合使用的用户，它是一个高效的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


