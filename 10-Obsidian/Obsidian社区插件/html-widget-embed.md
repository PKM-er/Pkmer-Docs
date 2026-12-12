---
uid: 1796981856588000
title: "Obsidian 插件：HTML Widget Embed"
tags: ["编程与脚本", "界面优化", "效率工具", "obsidian插件"]
description: "在笔记中通过 ![[file.html]] 或 html-embed 代码块，将仓库内的本地 HTML 文件以沙盒 iframe 的形式嵌入。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HTML Widget Embed

> [!Note] 插件名片
> - 插件名称：HTML Widget Embed
> - 插件作者：sbk-panda-meow
> - 插件说明：在笔记中通过 ![[file.html]] 或 html-embed 代码块，将仓库内的本地 HTML 文件以沙盒 iframe 的形式嵌入。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mrdongshan/obsidian-html-widget)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?html-widget-embed)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mrdongshan/obsidian-html-widget/master/README.md)



## 概述

HTML Widget Embed 让 Obsidian 笔记能直接渲染 Vault 内的本地 HTML 文件。它将静态网页转化为嵌入笔记的交互式组件，支持运行 JavaScript 代码，解决了 Obsidian 原生仅将 HTML 视为普通文件、无法内联展示交互内容的问题。

适合嵌入自制的交互式图表、分步解释器或小型模拟实验。例如，你可以将复杂的算法演示保存为 HTML，通过 `![[demo.html]]` 直接插入笔记，读者无需打开外部浏览器即可在笔记中操作；也可利用 `html-embed` 代码块指定具体高度，将长路径下的复杂组件精准嵌入文档特定位置。

该插件的核心优势在于高度自适应与安全性。它通过注入测量脚本自动贴合内容高度，避免产生滚动条，且能随窗口缩放重新调整。同时，组件运行在沙盒环境中，无法访问 Obsidian 内部 API 或其他文件，确保笔记数据安全。路径解析复用 Obsidian 链接机制，Vault 迁移或同步时链接不会失效。

请注意，该插件仅支持桌面端，且 HTML 文件必须完全自包含，无法加载相对路径的图片或外部资源。此外，每个组件都是独立文档，单篇笔记中嵌入过多会导致性能下降。如果你需要嵌入依赖外部 CDN 资源或需要移动端支持的网页，此插件并不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


