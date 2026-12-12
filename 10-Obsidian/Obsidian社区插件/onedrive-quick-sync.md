---
uid: 1796981875906000
title: "Obsidian 插件：OneDrive Quick Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "使用 QuickXorHash 和设备码认证，在移动端和桌面端将你的仓库与任意 Microsoft OneDrive 文件夹同步。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OneDrive Quick Sync

> [!Note] 插件名片
> - 插件名称：OneDrive Quick Sync
> - 插件作者：saki
> - 插件说明：使用 QuickXorHash 和设备码认证，在移动端和桌面端将你的仓库与任意 Microsoft OneDrive 文件夹同步。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jvjjjj/onedrive-quick-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?onedrive-quick-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jvjjjj/onedrive-quick-sync/master/README.md)



## 概述

OneDrive Quick Sync 实现了 Obsidian 笔记库与微软 OneDrive 文件夹在手机及电脑端的双向同步。它采用 QuickXorHash 算法进行增量比对，无需第三方中转服务器，直接通过 OAuth 2.0 设备码流程完成身份验证。该插件支持个人及工作/学校账户，能精准识别文件的增删改，确保数据在移动与桌面平台间高效流转。

典型场景包括在通勤路上用手机快速记录灵感，回家后在电脑上继续编辑并同步最新内容；或者在多台设备间共享笔记库，例如在平板上阅读时同步到 Windows 电脑进行深度写作。插件支持“仅拉取”或“仅推送”模式，适合不同使用习惯。例如，你可以设置手机为只读设备，仅从 OneDrive 下载最新笔记，避免误操作覆盖本地文件。

相比同类插件，其最大特色在于对移动端体验的深度优化。它自动创建 `.nomedia` 文件防止 Android 相册扫描笔记附件，并针对大文件采用分块上传机制以保护内存。冲突处理默认采用“保留两者”策略，自动备份冲突版本而非直接覆盖，极大降低了数据丢失风险。此外，插件内置了详细的错误代码诊断功能，遇到网络或权限问题时，用户可一键复制诊断日志以便排查，无需查阅复杂的技术文档。

使用前需注意，该插件依赖稳定的网络连接，且首次全量同步可能耗时较长，建议先使用“预览同步”功能确认计划操作。它不适合对实时性要求极高、需要毫秒级同步的场景，也不支持非 OneDrive 的云存储服务。若你的笔记库包含大量超过 50MB 的超大文件，需调整单文件大小限制，否则可能导致移动端内存溢出。此外，插件虽隔离了敏感配置，但仍建议定期备份本地快照，以防极端情况下的数据异常。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


