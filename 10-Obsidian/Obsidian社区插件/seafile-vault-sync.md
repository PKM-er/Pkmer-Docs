---
uid: 1796981882932000
title: "Obsidian 插件：Seafile Vault Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "移动端优化", "obsidian插件"]
description: "在桌面端和移动端，将你的仓库与 Seafile 库进行双向同步，支持笔记的三方合并、冲突副本保留以及删除保护。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Seafile Vault Sync

> [!Note] 插件名片
> - 插件名称：Seafile Vault Sync
> - 插件作者：GeorgeP
> - 插件说明：在桌面端和移动端，将你的仓库与 Seafile 库进行双向同步，支持笔记的三方合并、冲突副本保留以及删除保护。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', '移动端优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/grissspy/obsidian-seafile-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?seafile-vault-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/grissspy/obsidian-seafile-sync/master/README.md)



## 概述

Seafile Vault Sync 实现了 Obsidian 库与 Seafile 服务器之间的双向同步，支持桌面端和移动端。它无需安装 Seafile 桌面客户端，直接通过 API 连接你的私有服务器。核心机制采用三方合并策略，能够自动整合来自不同设备的编辑内容，包括 Excalidraw 绘图文件。当同一行内容发生冲突时，插件会保留两个版本并生成冲突副本，确保没有任何修改被静默覆盖，同时提供版本历史、回收站和冲突辅助工具，让数据管理更加透明和安全。

典型使用场景包括多设备间的笔记无缝流转。例如，你可以在电脑上撰写长文，几分钟后在手机 Obsidian 中查看并补充细节，修改会在 10 到 40 秒内自动同步。另一个场景是团队协作，你可以将 Vault 中的特定文件夹同步到共享的 Seafile 库中，团队成员各自编辑后，插件会自动合并变更，避免手动传输文件的繁琐。

相比其他同步方案，该插件的最大特色在于对私有化部署的支持和精细化的冲突处理。它不依赖第三方云服务，数据完全掌握在自己手中，且登录信息存储在 Obsidian 密钥链中，无遥测数据。此外，它提供了独特的“冲突解决”视图，允许用户逐块选择保留哪个版本的修改，而不是简单地覆盖或丢弃。对于移动端，还支持 Wi-Fi 专用模式和文件夹筛选，避免在手机存储中堆积不必要的大附件。

使用前请注意，该插件要求 Seafile Server 版本在 7.0 以上，且 iOS 端虽基于跨平台 API 开发但尚未在真机上充分测试，建议谨慎使用。它不适合需要实时协同编辑（如看到他人光标移动）的场景，因为 Seafile 架构不支持实时协作，仅能处理事后的合并。此外，如果单次同步涉及删除大量文件（默认超过 20 个），插件会暂停并请求确认，以防止误操作导致的数据丢失。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


