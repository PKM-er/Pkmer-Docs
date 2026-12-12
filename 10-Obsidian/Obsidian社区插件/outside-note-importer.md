---
uid: 1796981876367002
title: "Obsidian 插件：Outside Note Importer"
tags: ["文件管理", "效率工具", "搜索与排序", "obsidian插件"]
description: "把你从仓库外打开的 Markdown 文件（比如下载文件夹里的）导入到仓库文件夹中，这样它们就能在搜索和链接里正常显示了。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Outside Note Importer

> [!Note] 插件名片
> - 插件名称：Outside Note Importer
> - 插件作者：onetirefire
> - 插件说明：把你从仓库外打开的 Markdown 文件（比如下载文件夹里的）导入到仓库文件夹中，这样它们就能在搜索和链接里正常显示了。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/burninburnout/outside-note-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?outside-note-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/burninburnout/outside-note-importer/master/README.md)



## 概述

Outside Note Importer 旨在解决 Obsidian 1.14.4 版本后，从库外（如下载文件夹）打开 Markdown 文件时，该文件无法被索引、搜索或建立链接的问题。当你在 Obsidian 中打开库外的笔记时，插件会弹出提示，询问是否将其导入库中。你可以重命名文件、指定存放文件夹，确认后插件会将文件复制进库，并将原文件移至系统回收站，从而让笔记正式纳入 Obsidian 的管理范围，支持全文搜索和内部链接。

典型场景包括：你在浏览器下载了一篇 Markdown 格式的文章，直接双击用 Obsidian 打开阅读。此时插件会提示你将其导入，你可以选择将其存入“参考资料”文件夹，这样它就能出现在你的搜索和图谱中。另一个场景是处理同事通过微信或邮件发来的 .md 文件，你打开后直接导入，避免手动复制粘贴导致的格式丢失或链接失效。

相比手动复制粘贴，该插件的特色在于自动化处理与安全性。它支持配置忽略特定文件夹，避免重复询问；能自动检测并跳过属于其他 Obsidian 库的文件，防止混淆。此外，它在导入前会保留你在库外编辑过的内容，且名称冲突时遵循 Obsidian 的命名规则，绝不覆盖现有文件。状态栏也会显示当前打开的是库外文件，点击可重新触发导入提示。

使用需注意，该插件仅自动触发于 Markdown 文件，其他格式需通过命令或右键菜单手动导入。目前它尚不支持复制原文件旁边的相对路径图片，若笔记依赖本地图片，导入后可能需要手动调整图片路径。它不适合那些希望完全保留原文件位置、仅做临时阅读而不希望文件进入库管理的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


