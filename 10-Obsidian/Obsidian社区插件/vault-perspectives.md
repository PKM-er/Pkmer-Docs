---
uid: 1796981894248004
title: "Obsidian 插件：Vault Perspectives"
tags: ["文件管理", "界面优化", "效率工具", "obsidian插件"]
description: "在文件浏览器中只显示你需要的文件夹：保存命名好的视图，一键切换，或者自动匹配文件夹、文件名和属性。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Perspectives

> [!Note] 插件名片
> - 插件名称：Vault Perspectives
> - 插件作者：Marshall
> - 插件说明：在文件浏览器中只显示你需要的文件夹：保存命名好的视图，一键切换，或者自动匹配文件夹、文件名和属性。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zyx954/obsidian-vault-perspectives)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-perspectives)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zyx954/obsidian-vault-perspectives/master/README.md)



## 概述

Vault Perspectives 旨在解决大型知识库中文件资源管理器杂乱无章的问题。它的核心功能是让用户在原生文件侧边栏中仅显示当前需要的文件夹和文件。通过保存命名的“视角”，你可以一键切换不同的视图配置。无论是手动指定特定目录，还是通过动态规则自动匹配，该插件都能在不移动或修改任何实际文件的前提下，隐藏无关内容，从而让工作界面保持整洁聚焦。

典型使用场景包括按项目隔离工作空间或按笔记属性筛选内容。例如，你可以创建一个名为“当前项目”的视角，手动添加该项目相关的几个核心文件夹；或者创建一个“待办事项”动态视角，设置规则匹配文件名包含“TODO”或 Frontmatter 属性为“status: active”的笔记。当新笔记符合这些条件时，它们会自动出现在当前视角中，无需手动更新列表。

相比同类插件，Vault Perspectives 的最大特色是深度兼容原生体验。由于它仅隐藏文件列表中的行，而非替换整个侧边栏，因此图标显示、拖拽操作、折叠功能及右键菜单均保持正常工作。此外，它提供了动态匹配能力，支持根据文件夹名、文件名关键词及笔记属性值自动更新视图。工具栏上的芯片按钮允许快速切换视角，并内置搜索框以便在当前视角内进行精确查找。

使用前需注意，该插件目前仅支持桌面端且需 Obsidian 1.5.0 及以上版本。它通过读取内部列表实现隐藏，若未来 Obsidian 版本变更导致兼容性问题，插件会停止过滤并显示所有文件，但不会误删或隐藏数据。如果你的需求是彻底删除文件、跨库同步或移动端使用，则不适合安装此插件。所有配置数据均保存在本地，无任何网络请求，隐私安全。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


