---
uid: 1796981850434000
title: "Obsidian 插件：Diff Sync"
tags: ["文件管理", "备份与恢复", "第三方工具集成", "obsidian插件"]
description: "基于内容定义分块的 WebDAV 差异同步。只传输发生变化的数据块；冲突内容会保留为副本。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Diff Sync

> [!Note] 插件名片
> - 插件名称：Diff Sync
> - 插件作者：sun xiao
> - 插件说明：基于内容定义分块的 WebDAV 差异同步。只传输发生变化的数据块；冲突内容会保留为副本。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '备份与恢复', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sylvaire/obsidian-diff-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?diff-sync-webdav)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sylvaire/obsidian-diff-sync/master/README.md)



## 概述

Diff Sync 是一款专为桌面端设计的 Obsidian 同步插件，旨在解决多设备间笔记数据的一致性问题。它通过 WebDAV 或 OneDrive 作为中转，将文件拆分为内容定义的块进行传输，仅同步接收端缺失的数据块。这种机制大幅减少了重复传输，同时支持双向同步，包括文件删除操作，确保所有设备上的笔记库保持最新状态。

假设你在办公室和家中两台电脑间同步笔记，若只修改了某篇长文中的一行文字，Diff Sync 仅上传这几千字节的变化，而非整个文件。若两台设备同时编辑了同一文件，插件会自动保留冲突副本，确保两个版本均可访问，避免数据丢失。这种细粒度的同步方式让日常多设备切换变得流畅且安全。

相比传统全量同步，Diff Sync 的核心优势在于其高效的块级传输策略和灵活的冲突处理机制。它支持端到端加密，保护远程数据隐私；同时提供本地历史快照功能，在覆盖文件前保存旧版本。此外，插件内置了针对 OneDrive 共享应用的速率限制保护，防止因高频请求导致同步中断，确保在网络波动下的稳定性。

使用前需注意，该插件仅支持桌面端，且要求所有设备配置相同的后端服务与加密设置。OneDrive 用户若使用内置应用注册，需共享请求配额，重度用户建议自定义应用 ID。此外，OneDrive 简单上传模式单文件上限为 250 MB，大附件建议改用 WebDAV。若你主要使用移动端同步，或依赖云端实时预览而非本地文件一致性，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


