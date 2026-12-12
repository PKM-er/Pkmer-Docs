---
uid: 1796981886074003
title: "Obsidian 插件：Smart Sync"
tags: ["备份与恢复", "文件管理", "安全与隐私", "效率工具", "obsidian插件"]
description: "同步笔记、附件及选定的设置，支持压缩和客户端加密。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Smart Sync

> [!Note] 插件名片
> - 插件名称：Smart Sync
> - 插件作者：adventurer
> - 插件说明：同步笔记、附件及选定的设置，支持压缩和客户端加密。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['备份与恢复', '文件管理', '安全与隐私', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/adventurer2008/obsidian-smart-sync-release-global)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?smart-sync-global)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/adventurer2008/obsidian-smart-sync-release-global/master/README.md)



## 概述

Smart Sync 是一款专为 Obsidian 设计的端到端加密同步插件，旨在解决多设备间笔记、附件及部分设置的安全同步难题。它采用 AES-256-GCM 算法在本地设备完成加密，服务器仅存储密文，确保即使数据泄露也无法被读取。除了核心的文件同步，它还支持版本历史恢复、设备配对管理，并能同步选定的插件、主题和配置项，让不同设备间的 Obsidian 环境保持一致。

想象一下，你在办公室用台式机撰写深度文章，回家后想用手机快速查阅或补充想法。Smart Sync 会自动将最新内容同步到手机，且由于支持局域网加速，当两台设备连接同一 Wi-Fi 时，同步速度会显著提升，无需等待云端中转。另一个场景是，如果你误删了某篇笔记，可以通过其内置的历史版本功能快速找回，而无需依赖外部备份工具。

与传统的网盘同步或 Git 同步相比，Smart Sync 的最大特色在于“隐私优先”的设计。加密密钥独立于账户登录密码，意味着服务商无法访问你的内容，也无法恢复丢失的密码。此外，它提供了文件夹排序、置顶笔记、本地搜索等增强功能，以及针对单篇笔记或选中文字的密码保护，这些细粒度的控制能力在同类同步插件中较为少见。

需要注意的是，Smart Sync 的加密机制意味着一旦丢失加密密码，数据将无法恢复，因此务必妥善保存密码。它主要服务于需要跨设备无缝协作且对隐私有较高要求的用户。如果你只需要简单的文件备份，或者希望完全离线、不依赖任何云端服务的纯本地同步方案，这款插件可能并不适合你，因为它依赖于云端账户进行协调。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


