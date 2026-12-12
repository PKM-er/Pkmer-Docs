---
uid: 1796981857080000
title: "Obsidian 插件：Image Icons"
tags: ["界面优化", "文件管理", "图片与PDF", "obsidian插件"]
description: "在文件浏览器和标签页标题中，你可以使用仓库里的任意图片作为任何文件或文件夹的图标。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Image Icons

> [!Note] 插件名片
> - 插件名称：Image Icons
> - 插件作者：pesstudios
> - 插件说明：在文件浏览器和标签页标题中，你可以使用仓库里的任意图片作为任何文件或文件夹的图标。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '文件管理', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pesstudios/image-icons)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?image-icons)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pesstudios/image-icons/master/README.md)



## 概述

Image Icons 允许你将库中任意图片设为文件、文件夹或标签页的图标，突破了传统插件仅支持图标包或表情符号的限制。它支持在文件资源管理器、标签页头部以及笔记内的 Callout 和 Admonition 标题中显示自定义图像。无论是人物照片、书籍封面还是项目 Logo，都能直接作为视觉标识，让文件浏览和阅读体验更具个性化和辨识度。

典型场景包括整理人物笔记或项目管理：例如，在“客户档案”文件夹中，你可以将对应的公司 Logo 设为文件夹图标，在文件树中一眼识别；或者在“团队介绍”笔记中，将每位成员的照片设为其个人笔记的图标。此外，在撰写包含多个引用块的文档时，利用 Callout 图标功能，可以为不同来源的引用添加独特的图片标识，增强内容的视觉层次感。

与同类图标插件相比，其核心优势在于使用真实图片而非抽象符号，且与 Iconize 插件完美兼容：当文件设置了图片图标时，自动隐藏 Iconize 图标，避免视觉冲突。它支持多种图像格式，且图标链接基于标准 Markdown 嵌入，重命名或移动图片时链接会自动更新。对于文件夹，它遵循流行的 Folder Note 约定，将图标信息存储在文件夹笔记的 Frontmatter 中，便于版本控制和同步。

使用前需注意，图片选择器会读取库内文件列表以提供缩略图，但不会上传或存储该列表。该插件不适合需要动态视频图标或复杂动画效果的用户，因为它仅支持静态图像格式。此外，若你依赖 Frontmatter 进行严格的数据结构化存储，需知晓笔记图标会占用一个属性字段。插件本身不发起网络请求，除非你手动设置了网络图片 URL，此时图片将从网络加载。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


