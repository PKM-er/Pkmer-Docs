---
uid: 1796981881327000
title: "Obsidian 插件：Reload Current File"
tags: ["文件管理", "效率工具", "obsidian插件"]
description: "当其他程序在磁盘上修改了已打开的笔记时，重新加载该笔记。在网络驱动器或同步文件夹中特别有用。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Reload Current File

> [!Note] 插件名片
> - 插件名称：Reload Current File
> - 插件作者：unagitechlab
> - 插件说明：当其他程序在磁盘上修改了已打开的笔记时，重新加载该笔记。在网络驱动器或同步文件夹中特别有用。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/unagitechlab/reload-current-file)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?reload-current-file)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/unagitechlab/reload-current-file/master/README.md)



## 概述

Reload Current File 专为解决 Obsidian 在网络驱动器（如 NAS、SMB 共享）或部分同步文件夹中无法自动检测外部文件变更的问题而设计。当其他程序在磁盘上修改了当前打开的笔记时，该插件会每隔几秒检查一次文件状态，若发现磁盘版本更新，便会自动重新加载内容，确保屏幕显示与磁盘文件保持一致，无需手动重启或重新打开笔记。

典型场景包括在 NAS 上存储笔记库，同时使用另一台设备或专用编辑软件修改同一文件。例如，你在本地 Obsidian 中打开任务清单，而远程同步工具刚刚从云端拉取了最新变更。此时，插件会在数秒内自动刷新当前视图，并弹出提示通知，让你立即看到最新内容，避免了因缓存滞后导致的编辑冲突或数据误判。

相比 Obsidian 原生的文件监听机制，该插件的核心优势在于针对网络存储环境的稳定性，且重载过程会保留当前的光标位置和滚动状态，不打断阅读或编辑流程。它支持编辑视图和阅读视图，并允许用户通过命令面板手动触发重载或绑定快捷键。此外，插件完全本地运行，不发起任何网络请求，也不收集用户数据，隐私安全性较高。

使用前需注意，该插件仅监测当前活动面板中的笔记，其他未打开的笔记不会实时刷新。若你在两个程序中同时编辑同一文件，外部变更会覆盖本地未保存的输入，导致最后几秒的打字内容丢失，因此建议避免双端同时编辑。此外，该插件仅支持桌面端使用，移动端用户无法安装。若你的笔记库完全存储在本地磁盘且同步机制正常，Obsidian 原生功能已足够，无需额外安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


