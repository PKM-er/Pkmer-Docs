---
uid: 1796981861950000
title: "Obsidian 插件：Linked Folder Pane"
tags: ["文件管理", "界面优化", "导航与状态栏", "obsidian插件"]
description: "在链接到外部文件夹的笔记旁边，实时显示磁盘上的该外部文件夹，文件增删时会自动更新。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Linked Folder Pane

> [!Note] 插件名片
> - 插件名称：Linked Folder Pane
> - 插件作者：aether-cell
> - 插件说明：在链接到外部文件夹的笔记旁边，实时显示磁盘上的该外部文件夹，文件增删时会自动更新。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '界面优化', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aether-cell/linked-folder-pane)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?linked-folder-pane)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aether-cell/linked-folder-pane/master/README.md)



## 概述

Linked Folder Pane 解决了在 Obsidian 笔记中管理外部磁盘文件的痛点。它允许你在笔记属性中指定一个本地文件夹路径，随后在侧边栏实时展示该目录下的所有内容，包括文档、代码、PDF 或图片。当你在系统中添加或删除文件时，面板会自动同步更新，无需手动为每个文件建立链接，也无需将文件导入库中，笔记与原始文件保持独立存储。

典型场景适用于项目管理或资料归档。例如，你正在撰写一份关于“Acme 网站重构”的笔记，可以将 `linked-folder` 属性指向硬盘上的项目源码目录。这样，在撰写技术文档时，你可以直接在侧边栏浏览并点击打开相关的代码文件或设计图，而不必切换窗口。另一个例子是整理会议记录，将笔记关联到存放录音和纪要的文件夹，方便随时调取原始素材。

与常见的文件浏览插件不同，Linked Folder Pane 强调“零复制”和“实时性”。它不移动或导入任何文件，仅作为外部目录的实时视图，且支持在 Obsidian 内部展开子文件夹。此外，它提供了右键菜单功能，如“在系统文件管理器中显示”和“复制路径”，并能在文件夹缺失时提供清晰的错误提示和重试选项，比单纯的文件列表插件更具交互性和容错能力。

需要注意的是，该插件仅支持桌面端，移动端不可用。由于依赖操作系统文件监听机制，部分网络驱动器或云同步文件夹可能无法实时刷新，此时需手动点击刷新按钮。此外，单层目录最多显示 500 个条目，超大文件夹会被截断。如果你需要的是将外部文件物理移动到 Obsidian 库中，或者需要在手机上管理外部文件，此插件并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


