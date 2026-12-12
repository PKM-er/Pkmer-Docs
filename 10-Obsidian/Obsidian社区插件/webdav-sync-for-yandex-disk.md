---
uid: 1796981895426000
title: "Obsidian 插件：WebDAV Sync for Yandex Disk"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "通过 WebDAV 手动同步笔记和附件到 Yandex Disk，并保留冲突版本。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WebDAV Sync for Yandex Disk

> [!Note] 插件名片
> - 插件名称：WebDAV Sync for Yandex Disk
> - 插件作者：Nick Grachev
> - 插件说明：通过 WebDAV 手动同步笔记和附件到 Yandex Disk，并保留冲突版本。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/grachevelloper/yandex-obsidian-webdav-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?webdav-sync-for-yandex-disk)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/grachevelloper/yandex-obsidian-webdav-sync/master/README.md)



## 概述

WebDAV Sync for Yandex Disk 专为使用 Yandex Disk 作为云存储的用户设计，提供手动同步 Obsidian 笔记与附件的功能。它支持双向同步、单向推送或拉取三种模式，允许用户在执行同步前预览所有变更。插件能智能处理文件冲突，保留不同版本，并在移动或重命名文件时自动关联路径变更，确保数据在本地与云端之间有序流转，而非盲目覆盖。

典型场景包括多设备间的笔记同步与冲突解决。例如，你在电脑上修改了某篇笔记，手机上也有独立编辑，插件会在预览阶段识别出重叠修改，让你选择保留哪个版本或手动合并。另一个例子是整理笔记结构时，将文件移动到新文件夹，插件能识别出这是“移动”而非“删除+新建”，确认后同步路径变更，避免云端出现重复文件。

相比其他自动同步插件，该插件强调“手动控制”与“透明性”。它不会自动传播删除操作，防止误删云端文件；所有同步动作需用户确认，且提供详细的变更报告。对于文本文件，它能结合独立编辑内容，仅在重叠部分询问用户，减少干扰。此外，它支持从合并或手动替换中恢复旧版本为独立本地文件，增强了数据安全性。

使用前需注意：需配置 Yandex 专用 WebDAV 应用密码，且该密码以明文形式存储在本地，请妥善保管。首次同步耗时较长，因需读取云端文件建立对比缓存，后续同步会复用缓存加速。插件不替代完整备份，建议保留独立的 Vault 备份。若你追求全自动、无需人工干预的实时同步，或希望自动删除云端多余文件，此插件可能不适合，因为它的设计核心是谨慎与可控。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


