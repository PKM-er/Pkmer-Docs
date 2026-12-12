---
uid: 1796981860273000
title: "Obsidian 插件：Kurotsuki Sync"
tags: ["文件管理", "备份与恢复", "第三方工具集成", "obsidian插件"]
description: "自托管的实时协同编辑与本地优先仓库同步，专为 Obsidian 打造（Relay 的替代方案）。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Kurotsuki Sync

> [!Note] 插件名片
> - 插件名称：Kurotsuki Sync
> - 插件作者：Kurotsuki
> - 插件说明：自托管的实时协同编辑与本地优先仓库同步，专为 Obsidian 打造（Relay 的替代方案）。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '备份与恢复', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kurotsuki-studio/Kurotsuki-Sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?kurotsuki-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kurotsuki-studio/Kurotsuki-Sync/master/README.md)



## 概述

Kurotsuki Sync 是一款开源、自托管且以本地优先的 Obsidian 同步与协作插件，旨在替代商业化的 Obsidian Sync 和 Relay 服务。它基于 Yjs CRDT 和 WebSocket 技术，核心功能包括实时协同编辑、即时光标位置显示、多库配置文件切换以及严格的基于角色的访问控制（RBAC）。通过连接到你自行部署的服务器，该插件实现了数据完全主权和隐私保护，让用户在无需依赖第三方云服务的情况下，也能享受流畅的多人协作与文件同步体验。

在实际使用中，你可以与团队成员或朋友同时编辑同一篇笔记，系统会自动合并更改以避免冲突，并实时显示对方的光标位置和选中文本。此外，如果你需要在多个远程库或协作房间之间切换，无需退出 Obsidian，只需一键即可在插件设置中快速切换。对于只读用户，插件会在编辑器中强制锁定修改权限并显示视觉徽章，确保内容安全。

相比同类插件，Kurotsuki Sync 的特色在于其深度的系统集成与透明度。它支持文件资源管理器协调功能，即使你在 Windows 资源管理器、Finder 或终端中直接添加或删除文件，Obsidian 也能自动同步这些变化。插件还内置了冲突历史与审计检查器，允许你查看 CRDT 合并事件和服务器通信日志，并在状态栏实时显示连接延迟，帮助诊断网络问题。

需要注意的是，使用此插件的前提是你必须拥有并维护一个自托管的 Kurotsuki-Sync-Server 实例，这意味着你需要具备一定的服务器部署和运维能力，如使用 Docker 或 VPS 管理。如果你希望像使用官方 Obsidian Sync 那样开箱即用，或者缺乏服务器管理经验，这款插件可能不适合你。此外，它主要面向需要实时协作和自托管隐私控制的用户，对于仅需简单单向备份的用户来说，功能可能过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


