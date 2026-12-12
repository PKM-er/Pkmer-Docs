---
uid: 1796981856678000
title: "Obsidian 插件：I Have a Rock"
tags: ["zotero", "图片与PDF", "学术与科研", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在侧边栏浏览 Zotero 批注，将其引用到笔记中并附带返回 PDF 的链接，查看和标注 PDF，以及编辑 Zotero 笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：I Have a Rock

> [!Note] 插件名片
> - 插件名称：I Have a Rock
> - 插件作者：David Chang
> - 插件说明：在侧边栏浏览 Zotero 批注，将其引用到笔记中并附带返回 PDF 的链接，查看和标注 PDF，以及编辑 Zotero 笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['zotero', '图片与PDF', '学术与科研', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dodo13114arch/i-have-a-rock)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?i-have-a-rock)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dodo13114arch/i-have-a-rock/master/README.md)



## 概述

I Have a Rock 旨在打通 Zotero 与 Obsidian 之间的数据壁垒，核心功能是让用户直接在 Obsidian 侧边栏浏览 Zotero 中的文献标注。它不仅支持查看 PDF 原文，还能将 Zotero 中的高亮和笔记一键引用到 Obsidian 笔记中，并自动附带指向 PDF 具体位置的链接。此外，用户还可以直接在 Obsidian 内编辑 Zotero 的笔记内容，实现文献管理与知识整理的无缝衔接。

典型场景包括：当你正在撰写论文或读书笔记时，无需频繁切换窗口，只需在侧边栏快速检索 Zotero 中的相关标注，选中后直接插入当前笔记，并保留对原始 PDF 页面的反向链接。另一个场景是即时批注，你可以直接在 Obsidian 打开的 PDF 视图上进行标记，这些修改会同步回 Zotero，确保你的阅读记录始终集中管理，避免数据分散。

相比其他仅做数据同步的插件，I Have a Rock 的独特之处在于其“本地化”与“双向交互”。它仅通过本地 API 连接本机的 Zotero，不经过互联网，隐私安全性极高。同时，它允许直接读取 Zotero 的数据文件夹以显示 PDF 和标注图片，这种直接的文件访问方式确保了加载速度。其特色不仅在于“搬运”数据，更在于提供了一个在 Obsidian 内直接操作 Zotero 资源的完整工作流。

使用前需注意，该插件强依赖 Zotero 10 版本，且必须在 Zotero 设置中开启“Local API”功能，否则无法建立连接。插件会读取 Zotero 数据文件夹中的存储文件以显示 PDF，因此请确保 Zotero 数据目录未被移动或加密。如果你主要使用 Zotero 的云端同步功能且不希望本地文件被插件直接读取，或者你的工作流完全不涉及 PDF 原文的频繁查阅与引用，那么此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


