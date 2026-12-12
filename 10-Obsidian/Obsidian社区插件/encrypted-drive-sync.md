---
uid: 1796981851517000
title: "Obsidian 插件：Encrypted Drive Sync"
tags: ["安全与隐私", "文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "通过 Google Drive 同步仓库中的笔记和大附件，支持可选的端到端加密（后量子混合加密、经典端到端加密、明文模式）以及可断点续传的块状传输。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Encrypted Drive Sync

> [!Note] 插件名片
> - 插件名称：Encrypted Drive Sync
> - 插件作者：Li X
> - 插件说明：通过 Google Drive 同步仓库中的笔记和大附件，支持可选的端到端加密（后量子混合加密、经典端到端加密、明文模式）以及可断点续传的块状传输。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['安全与隐私', '文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nascencex-cell/obsidian-gdrive-e2ee-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?encrypted-drive-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nascencex-cell/obsidian-gdrive-e2ee-sync/master/README.md)



## 概述

Encrypted Drive Sync 专为解决 Obsidian 笔记库与 Google Drive 之间的同步难题而设计，核心功能是实现从轻量级 Markdown 笔记到多吉字节媒体附件的直接双向同步。它支持 Windows、macOS、Linux、iOS 及 Android 全平台，允许用户将本地 Vault 无缝备份至个人 Google Drive，包括2TB 至 20TB 的高容量存储计划，确保数据在云端与本地设备间保持一致。

典型使用场景包括跨设备工作流与大容量媒体管理。例如，你在电脑上撰写长篇文档并插入高清视频，插件会自动将这些大文件分块上传至 Google Drive；当你切换到手机或平板时，只需打开 Obsidian，插件即可在后台静默同步最新内容，让你在任何设备上都能无缝继续编辑或查看包含大附件的笔记，无需手动传输文件。

相比同类同步插件，其最大特色在于灵活且高强度的加密选项。用户可一键切换“后量子混合加密”、“经典端到端加密”或“明文模式”，其中后量子模式采用 ML-KEM-1024 等算法，提供面向未来的安全防护。此外，它具备断点续传能力，针对大文件中断传输可自动从上次位置恢复，并支持零字节重传的文件重命名追踪，极大提升了大文件同步的效率与稳定性。

使用前需注意，该插件需要用户自行配置 Google Cloud OAuth 凭据，且处于测试模式时刷新令牌每 7 天需重新认证一次。它不适合那些希望完全自动化、零配置连接云端的用户，也不建议用于对隐私要求极低但极度依赖第三方托管同步服务的场景，因为手动管理密钥和 OAuth 流程增加了初始设置与维护的复杂度。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


