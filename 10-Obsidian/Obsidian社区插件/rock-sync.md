---
uid: 1796981882195002
title: "Obsidian 插件：Rock Sync"
tags: ["备份与恢复", "第三方工具集成", "自动化与AI", "obsidian插件"]
description: "通过你自己的服务器同步仓库，支持完整的 Git 历史记录、冲突感知合并，以及可选的 MCP 访问权限供 AI 智能体使用。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Rock Sync

> [!Note] 插件名片
> - 插件名称：Rock Sync
> - 插件作者：Tim Kovalev
> - 插件说明：通过你自己的服务器同步仓库，支持完整的 Git 历史记录、冲突感知合并，以及可选的 MCP 访问权限供 AI 智能体使用。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '第三方工具集成', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kovalevtech/obsidian-rock-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rock-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kovalevtech/obsidian-rock-sync/master/README.md)



## 概述

Rock Sync 是一款自托管的 Obsidian 同步插件，旨在解决多设备间笔记同步缺乏完整版本控制的问题。它基于 Git 技术，将每一次文件修改记录为独立的提交，确保所有历史版本均可追溯。与传统的云同步不同，它采用“设备插件 + 自建服务器”的架构，数据完全存储在你自己的服务器上，无需依赖第三方云服务，也没有账号体系或遥测数据，实现了真正的数据私有化。

典型的使用场景包括日常通勤时的笔记同步与跨设备协作。例如，你可以在办公室电脑上编辑一篇长文，回家后在笔记本上继续修改，Rock Sync 会在后台自动合并这些变更。如果两台设备同时修改了同一篇笔记的不同部分，服务器会智能合并；若出现真正的冲突，插件会提供专门的视图供你手动解决，确保内容不丢失。此外，当你在某台设备上删除文件时，其他设备不会立即同步删除，而是等待你确认，防止误删导致数据永久丢失。

相比其他同步方案，Rock Sync 的核心特色在于其“冲突感知”的合并机制和对删除操作的谨慎处理。它支持多库管理，每个库和设备都有独立的令牌，可通过一次性代码连接，且令牌可随时撤销，安全性较高。此外，它提供可选的 MCP（Model Context Protocol）接口，允许 Claude 等 AI 代理在授权后读取或写入指定文件夹，为 AI 辅助写作提供了直接的数据通道，而无需通过插件本身进行中转。

使用前的主要注意事项是，你必须自行部署并维护一个 Rock Sync 服务器，这通常涉及 Docker 配置和网络暴露设置，对用户的服务器运维能力有一定要求。此外，该插件采用 PolyForm Noncommercial 1.0.0 许可证，仅限个人或非商业用途；任何商业使用，包括公司内部使用，都需要购买单独的商业授权。因此，它不适合希望零配置、开箱即用的用户，也不适用于企业级商业场景，除非你已获取相应的商业许可。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


