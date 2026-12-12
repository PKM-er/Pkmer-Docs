---
uid: 1796981893371000
title: "Obsidian 插件：Vault Nest"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "用 Dropbox 同步你的仓库，每个仓库对应一个文件夹。支持自动同步、三方合并，并设有防止批量删除的安全机制。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Nest

> [!Note] 插件名片
> - 插件名称：Vault Nest
> - 插件作者：K4zuki T.
> - 插件说明：用 Dropbox 同步你的仓库，每个仓库对应一个文件夹。支持自动同步、三方合并，并设有防止批量删除的安全机制。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/k4zuki02h4t4/vaultnest)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vaultnest)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/k4zuki02h4t4/vaultnest/master/README.md)



## 概述

Vault Nest 专为 Obsidian 用户打造，旨在解决多设备间笔记同步的痛点。它通过 Dropbox 实现自动同步，支持桌面与移动端无缝协作。核心机制包括启动时、停止编辑后及每 30 秒一次的自动触发，确保你的笔记在不同设备间保持一致，无需手动干预即可保持最新状态。

想象一下这样的场景：你在通勤路上用手机修改了会议记录，回到家打开电脑时，改动已自动同步。若你在两台设备上同时编辑同一篇笔记，插件会智能合并不冲突的修改；若修改重叠，则保留两个版本供你手动选择，避免数据丢失。这种设计特别适合需要在手机、平板和电脑间频繁切换工作的用户。

相比其他同步方案，Vault Nest 强调数据安全性。它仅在 Dropbox 的 App Folder 中操作，不触碰其他文件，且通过标记文件防止不同库混淆。独特的“批量删除保护”机制会在同步可能删除大量文件时暂停并询问，同时保留 30 天的本地撤销副本，让你能随时恢复误操作，这是许多同类插件所缺乏的保障。

需要注意的是，该插件目前仅支持 Dropbox，且处于开发阶段（0.4.3 版），建议首次使用前备份库。它不支持加密，且不同步 `.obsidian` 配置文件夹，因此插件设置需每台设备单独配置。如果你依赖其他云服务商或需要端到端加密，此插件可能暂不满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


