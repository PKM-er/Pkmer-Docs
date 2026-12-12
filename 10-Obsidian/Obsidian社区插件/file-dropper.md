---
uid: 1796981852156000
title: "Obsidian 插件：File Dropper"
tags: ["文件管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "把电脑里的文件拖进笔记，就能插入一个指向文件原位置的点击链接，而不会把文件复制进仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：File Dropper

> [!Note] 插件名片
> - 插件名称：File Dropper
> - 插件作者：A B
> - 插件说明：把电脑里的文件拖进笔记，就能插入一个指向文件原位置的点击链接，而不会把文件复制进仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/au2mater/obsidian-filedropper)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?file-dropper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/au2mater/obsidian-filedropper/master/README.md)



## 概述

File Dropper 旨在解决 Obsidian 默认将拖入文件复制进仓库导致的存储冗余问题。它的核心功能是将外部文件直接转换为指向其原始位置的超链接，而非在库中创建副本。当你从资源管理器或 Finder 拖入文件时，插件会插入一个可点击的 `file:///` 链接，点击即可用系统默认应用打开原文件。对于库内文件，则生成符合你设置的标准 Obsidian 链接。这种机制确保了笔记与外部资源保持轻量连接，避免了不必要的文件占用。

典型场景包括管理大型文档或媒体文件。例如，当你需要引用电脑下载目录中的 PDF 报告时，直接拖入笔记即可生成链接，无需将几百兆的文件复制进 Vault。另一个例子是整理多份外部资料，你可以一次性拖入多个文件，插件会自动为每个文件生成独立的一行链接，方便快速跳转查阅，同时保持笔记库的整洁与轻量。

相比同类插件，File Dropper 提供了灵活的“混合模式”。如果你偶尔确实需要保留副本，只需在拖入时按住 Ctrl（Windows）或 Option（macOS），插件就会执行标准的复制嵌入操作，图片、音频、视频和 PDF 会被正常嵌入，其他文件则生成链接。此外，它智能处理路径中的特殊字符，确保包含空格或括号的文件名依然可读且链接有效，且全程无网络请求，完全本地运行。

需要注意的是，该插件仅支持桌面端，移动端因缺乏文件路径概念而无法使用。另外，生成的 `file:///` 链接依赖于文件在特定计算机上的绝对路径，若文件移动或路径变更，链接将失效；对于同步文件夹（如 OneDrive），只要各设备路径一致即可正常访问。如果你希望完全离线且路径固定的笔记环境，或者主要使用移动端，此插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


