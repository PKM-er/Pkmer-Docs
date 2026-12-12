---
uid: 1796981852418000
title: "Obsidian 插件：Fixed LiveSync"
tags: ["备份与恢复", "效率工具", "移动端优化", "obsidian插件"]
description: "自托管 LiveSync 的社区实现。你的仓库变更会即时同步到其他设备。请务必禁用其他同步方案，以免内容损坏或重复。这是原版 Self-hosted LiveSync 的分支，欢迎去了解一下。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Fixed LiveSync

> [!Note] 插件名片
> - 插件名称：Fixed LiveSync
> - 插件作者：HyperWinX
> - 插件说明：自托管 LiveSync 的社区实现。你的仓库变更会即时同步到其他设备。请务必禁用其他同步方案，以免内容损坏或重复。这是原版 Self-hosted LiveSync 的分支，欢迎去了解一下。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '效率工具', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hyperwinx/obsidian-livesync-fixed)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?livesync-fixed)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hyperwinx/obsidian-livesync-fixed/master/README.md)



## 概述

Fixed LiveSync 是一款社区开发的自托管同步插件，旨在解决多设备间笔记实时同步的需求。它通过连接 CouchDB 或对象存储（如 S3、R2）等后端服务，将库中的变更即时反映到其他设备上。与依赖官方云端服务不同，该插件允许用户完全掌控数据流向，确保笔记内容始终保存在自己信任的服务器或存储桶中，从而在保持高效同步的同时，最大程度地保障数据隐私与安全。

典型使用场景包括研究人员或开发者需要在个人电脑、手机和平板间无缝切换工作流，且因安全合规要求必须将笔记数据私有化存储。例如，你可以将 CouchDB 部署在家庭 NAS 或 Fly.io 上，实现跨平台的实时协作；或者利用其支持的 WebRTC 点对点模式，在两台设备间直接交换笔记，无需经过任何中央服务器，适合对网络延迟敏感或希望彻底避免第三方数据中转的用户。

相比同类插件，Fixed LiveSync 的核心特色在于其灵活的架构选择与强大的冲突处理能力。它不仅能自动合并简单的编辑冲突，还支持端到端加密，确保传输过程中的数据安全。此外，它允许用户随时在自托管服务器与云托管服务之间切换，且支持同步插件、主题等个性化设置。其采用的 Journal Sync 机制能显著减少同步时的流量消耗，即使在文件数量庞大的库中也能保持轻量运行，这对使用对象存储计费的用户尤为友好。

使用前请务必注意，该插件与官方“Obsidian Sync”及 iCloud 等系统级同步功能不兼容，严禁同时启用多种同步方案，否则极易导致内容损坏或重复。建议在安装或升级前手动备份整个库。此插件不适合希望“零配置”开箱即用的用户，因为它要求用户自行搭建和维护后端服务器（如 Docker 环境或云存储桶），具备一定的技术基础。如果你追求极致的自动化且不愿投入精力管理基础设施，官方付费同步服务可能是更省心的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


