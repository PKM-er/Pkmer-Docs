---
uid: 1796981856551000
title: "Obsidian 插件：HTML Read and Edit"
tags: ["编辑工具", "文件管理", "效率工具", "obsidian插件"]
description: "在仓库中打开 .html 和 .htm 文件：查看渲染后的页面、编辑代码，并用 ![[file.html]] 将页面嵌入笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HTML Read and Edit

> [!Note] 插件名片
> - 插件名称：HTML Read and Edit
> - 插件作者：shreyas
> - 插件说明：在仓库中打开 .html 和 .htm 文件：查看渲染后的页面、编辑代码，并用 ![[file.html]] 将页面嵌入笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/shreyasdamase/obsidian-html-viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?html-read-edit)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/shreyasdamase/obsidian-html-viewer/master/README.md)



## 概述

HTML Read and Edit 解决了 Obsidian 原生无法直接查看和编辑 `.html` 文件的问题。它将 HTML 文件提升为库中的一等公民，允许你直接打开文件查看渲染后的页面，包括样式、SVG 图表和脚本效果。通过简单的铅笔按钮切换，你可以立即在渲染视图和源代码视图之间来回转换，无需离开 Obsidian 即可修改代码并实时预览变化。

典型的使用场景包括管理工程图纸或交互式数据看板。例如，你可以将用 SVG 和 JavaScript 构建的复杂工程图保存在笔记旁，直接打开查看细节，而不必切换到浏览器。另一个例子是保存网页报告或交互式计算器，你可以直接在笔记中嵌入这些页面，利用滑块和按钮与内容互动，就像在浏览器中一样自然，且无需启动外部服务器。

相比其他同类插件，该插件的核心特色在于其安全的沙箱机制和灵活的嵌入方式。每个页面都在隔离的沙箱中运行，确保无法访问你的 Vault 数据或 Obsidian 核心功能，同时插件本身不发起任何网络请求，保护隐私。此外，它支持在笔记中通过 `![[file.html]]` 语法内联嵌入页面，或者使用 `html-preview` 代码块直接展示 HTML 内容，让富媒体内容与纯文本笔记无缝融合。

使用前需注意，同一时间只能有一个插件处理 `.html` 文件，若已安装其他 HTML 插件需先禁用。该插件不适合需要 HTML 页面与 Vault 数据双向交互的场景，因为沙箱限制了这种通信。如果你主要处理静态文本或不需要在笔记内运行复杂脚本，原生 Markdown 功能可能已足够，此插件更适合有富媒体展示和轻量级交互需求的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


