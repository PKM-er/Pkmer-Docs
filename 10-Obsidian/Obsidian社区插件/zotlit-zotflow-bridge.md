---
uid: 1796981897745000
title: "Obsidian 插件：ZotLit + ZotFlow Bridge"
tags: ["zotero", "学术与科研", "图片与PDF", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将 ZotLit 和 ZotFlow 整合在一起，支持 Zotero 7 的 PDF 拖拽转笔记、行内引用悬浮窗、独立子笔记深度滚动、深度链接复制以及语义颜色快捷键。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ZotLit + ZotFlow Bridge

> [!Note] 插件名片
> - 插件名称：ZotLit + ZotFlow Bridge
> - 插件作者：asstrole
> - 插件说明：将 ZotLit 和 ZotFlow 整合在一起，支持 Zotero 7 的 PDF 拖拽转笔记、行内引用悬浮窗、独立子笔记深度滚动、深度链接复制以及语义颜色快捷键。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['zotero', '学术与科研', '图片与PDF', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/asstrole/obsidian-zotlit-zotflow-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?zotlit-zotflow-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/asstrole/obsidian-zotlit-zotflow-bridge/master/README.md)



## 概述

ZotLit + ZotFlow Bridge 旨在解决 Zotero 7 与 Obsidian 之间数据交互割裂的问题，核心功能是将 ZotLit 的本地文献浏览与 ZotFlow 的双向同步无缝整合。它允许用户在 Obsidian 内直接处理 Zotero 7 的 PDF 高亮与引用，实现从 PDF 阅读器到笔记的拖拽、复制粘贴，并生成可同步回 Zotero 的真实标注数据，从而构建一个统一的研究环境。

典型场景如：当你在 ZotFlow 嵌入的 PDF 阅读器中选中一段文字时，可直接将其拖入旁边的 Obsidian 笔记，系统会自动插入带有页码和坐标的高亮标记，并生成可点击的 PDF 链接；或者，当你在笔记中点击 `(Author, Year, p. X)` 格式的引用时，会弹出操作栏，一键打开对应 PDF 页面、查看文献概览或复制深层链接，无需切换软件。

相比同类插件，其特色在于深度整合了 Zotero 7 的原生数据结构，支持独立子笔记标签页的模糊标题定位滚动，确保即使标注被 HTML 标签包裹也能精准跳转。此外，它引入了语义颜色分类系统，通过快捷键或悬浮色块快速标记文本，并修复了 OneNote 损坏的 Zotero 链接，同时支持播放 Zotero 中的音频附件和 HTML 快照，避免了阅读器崩溃。

使用前需注意，该插件依赖 ZotLit 和 ZotFlow 两个基础插件，且最佳体验需搭配 Zotero 7 桌面端的 Taxonomy Note-Taker 插件以实现颜色同步。它不适合仅使用 Zotero 6 或不需要在 Obsidian 内直接操作 PDF 标注的用户，若你只需简单的文献导入而不涉及双向同步和深度交互，此插件可能过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


