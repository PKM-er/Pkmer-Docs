---
uid: 1796981845183008
title: "Obsidian 插件：AVIFicator"
tags: ["图片与PDF", "文件管理", "第三方工具集成", "自动化与AI", "obsidian插件"]
description: "使用 ImageMagick 将添加到笔记中的图片转换为 AVIF 格式，并根据笔记标题和日期，通过模板重命名图片。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AVIFicator

> [!Note] 插件名片
> - 插件名称：AVIFicator
> - 插件作者：wflm
> - 插件说明：使用 ImageMagick 将添加到笔记中的图片转换为 AVIF 格式，并根据笔记标题和日期，通过模板重命名图片。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '文件管理', '第三方工具集成', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wflm/obsidian-avificator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?avificator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wflm/obsidian-avificator/master/README.md)



## 概述

AVIFicator 是一款专注于图片格式转换与管理的 Obsidian 插件。它利用 ImageMagick 引擎，在你将 PNG、JPEG、WEBP、HEIC 等常见格式的图片粘贴或拖入笔记时，自动将其转换为体积更小、画质更优的 AVIF 格式。除了格式转换，它还支持基于笔记标题和时间戳的模板化重命名，并能自动更新笔记中的 Markdown 链接或 Wiki 嵌入，确保引用始终有效。

典型的使用场景包括整理大量截图或手机照片。例如，当你将一张 HEIC 格式的手机照片拖入“项目周报”笔记时，插件会立即将其转为 AVIF，并重命名为包含笔记名和精确时间戳的文件名，既节省了存储空间，又让文件命名井然有序。另一个场景是清理隐私数据，插件可以在转换过程中自动剥离图片中的 EXIF 信息（如 GPS 定位），防止敏感元数据随图片一同归档。

与同类插件相比，AVIFicator 的特色在于其安全性与灵活性。它具备智能保护机制，绝不转换动画或分页图片，避免丢失帧或页面；若转换失败，它会保留原图并通知用户，而非直接删除。此外，它特别优化了 Linux Wayland 环境下的拖拽体验，能正确复制仅以 `file:///` 形式粘贴的图片。用户还可以通过状态栏或命令面板，在“转换”、“仅重命名”和“关闭”三种模式间快速切换，灵活控制处理行为。

使用前请注意，该插件强依赖本地安装的 ImageMagick 7，且需确保其构建版本支持 AVIF 写入。它仅处理直接粘贴或拖入当前笔记的图片，通过同步或其他插件进入仓库的图片不受影响。如果你主要依赖云端同步且不需要本地压缩，或者经常处理需要保留原始动画效果的 GIF 文件，此插件可能不是最佳选择，因为它会跳过这些文件的转换。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


