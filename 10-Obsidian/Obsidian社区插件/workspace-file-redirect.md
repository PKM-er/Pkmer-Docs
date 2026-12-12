---
uid: 1796981896432000
title: "Obsidian 插件：Workspace File Redirect"
tags: ["文件管理", "效率工具", "界面优化", "obsidian插件"]
description: "把 Obsidian 的工作区布局文件重定向到仓库外的本地文件夹：彻底告别同步时的频繁变动和多设备冲突产生的副本，同时布局依然会被记住。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Workspace File Redirect

> [!Note] 插件名片
> - 插件名称：Workspace File Redirect
> - 插件作者：lihu
> - 插件说明：把 Obsidian 的工作区布局文件重定向到仓库外的本地文件夹：彻底告别同步时的频繁变动和多设备冲突产生的副本，同时布局依然会被记住。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lihuu/obsidian-workspace-file-redirect)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?workspace-file-redirect)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lihuu/obsidian-workspace-file-redirect/master/README.md)



## 概述

Workspace File Redirect 旨在解决 Obsidian 库同步时的核心痛点，即 `.obsidian/workspace.json` 文件频繁重写导致的同步混乱。该插件将工作区布局文件的读写操作重定向至库外的本地文件夹，从而阻止 iCloud、Dropbox 等同步客户端不断上传该文件。它在彻底消除同步流量和版本历史冗余的同时，确保 Obsidian 依然能正常记忆你的窗口布局，实现“静默存储”的效果。

典型使用场景包括将库放置在 iCloud Drive 或 OneDrive 中的用户。例如，当你在两台电脑上同时打开同一库时，原本会因并发写入产生大量 `workspace 2.json` 等冲突副本，且同步图标持续旋转。启用该插件后，这些冲突彻底消失，同步客户端不再处理布局文件，你只需删除之前积累的冲突副本即可，同步状态恢复平静。

相比其他尝试，该插件通过精确路径匹配拦截读写，仅针对特定的布局文件，不影响笔记或其他设置。它特别处理了布局恢复机制，防止默认空布局覆盖已保存的文件，并在每次启动时生成备份快照。这种设计不仅解决了同步问题，还避免了因文件被锁定或符号链接失效导致的同步失败，提供了更稳健的本地存储方案。

需要注意的是，该插件仅适用于桌面端，移动端不受影响。它不会在设备间同步布局，每台设备保留独立的本地布局文件，这是为了避免冲突而做出的有意取舍。此外，若其他插件直接写入 `.obsidian/workspace.json`，其写入操作会被丢弃。如果你依赖布局文件的跨设备同步，或者库不在同步文件夹中，此插件并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


