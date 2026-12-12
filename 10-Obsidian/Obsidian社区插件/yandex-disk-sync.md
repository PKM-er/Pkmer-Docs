---
uid: 1796981896637003
title: "Obsidian 插件：Yandex Disk Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "用 Yandex Disk 同步文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Yandex Disk Sync

> [!Note] 插件名片
> - 插件名称：Yandex Disk Sync
> - 插件作者：Ivan Sushkin
> - 插件说明：用 Yandex Disk 同步文件。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ivansushkin/obsidian-yandex-disk-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?yandex-disk-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ivansushkin/obsidian-yandex-disk-sync/master/README.md)



## 概述

Yandex Disk Sync 旨在解决 Obsidian 笔记库在多设备间同步的需求，通过 Yandex Disk 云盘实现 Windows、macOS、Linux、iOS 及 Android 平台的双向自动同步。它支持文件变更时的实时上传、定期全量同步，并具备删除同步、冲突处理及包含/排除过滤器功能，确保笔记内容在不同终端间保持一致。

典型场景包括在办公室电脑编辑笔记后，回家在手机或平板上无缝继续阅读或修改。例如，当你在一台设备上删除了某个过时项目文件夹，该删除操作会同步至其他设备，同时插件会保留被替换的本地副本以防误删。此外，你可以利用其 ZIP 备份功能，定期将符合过滤条件的笔记打包存储到云盘，作为额外的数据保障。

相比其他同步方案，该插件的一大特色是支持端到端加密，使用 AES-256-GCM 加密文件内容，AES-SIV 加密文件名，确保数据在云端的隐私安全。它不收集任何使用数据或遥测信息，作者无法访问你的笔记库。此外，插件提供强制同步功能，允许用户选择从本地覆盖云端或反之，适用于需要彻底重置某一端数据的特殊情况，且界面支持多种语言，包括中文、俄语和哈萨克语等。

使用前必须意识到，同步不等于备份，同步失败或错误可能导致数据丢失，因此务必在启用前建立独立的本地备份。该插件不适合对数据安全性有极高要求且无法接受任何潜在丢失风险的用户，也不适合需要跨不同云服务商（如仅使用 iCloud 或 Dropbox）的场景。所有设备必须使用相同版本的插件，且升级前需阅读说明并备份，否则可能导致同步混乱或数据不可读。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


