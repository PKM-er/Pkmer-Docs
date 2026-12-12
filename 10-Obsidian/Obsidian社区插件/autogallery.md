---
uid: 1796981845120000
title: "Obsidian 插件：AutoGallery"
tags: ["图片与PDF", "自动化与AI", "样式与美化", "obsidian插件"]
description: "自动整理笔记中的图片和说明文字。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AutoGallery

> [!Note] 插件名片
> - 插件名称：AutoGallery
> - 插件作者：Jasper Hwang
> - 插件说明：自动整理笔记中的图片和说明文字。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '自动化与AI', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jh0531/obsidian-autogallery)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?autogallery)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jh0531/obsidian-autogallery/master/README.md)



## 概述

AutoGallery 旨在解决 Obsidian 笔记中图片排版繁琐的问题，核心功能是将连续的图片自动排列成整齐的画廊行，并支持文字环绕。它通过解析图片说明中的参数或预设模板来控制布局，无需手动修改 Markdown 链接或存储像素尺寸。这种机制使得图片排版既灵活又可逆，关闭插件后笔记即可恢复原生渲染状态，非常适合制作插图笔记、作品集或需要打印的文档。

典型场景如制作教程或产品手册时，你可以将多张步骤截图连续写入，它们会自动对齐成等高的一行；若需突出某张细节图，只需在图片间插入文本或使用特定标记将其独立成行。此外，对于单张图片，插件会根据其宽高比自动调整宽度，并允许通过拖拽右下角手柄微调大小，实现图文混排的流畅阅读体验，无需反复调整代码。

相比同类排版插件，AutoGallery 的特色在于其“基于源文件”的分组逻辑和可导出的布局模板。它支持通过 `ag:` 前缀的参数精细控制每行图片数量、裁剪比例及浮动方式，且优先级规则清晰：图片参数高于模板，模板高于全局设置。这种设计让复杂版式可复用，同时保持了 Markdown 源码的简洁性，避免了因插件导致的格式混乱。

使用前需注意，该插件并非像素级画布或图片编辑器，不适合需要复杂图层合成或精确像素定位的需求。它主要服务于阅读视图和 PDF 导出场景，若你的工作流重度依赖代码块内的图片展示或特殊容器（如表格内）的极端排版，可能需评估其兼容性限制。建议先熟悉其核心概念，如分组规则和宽度路由，以充分利用其自动化排版能力。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


