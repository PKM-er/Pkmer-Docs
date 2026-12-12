---
uid: 1796981859635000
title: "Obsidian 插件：kiokuflow - Drive Sync"
tags: ["文件管理", "第三方工具集成", "备份与恢复", "obsidian插件"]
description: "通过 kiokuflow 将仓库文件与 Google Drive 同步，预览变更并解决冲突。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：kiokuflow - Drive Sync

> [!Note] 插件名片
> - 插件名称：kiokuflow - Drive Sync
> - 插件作者：TAKESHI MORITA
> - 插件说明：通过 kiokuflow 将仓库文件与 Google Drive 同步，预览变更并解决冲突。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/takeshy/obsidian-kiokuflow)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?kiokuflow)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/takeshy/obsidian-kiokuflow/master/README.md)



## 概述

kiokuflow - Drive Sync 将你的 Obsidian 库与 Google Drive 中的 kiokuflow 工作区进行双向同步。它允许你在推送或拉取更改前预览文件差异，并在两端同时修改同一文件时，通过可视化的冲突解决界面选择保留本地或远程版本。该插件直接传输文件及同步元数据，确保你的笔记在本地和云端之间保持一致，同时支持图片、PDF 等二进制文件的同步。

典型场景包括多设备间的笔记同步。例如，你在办公室用电脑编辑了项目笔记，回家后通过手机或另一台设备拉取最新内容；或者你在 kiokuflow 网页端通过 AI 助手修改了文档，随后在 Obsidian 中拉取这些更新。当你在两台设备上同时修改了同一篇日记，插件会弹出冲突窗口，展示彩色差异对比，让你直观地决定保留哪个版本，避免数据丢失。

相比其他同步方案，该插件深度整合了 kiokuflow 生态，支持选择性同步以排除特定文件夹，并具备完整的编辑历史追踪功能。你可以查看每个文件的变更来源（本地或远程），甚至浏览和恢复存储在 Drive 上的冲突备份。此外，它采用扁平化存储结构，将库内的路径映射为 Drive 中的文件名，确保了与 kiokuflow 网页端语义搜索、PDF 转换等高级功能的无缝兼容。

使用前需确保拥有 kiokuflow 账户并配置好 Google Drive 同步，插件依赖其加密认证令牌连接。注意，该插件主要面向已使用或计划使用 kiokuflow 服务的用户，若你仅需要简单的文件备份而不涉及 AI 工作流或复杂的冲突管理，其他轻量级同步插件可能更合适。此外，全量拉取操作会删除本地独有文件，请务必谨慎使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


