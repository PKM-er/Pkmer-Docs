---
uid: 1796981848825000
title: "Obsidian 插件：Daily Media Gallery"
tags: ["多媒体", "日历与时间", "文件管理", "obsidian插件"]
description: "在每日笔记中展示磁盘文件夹里的照片和视频，并依据文件元数据中记录的真实拍摄日期进行匹配。所有内容均不会复制到仓库中。 - 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Daily Media Gallery

> [!Note] 插件名片
> - 插件名称：Daily Media Gallery
> - 插件作者：akymaster
> - 插件说明：在每日笔记中展示磁盘文件夹里的照片和视频，并依据文件元数据中记录的真实拍摄日期进行匹配。所有内容均不会复制到仓库中。 - 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['多媒体', '日历与时间', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/akshayaky/daily-media-gallery)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?daily-media-gallery)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/akshayaky/daily-media-gallery/master/README.md)



## 概述

Daily Media Gallery 旨在解决将外部磁盘中的照片和视频按真实拍摄日期归档到 Obsidian 每日笔记中的痛点。它通过读取文件内部的元数据（如 EXIF 或 Apple 创建时间）而非易变的文件系统时间戳，精准匹配媒体文件与对应的日记日期。插件仅在笔记中插入引用代码块，原始媒体文件保留在磁盘原处，无需复制进仓库，既节省了存储空间，又保持了笔记的轻量级。

想象一下，你每天结束工作后打开当天的日记，系统自动在“Media”章节下展示当日拍摄的所有照片和视频缩略图。例如，你可以快速回顾昨天在公园散步时拍下的风景，或者查看上周会议中录制的视频片段。这种基于日期的自动聚合功能，让日记不仅是文字记录，更成为了多媒体生活的索引中心，无需手动整理或拖拽文件。

与同类插件相比，其核心优势在于对“真实拍摄时间”的严谨解析。它优先读取嵌入文件的原始时间数据，并支持时区转换，确保即使文件被复制或同步，日期归属依然准确。此外，它提供了灵活的配置选项，如自定义日期起始时间、限制显示数量及过滤媒体类型。右键菜单还支持从缩略图直接打开对应日期的笔记，甚至可通过注册表集成 Windows 资源管理器，实现从系统层面快速跳转至 Obsidian 日记。

使用前需注意，该插件仅限 Obsidian 桌面版使用，移动端不支持。它读取的是外部文件夹，若媒体库位于 OneDrive 等云端同步盘，可能触发不必要的下载，建议优先使用本地文件夹。此外，HEIC、TIFF 等格式在 Obsidian 中仅显示为可点击的占位符，需调用系统默认应用打开。如果你需要的是将媒体文件物理迁移进 Obsidian 仓库，或者需要复杂的数据库式管理功能，此插件可能并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


