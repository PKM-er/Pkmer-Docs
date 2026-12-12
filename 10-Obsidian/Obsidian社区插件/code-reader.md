---
uid: 1796981847374004
title: "Obsidian 插件：Code Reader"
tags: ["编程与脚本", "文件管理", "效率工具", "obsidian插件"]
description: "以只读方式打开代码和纯文本文件（如 py、js、json 和 yaml），在识别出语言时提供语法高亮。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Code Reader

> [!Note] 插件名片
> - 插件名称：Code Reader
> - 插件作者：olegg90
> - 插件说明：以只读方式打开代码和纯文本文件（如 py、js、json 和 yaml），在识别出语言时提供语法高亮。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编程与脚本', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/olegg90/obsidian-code-reader-plg)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?code-reader)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/olegg90/obsidian-code-reader-plg/master/README.md)



## 概述

Code Reader 允许在 Obsidian 中直接以只读模式打开 Python、JavaScript、JSON 等代码及纯文本文件，并自动提供语法高亮。它解决了 Obsidian 原生无法直接查看代码文件的问题，让你无需切换外部编辑器即可在笔记旁快速查阅配置或脚本。该插件基于 CodeMirror 6 构建，支持行号、代码折叠和文件内搜索，阅读体验接近专业编辑器。

典型场景包括在整理项目文档时，直接点击文件资源管理器中的 `config.yaml` 或 `script.py` 查看内容，无需离开 Obsidian 窗口。例如，当你在笔记中引用某个 Python 脚本的逻辑时，可以立即在侧边标签页打开该文件对照阅读，保持上下文连贯。这种即时查看能力对于频繁需要在文档与代码间切换的用户非常实用。

相比其他通过 Markdown 视图强行渲染代码文件的插件，Code Reader 拥有独立的视图层，代码内容不经过 Markdown 解析器或笔记索引，因此不会将注释误识别为标题，也不会影响笔记性能。它严格隔离代码与笔记，避免冲突，且支持桌面和移动端（特别是 Android），无需 Node.js 依赖。此外，它能处理 UTF-8 以外的遗留编码，并在面对超大文件时通过限制初始加载量来保持滚动流畅。

使用前需注意，该插件默认仅支持只读，若需简单编辑需在设置中手动开启“Allow editing”，且编辑功能仅支持 UTF-8 编码和单一换行符的文件。它不适合用于编写或深度调试代码，因为缺乏自动补全、Lint 检查等高级功能。此外，以点开头的隐藏文件（如 `.env`）、无扩展名文件（如 `Dockerfile`）以及通过嵌入语法引用的文件均无法打开。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


