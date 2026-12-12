---
uid: 1796981877186000
title: "Obsidian 插件：Peer Vault Sync"
tags: ["备份与恢复", "文件管理", "第三方工具集成", "obsidian插件"]
description: "支持可选中继的点对点仓库同步。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Peer Vault Sync

> [!Note] 插件名片
> - 插件名称：Peer Vault Sync
> - 插件作者：eliaya
> - 插件说明：支持可选中继的点对点仓库同步。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['备份与恢复', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/eliaya/obsidian-p2p-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?peer-vault-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/eliaya/obsidian-p2p-sync/master/README.md)



## 概述

Peer Vault Sync 是一款基于点对点技术的 Obsidian 仓库同步插件，旨在解决多设备间笔记、附件及配置文件的实时同步问题。它支持同步整个仓库，包括隐藏的 `.obsidian` 文件夹，确保主题、插件和设置在所有设备上保持一致。该插件通过 WebRTC 实现设备间的直接通信，并在设备不在线时，通过自托管的中继服务器传递端到端加密的数据包，从而保证数据在传输过程中的安全性与隐私性。

典型的使用场景包括个人多设备协作与团队共享。例如，你可以在手机上编辑笔记，回家后电脑自动同步最新内容，无需手动传输文件；或者与同事共享特定的项目文件夹，双方可以实时查看和修改同一份文档，而无需共享整个仓库的其他私密内容。这种机制特别适合需要在不同地点无缝切换工作环境的用户，也适合小团队内部对特定文档进行协同编辑。

相比依赖第三方云服务的同步方案，Peer Vault Sync 的核心特色在于其完全自托管的中继架构。中继服务器仅负责传递加密数据，无法查看笔记内容、文件路径或密钥，实现了真正的端到端加密。此外，它具备强大的冲突处理能力，对 Markdown 文件的并发编辑进行三方合并，并为每个文件保留历史版本，支持对比和恢复。用户还可以利用类似 gitignore 的规则忽略特定文件，并通过管理面板灵活地批准或撤销设备访问权限，拥有更高的数据控制权。

在使用前需注意，该插件需要用户自行部署 Cloudflare Workers 作为中继服务器，并配置 Cloudflare Access 以保护管理面板，这对技术能力有一定要求。首次同步前务必备份仓库，因为插件会同步 `.obsidian` 文件夹，可能会覆盖新设备上的默认设置。此外，共享文件夹功能中，成员之间需相互信任，因为修订版本未进行签名，且被移除成员的本地文件不会自动清除。如果你希望完全免运维、无需自建基础设施，或者对非文本文件的复杂并发冲突处理有极高要求，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


