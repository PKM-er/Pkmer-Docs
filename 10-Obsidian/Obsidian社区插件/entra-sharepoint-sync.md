---
uid: 1796981875884008
title: "Obsidian 插件：OneDrive + Enterprise SharePoint + Teams Sync"
tags: ["第三方工具集成", "文件管理", "备份与恢复", "obsidian插件"]
description: "支持协作式仓库同步、按仓库共享、三路合并以及版本历史，底层依托 Microsoft Entra ID、SharePoint 和 OneDrive。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OneDrive + Enterprise SharePoint + Teams Sync

> [!Note] 插件名片
> - 插件名称：OneDrive + Enterprise SharePoint + Teams Sync
> - 插件作者：Wouter Van Ranst
> - 插件说明：支持协作式仓库同步、按仓库共享、三路合并以及版本历史，底层依托 Microsoft Entra ID、SharePoint 和 OneDrive。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/woutervanranst/Obsidian-Enterprise-Sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?entra-sharepoint-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/woutervanranst/Obsidian-Enterprise-Sync/master/README.md)



## 概述

OneDrive + Enterprise SharePoint + Teams Sync 让 Obsidian 笔记库直接对接微软生态，解决团队或个人在多设备间同步笔记的痛点。它利用 Microsoft Graph API，支持通过个人 OneDrive 或企业版 SharePoint/Teams 存储笔记，实现按库共享、自动三方合并冲突以及完整的版本历史回溯，所有数据均保留在原有的微软账户或企业租户内，无需额外搭建服务器。

典型场景包括：个人用户利用 OneDrive 在不同电脑和平板间同步笔记，避免文件丢失；企业团队将项目文档库托管在 SharePoint 或 Teams 中，成员可直接在 Obsidian 中协作编辑。当两人同时修改同一篇笔记时，插件会自动合并更改，而不是像传统同步方式那样生成“冲突副本”文件，从而保持笔记库的整洁。

相比官方 Sync 需单独订阅且数据脱离企业租户，或使用 Git 等工具需非技术人员学习复杂流程，该插件的核心优势在于“零额外基础设施”。它直接复用组织现有的 Entra ID 权限体系和存储方案，无需部署外部数据库或管理复杂的 Git 工作流。对于已深度使用 Microsoft 365 的组织，这意味着无需改变现有 IT 架构即可实现 Obsidian 的团队化协作。

需要注意的是，企业用户在使用前需联系 IT 管理员在 Entra ID 中注册应用并获取特定 ID，这一过程对非技术用户有一定门槛。此外，该插件主要服务于微软生态用户，若你的团队依赖 Google Drive 或 iCloud，或希望完全离线且无需云端权限管理的本地同步方案，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


