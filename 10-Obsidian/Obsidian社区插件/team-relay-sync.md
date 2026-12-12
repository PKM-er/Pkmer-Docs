---
uid: 1796981887764000
title: "Obsidian 插件：Team Relay Sync"
tags: ["社交与社区", "自动化与AI", "发布工具", "文件管理", "obsidian插件"]
description: "实时协作与网页发布：支持实时光标、共享文件夹、AI 智能体访问，可自托管或使用官方托管服务。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Team Relay Sync

> [!Note] 插件名片
> - 插件名称：Team Relay Sync
> - 插件作者：Entire VC
> - 插件说明：实时协作与网页发布：支持实时光标、共享文件夹、AI 智能体访问，可自托管或使用官方托管服务。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['社交与社区', '自动化与AI', '发布工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/entire-vc/evc-team-relay-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?team-relay-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/entire-vc/evc-team-relay-obsidian/master/README.md)



## 概述

Team Relay Sync 为 Obsidian 引入了实时协作与网页发布能力，旨在解决团队共享笔记需反复导出、协作需切换至 Notion 或 Google Docs、以及发布受限于官方付费服务的痛点。它基于 CRDT 技术实现多人同时编辑同一笔记，变更自动合并且无冲突，支持离线编辑并在重连后同步。此外，它允许将笔记一键发布为网站，提供公开、受保护及私有三种访问模式，并支持自定义域名，让数据保留在自托管或官方托管服务器上。

典型场景包括小型团队使用它替代昂贵的协作软件，在 Obsidian 内直接共享文件夹并邀请成员以查看者或编辑者权限参与，无需切换工具即可实时同步文档。对于自由职业者或内容创作者，它提供了便捷的交付方式，例如将项目文档发布为受保护的网页链接发送给客户，避免“请导出 PDF”的尴尬，或直接将个人知识库发布为精美的个人网站。

相比 Obsidian Sync 或 Notion，其核心特色在于数据主权与灵活性。用户可选择自托管服务器以完全掌控数据，或使用官方托管服务以零运维成本快速上手。它支持通过 MCP 服务器连接 AI 智能体，实现更高级的自动化集成。与 Git 同步不同，它原生处理并发编辑，避免了文件合并冲突，同时保留了 Obsidian 的本地优先特性，确保在网络断开时工作流不中断。

使用前需注意，该插件需要配置服务器地址才能使用，自托管需具备 Docker 部署能力，若仅追求个人本地备份或离线使用，则无需此插件。它不适合对实时协作有极低延迟要求、或希望完全离线且无网络依赖的纯本地工作流。此外，虽然支持自托管，但配置相对复杂，若团队缺乏技术背景，建议优先评估官方托管服务的稳定性与成本。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


