---
uid: 1796981850249000
title: "Obsidian 插件：Desktop Shelf"
tags: ["文件管理", "效率工具", "搜索与排序", "obsidian插件"]
description: "统一你本地文件系统里的所有书籍。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Desktop Shelf

> [!Note] 插件名片
> - 插件名称：Desktop Shelf
> - 插件作者：kitan-lwl
> - 插件说明：统一你本地文件系统里的所有书籍。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '效率工具', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ktn-lwl/obsidian-desktop-shelf)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?desktop-shelf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ktn-lwl/obsidian-desktop-shelf/master/README.md)



## 概述

Desktop Shelf 旨在解决电子教材分散存储导致的 Vault 杂乱或重复占用空间问题。它通过同步本地文件系统中的 PDF 教材，在 Obsidian 内渲染出书架视图，无需将文件复制进 Vault。核心功能包括扫描指定文件夹、自动识别 ISBN 去重，并直接调用 Obsidian 内置阅读器打开 PDF，支持搜索、排序及查看书籍元数据。

典型场景是当你拥有大量不同主题的电子课本时，无需将它们全部移入当前 Vault，只需在插件中配置好这些教材所在的本地文件夹即可。例如，你可以将计算机课程教材和数学教材分别存放在不同目录，通过 Desktop Shelf 统一浏览。点击书籍即可在 Obsidian 标签页中阅读，享受原生 PDF 查看器的搜索、缩放和笔记功能，同时保持原始文件位置不变。

相比其他笔记插件，Desktop Shelf 的特色在于“零复制”机制，它不移动或复制 PDF 文件，仅建立索引，从而节省存储空间。此外，它支持多 Vault 共享同一书库目录，通过 `Catalog.json` 同步监控文件夹列表，避免重复配置。插件还会自动处理 ISBN-10 与 ISBN-13 的等价性，确保同一本书的不同副本只显示一次，并在封面缺失时自动使用 PDF 首页作为占位图。

使用前需注意，该插件仅支持桌面版 Obsidian，且要求版本不低于 1.14.2 以支持外部文件路径。它依赖本地文件系统路径，因此不适合需要跨设备同步阅读或依赖云端 PDF 服务的用户。在线元数据获取功能默认关闭，若需自动下载封面和元数据，需手动开启。此外，清除书库会永久删除缓存的封面和预览，但不会删除原始 PDF 文件，操作前请确认备份需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


