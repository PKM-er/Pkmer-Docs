---
uid: 1796981847264004
title: "Obsidian 插件：Cloudflare R2 Vault Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "移动端优化", "obsidian插件"]
description: "通过你自选的私有 Cloudflare R2 存储桶，在桌面端和移动端之间同步你的仓库。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Cloudflare R2 Vault Sync

> [!Note] 插件名片
> - 插件名称：Cloudflare R2 Vault Sync
> - 插件作者：Giljae Joo
> - 插件说明：通过你自选的私有 Cloudflare R2 存储桶，在桌面端和移动端之间同步你的仓库。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/giljae/obsidian-cloudflare-r2sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cloudflare-vault-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/giljae/obsidian-cloudflare-r2sync/master/README.md)



## 概述

Cloudflare R2 Vault Sync 允许你通过自有的 Cloudflare R2 存储桶，在桌面端与移动端之间同步 Obsidian 库。它无需订阅第三方同步服务或自建服务器，完全由你掌控数据存放位置。插件专为包含大量附件的笔记库设计，支持 Windows、macOS、Linux、Android 和 iOS 全平台，确保你的笔记和媒体文件始终保存在自己选择的私有存储空间中。

典型场景包括在办公室电脑整理长文时，自动将新添加的 PDF 和图片同步到手机，以便通勤途中查阅；或者在多台电脑间协作时，确保所有设备上的笔记版本一致。例如，你在笔记本上修改了某篇笔记并插入了音频文件，插件会在编辑后短暂延迟自动上传，另一台设备打开 Obsidian 或窗口重新获得焦点时即可拉取最新内容，实现无缝衔接。

相比基于 Git 或其他通用云盘的同步方案，该插件的核心优势在于冲突处理机制。它通过文件内容哈希而非时间戳来识别变更，避免系统时钟差异导致的混乱。当两端同时修改同一文件时，插件不会静默覆盖，而是暂停同步并弹出冲突对话框，提供“保留本机”、“保留远程”或“保留两者”等选项，确保没有任何数据被意外丢失。此外，大文件下载采用分块获取，不会占用过多内存，且严格保持文件字节级一致，不重写换行符。

使用前需拥有免费的 Cloudflare 账户，并花费约五分钟创建 R2 存储桶及 API 令牌，无需了解 S3 或命令行知识。该插件不适合希望完全零配置、开箱即用的用户，也不适合需要同步 Obsidian 核心配置文件的场景，因为配置文件夹默认不同步且包含设备特定信息。若你的笔记库包含大量超过 256 MiB 的超大文件，需注意上传限制，超出部分将被跳过并警告。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


