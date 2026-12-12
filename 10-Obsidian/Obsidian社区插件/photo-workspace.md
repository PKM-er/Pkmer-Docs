---
uid: 1796981847502008
title: "Obsidian 插件：Coherence Photo"
tags: ["图片与PDF", "文件管理", "编辑工具", "obsidian插件"]
description: "给本地照片打标签、评分，并管理可移植的图片元数据；支持浏览文件夹，以及编辑和导出图片。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Coherence Photo

> [!Note] 插件名片
> - 插件名称：Coherence Photo
> - 插件作者：coherence-wizard
> - 插件说明：给本地照片打标签、评分，并管理可移植的图片元数据；支持浏览文件夹，以及编辑和导出图片。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '文件管理', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/coherence-wizard/photo-workspace)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?photo-workspace)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/coherence-wizard/photo-workspace/master/README.md)



## 概述

Coherence Photo 将 Obsidian 的本地文件优先理念引入照片管理，核心在于把标签、嵌套标签和评分直接写入 JPEG、PNG 等图片文件的元数据中。它不依赖专有数据库，而是通过 ExifTool 更新文件属性，确保你投入的整理工作随照片本身迁移，而非被锁定在特定软件内。插件提供缩略图浏览、基础编辑及导出功能，让你能在现有文件夹结构上直接操作，无需改变原有的目录习惯。

典型场景包括快速整理旅行照片或建立个人图库。例如，你可以用键盘方向键切换照片，按 T 键输入标签，用 1-5 键快速评分，通过逗号分隔多个新标签，用斜杠创建层级结构。完成标记后，按 Enter 保存并自动跳转下一张。这种键盘优先的工作流极大提升了批量处理效率，适合需要频繁筛选和分类大量图片的用户，让整理过程流畅且专注。

相比同类插件，其最大特色是元数据的可移植性与本地化。标签和评分嵌入文件内部，即使停止使用该插件，数据依然保留在图片中，可被其他支持 XMP 或 EXIF 的应用读取。插件还维护一个可重建的本地索引以加速浏览，并提供可选的 XMP 边车文件支持。此外，它内置了曝光、对比度、白平衡等基础调整工具，以及“自动色调”功能，所有处理均在本地完成，无需连接云端或远程 AI 服务，保护隐私的同时保持轻量。

使用前需注意，该插件目前处于 Beta 测试阶段，且依赖 Python 3.10+ 和 ExifTool 两个外部工具，需手动安装并配置路径。它不支持自动下载依赖，也不适合需要高级修图（如复杂蒙版、图层混合）或依赖云端同步的用户。若你的照片格式不在支持列表（JPEG, PNG, TIFF, WebP）内，或希望完全自动化处理而无需手动干预，此插件可能无法满足需求。建议先小范围测试，确认工作流符合预期后再全面启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


