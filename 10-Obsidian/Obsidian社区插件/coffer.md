---
uid: 1796981847502002
title: "Obsidian 插件：Coffer"
tags: ["备份与恢复", "安全与隐私", "第三方工具集成", "obsidian插件"]
description: "在多台设备间同步你的仓库，全程端到端加密，且存储完全由你掌控：支持任意 S3 兼容存储桶或 WebDAV 服务器。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Coffer

> [!Note] 插件名片
> - 插件名称：Coffer
> - 插件作者：chauduyphanvu
> - 插件说明：在多台设备间同步你的仓库，全程端到端加密，且存储完全由你掌控：支持任意 S3 兼容存储桶或 WebDAV 服务器。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '安全与隐私', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chauduyphanvu/obsidian-coffer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?coffer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chauduyphanvu/obsidian-coffer/master/README.md)



## 概述

Coffer 是一款基于端到端加密的 Obsidian 库同步插件，旨在解决多设备间数据同步与隐私保护的核心痛点。它无需运行任何服务器或数据库，仅依赖用户自有的 S3 兼容存储（如 Cloudflare R2、Backblaze B2）或 WebDAV 服务（如 Nextcloud、NAS）。所有数据在本地完成 AES-256-GCM 加密后才上传，确保存储提供商无法读取内容，同时通过无锁提交机制防止设备间相互覆盖，实现安全且自主可控的同步体验。

典型使用场景包括跨平台日常笔记同步与团队协作。例如，用户在 Mac 上修改笔记后，iOS 设备会在几秒内自动接收更新，即使 App 被系统挂起也能确保变更发送。若两台设备同时编辑同一行内容，Coffer 会提供直观的冲突解决界面，允许用户逐行选择保留本机版本、另一设备版本或合并两者，避免数据丢失。此外，它支持将选定笔记发布为静态网站，或将文件夹以不同权限角色分享给团队成员。

相比 Obsidian Sync 或 Remotely Save，Coffer 的最大特色在于完全由用户掌控存储与密钥，且具备强大的版本回溯能力。它默认保留 30 天历史版本，支持将单个文件、文件夹甚至整个库恢复到任意时间点，并在恢复前预览变更内容。对于极客用户，它还提供了 Node.js 命令行工具，支持通过脚本监控同步状态或导出解密副本进行备份，满足自动化运维需求。

需要注意的是，Coffer 目前仅支持 macOS 和 iOS 平台，Android 用户暂无法使用，且同步存在几秒延迟，并非实时同步。由于插件尚未经过独立安全审计，且处于 0.12 版本阶段，建议重要库务必保留额外备份。如果你需要 Android 支持、实时同步体验，或希望使用 iCloud、Dropbox 等特定云服务商，Coffer 可能不是最佳选择，可考虑 Obsidian Sync 或 Remotely Save 等替代方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


