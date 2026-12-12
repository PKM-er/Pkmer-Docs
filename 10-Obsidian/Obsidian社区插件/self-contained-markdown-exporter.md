---
uid: 1796981852436010
title: "Obsidian 插件：FlatMD - Self Contained Exporter"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "复制或导出 Markdown 笔记，并将本地图片以 Base64 数据 URI 的形式嵌入其中。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：FlatMD - Self Contained Exporter

> [!Note] 插件名片
> - 插件名称：FlatMD - Self Contained Exporter
> - 插件作者：FRXN
> - 插件说明：复制或导出 Markdown 笔记，并将本地图片以 Base64 数据 URI 的形式嵌入其中。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/frxn4f/Obsidian-FlatMD)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?self-contained-markdown-exporter)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/frxn4f/Obsidian-FlatMD/master/README.md)



## 概述

FlatMD 解决 Markdown 笔记在脱离 Obsidian 环境后图片失效的痛点。它的核心功能是将笔记中引用的本地图片自动转换为 Base64 数据 URI，从而生成一个完全自包含的 Markdown 文件。无论是直接复制内容还是导出为独立文件，图片都能随文字一起移动，不再依赖原有的 Vault 路径结构，确保在任何地方打开该文件时图片都能正常显示。

典型场景包括将笔记内容粘贴到博客、论坛或即时通讯软件中，以及备份重要文档以便离线阅读。例如，当你需要分享一篇包含本地截图的技术文档时，使用“Copy note”命令即可将图文混合内容一键复制到剪贴板；或者使用“Export note”生成一个独立的 .md 文件，发送给同事或存档，对方无需安装 Obsidian 也能看到所有图片。

相比其他导出插件，FlatMD 具备精细的解析能力。它能识别 Wiki 和标准 Markdown 两种图片语法，并智能处理尺寸参数：如果原图指定了宽高，插件会生成带有 width 和 height 属性的 HTML img 标签，而非简单的 Markdown 图片语法。此外，它会自动跳过代码块、Frontmatter 中的图片引用，且不下载任何外部 HTTP 图片，确保处理过程安全且精准。

使用前需注意，Base64 编码会使文件大小增加约三分之一，因此插件默认设置了单张图片和文档总大小的上限（分别为 8MB 和 30MB），超出限制的图片将保留原始引用而不嵌入。如果你需要导出包含大量高清图片的笔记，可能需要手动调高这些阈值。此外，该插件不处理笔记间的内部链接或嵌入，仅专注于图片的自包含化，不适合用于需要保留 Vault 内部链接结构的复杂场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


