---
uid: 1796981862554000
title: "Obsidian 插件：Load Image"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "把图片粘贴到可配置的文件夹：可以是笔记旁边、相对目录，或者从仓库根目录开始的绝对路径。如果文件夹不存在，会自动创建。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Load Image

> [!Note] 插件名片
> - 插件名称：Load Image
> - 插件作者：kaka
> - 插件说明：把图片粘贴到可配置的文件夹：可以是笔记旁边、相对目录，或者从仓库根目录开始的绝对路径。如果文件夹不存在，会自动创建。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/njuptlzf/obsidian-load-image)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?load-image)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/njuptlzf/obsidian-load-image/master/README.md)



## 概述

Load Image 解决了 Obsidian 默认图片粘贴位置“非黑即白”的痛点。它允许你精确控制粘贴图片的落地位置，支持保存在笔记同级目录、笔记相对路径下的子文件夹，或库根目录下的绝对路径。插件仅在剪贴板包含图片时接管粘贴操作，确保文本和文件粘贴保持原生行为，同时自动创建缺失的文件夹，且绝不覆盖已有同名文件。

典型场景如：你按日期组织笔记，希望截图统一存入当前笔记所在目录的 `assets` 文件夹，而文档插图则集中存放在库根目录的 `/assets/images`。只需在设置中配置相对路径 `./assets` 或绝对路径 `/assets/images`，粘贴时图片便会自动归位。另一场景是批量粘贴多张截图，插件会将它们分别保存并插入独立行，避免链接混乱，适合快速整理会议记录或素材库。

相比同类插件，Load Image 的核心优势在于路径解析的灵活性：以 `./` 或 `../` 开头视为相对笔记位置，以 `/` 开头或无前缀则视为相对库根目录，这种区分消除了路径歧义。此外，它提供图片命名模板，支持 `{date}`、`{timestamp}` 等变量，方便按时间归档；并支持 Markdown 和 Wiki 两种嵌入语法，适配不同用户的笔记习惯。

使用前请注意：若设置路径试图逃逸出库根目录（如从根目录使用 `../x`），插件会报错；同名文件冲突时会自动添加 `-1`、`-2` 后缀而非覆盖。该插件不适合需要复杂图片后处理（如压缩、格式转换）的用户，因为它仅负责存储与链接生成，不包含图像编辑功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


