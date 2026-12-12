---
uid: 1796981886919003
title: "Obsidian 插件：Synced Vault"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "用你自己的 Dropbox 账号，让 Obsidian 仓库在多设备间保持同步。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Synced Vault

> [!Note] 插件名片
> - 插件名称：Synced Vault
> - 插件作者：Artem
> - 插件说明：用你自己的 Dropbox 账号，让 Obsidian 仓库在多设备间保持同步。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/netgraniz/SyncedVault)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?synced-vault)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/netgraniz/SyncedVault/master/README.md)



## 概述

Synced Vault 是一款基于 Dropbox 的 Obsidian 同步插件，旨在解决多设备间笔记及附件的同步问题。它允许用户通过自己的 Dropbox 账户，在桌面端与移动端之间手动交换数据。核心功能包括同步笔记、图片等附件，并具备冲突处理机制：当同一笔记在两台设备上被独立编辑时，插件会保留 Dropbox 上的版本，并将本地冲突版本存入专门的文件夹，避免数据被静默覆盖。

典型使用场景是日常的多设备工作流。例如，你可以在早晨于电脑端同步以获取昨晚在手机上的修改，完成编辑后再次同步；随后在通勤路上用手机打开 Obsidian，同步后即可继续工作。这种“打开时同步、关闭前同步”的模式，确保了离线编辑的内容能安全地上传至云端，并在其他设备上无缝衔接。

相比 Obsidian 官方付费同步服务，Synced Vault 利用用户已有的 Dropbox 账户，无需额外订阅费用。其特色在于提供“调试模式”，允许用户在应用更改前预览即将发生的上传、下载或删除操作，增加了同步过程的可控性。此外，它支持同步由 Synced Trash 插件创建的共享回收站，并在处理删除操作时更为谨慎，防止已删除的笔记在旧设备上被意外恢复。

需要注意的是，该插件仅支持手动同步，不会在后台自动运行，用户需主动点击按钮触发。目前仅在 Windows 和 iOS 上经过测试，Android 及其他桌面平台未经验证。它不适合需要全自动实时同步、依赖完整版本历史或将其作为唯一备份方案的用户。建议首次同步前备份数据，并禁用其他同步服务，同时注意远程删除可能永久移除本地文件，需配合独立的备份策略使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


