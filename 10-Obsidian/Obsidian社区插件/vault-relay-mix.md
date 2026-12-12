---
uid: 1796981894325002
title: "Obsidian 插件：Vault Relay Mix"
tags: ["文件管理", "备份与恢复", "安全与隐私", "obsidian插件"]
description: "通过共享的 GroupID 同步仓库，校验下载的 ZIP 文件，并在导入前检查变更。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Relay Mix

> [!Note] 插件名片
> - 插件名称：Vault Relay Mix
> - 插件作者：8855080@163.com
> - 插件说明：通过共享的 GroupID 同步仓库，校验下载的 ZIP 文件，并在导入前检查变更。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '备份与恢复', '安全与隐私', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ab11158/vault-relay)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-relay-mix)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ab11158/vault-relay/master/README.md)



## 概述

Vault Relay Mix 旨在解决 Obsidian 笔记在 Windows、Android及 iOS 设备间同步的难题。它通过生成增量 ZIP 包来传输笔记和附件，核心优势在于允许用户在数据写入接收端库之前，先审核所有变更内容。这种机制不仅确保了数据完整性，还允许用户通过共享 GroupID 管理多设备访问权限，无需依赖任何自建服务器或云端 API，完全免费且灵活。

想象你正在 iPhone 上修改了一篇重要文档，随后需要在 Windows 电脑上继续编辑。你可以将包含最新更改的 ZIP 包通过百度网盘或其他方式传输至电脑，插件会自动识别并展示差异，你确认无误后再导入。另一个场景是分享受限笔记，你可以设置仅特定设备有权解密查看某些敏感内容，既实现了协作，又保护了隐私边界。

与传统的自动同步插件不同，Vault Relay Mix 强调“先审核，后导入”，避免了自动覆盖带来的数据丢失风险。此外，它内置了 Data Mix 和 Table Mix 功能，能实时维护文件夹目录、笔记分类排序以及可点击的标题大纲，并支持在笔记工具栏中一次性插入多份附件。这些功能在四大平台间保持一致，无需额外配置复杂的云端服务，适合对数据控制权有较高要求的用户。

需要注意的是，虽然插件免费，但传输 ZIP 包仍需依赖百度网盘或手动文件移动，若你追求“零操作”的实时自动同步，这可能不是最佳选择。此外，受限笔记涉及加密和授权规则，使用前务必阅读隐私说明，确保理解设备访问权限的设置逻辑，以免误操作导致数据无法访问或泄露。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


