---
uid: 1796981846936006
title: "Obsidian 插件：Citation Preview"
tags: ["学术与科研", "界面优化", "文字处理", "obsidian插件"]
description: "在页面预览中，利用同一笔记内的编号参考文献，预览数字引用组。 - 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Citation Preview

> [!Note] 插件名片
> - 插件名称：Citation Preview
> - 插件作者：dengchuangwu
> - 插件说明：在页面预览中，利用同一笔记内的编号参考文献，预览数字引用组。 - 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '界面优化', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lyingtree/citation-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?citation-range-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lyingtree/citation-preview/master/README.md)



## 概述

Citation Preview 解决了在 Obsidian 中预览成组数字引用的难题。它允许你将正文中的 `[1, 3, 5]` 或 `[1–10]` 等引用标记显示为蓝色链接，鼠标悬停时，会通过原生的 Page preview 弹窗一次性展示所有对应的参考文献。该插件直接在内存中组装引用条目，无需为每组引用单独创建复杂的块链接，从而简化了笔记维护工作。

典型场景适用于依赖本地文献列表的学术研究或 AI 辅助写作。例如，当 AI 助手生成带有编号引用的笔记时，你可以直接悬停查看 `[3, 1–3]` 对应的具体文献内容，而无需手动跳转。在 Live Preview 模式下，按住 Ctrl（Windows/Linux）或 Command（macOS）即可触发预览，点击则能直接导航至具体的参考文献条目，实现流畅的阅读与检索体验。

与 ZotLit 或 Citation Suite 等依赖 Zotero 数据库或外部 `.bib` 文件的插件不同，Citation Preview 专注于解析当前 Markdown 笔记内的本地参考文献。它支持主参考文献（`^ref-1`）和补充参考文献（`^sref-1`）的独立管理，即使编号相同也不会混淆。此外，插件具备智能识别能力，能在未设置锚点的情况下，根据文档结构自动匹配最近的参考文献列表，无需额外配置即可工作。

使用前需确保笔记格式规范，参考文献需使用 `^ref-1` 等特定锚点标识，或启用纯数字识别功能。该插件不适合需要跨笔记引用、依赖 Zotero 库管理或处理复杂 CSL 格式的用户。所有预览和导航均在本地运行，不依赖网络或 AI 服务，但要求参考文献必须位于同一笔记文件中，无法预览外部数据库中的文献。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


