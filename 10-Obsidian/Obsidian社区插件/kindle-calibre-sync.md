---
uid: 1796981859517000
title: "Obsidian 插件：Kindle Calibre Sync"
tags: ["第三方工具集成", "学习与教育", "文件管理", "效率工具", "obsidian插件"]
description: "同步 Kindle 高亮到 Calibre，还能把 EPUB 电子书和你的笔记并排对照阅读。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Kindle Calibre Sync

> [!Note] 插件名片
> - 插件名称：Kindle Calibre Sync
> - 插件作者：Fedor Kupryakov
> - 插件说明：同步 Kindle 高亮到 Calibre，还能把 EPUB 电子书和你的笔记并排对照阅读。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '学习与教育', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/divohub/kindle-calibre-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?kindle-calibre-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/divohub/kindle-calibre-sync/master/README.md)



## 概述

Kindle Calibre Sync 旨在打通 Kindle 阅读数据与 Obsidian 笔记库及 Calibre 书库之间的壁垒。它能够将 Kindle 上的划线、高亮及个人笔记自动同步至 Obsidian，生成带有精确位置链接的 Markdown 笔记。同时，插件深度集成 Calibre，自动匹配书籍元数据，并将非 EPUB 格式自动转换为 EPUB，确保笔记中的链接能直接指向书籍内的具体段落，实现阅读与笔记管理的无缝衔接。

想象你正在阅读一本 Kindle 电子书，对某段文字做了标记。连接设备或导入导出文件后，插件会自动解析这些标记，在 Obsidian 中创建或更新对应的书籍笔记。当你点击笔记中的高亮链接时，Obsidian 会立即在侧边栏打开嵌入式阅读器，精准滚动至该句原文，并高亮显示。这种“边读边记”的交互方式，特别适合需要频繁回顾原文、整理读书笔记或进行文献综述的用户，无需在多个应用间反复切换。

相比其他仅做文本导入的插件，该工具的核心优势在于其强大的格式兼容性与离线能力。它无需依赖 Python 环境，即可处理从旧版 USB 模式的 `My Clippings.txt` 到新版 MTP 固件的数据库文件，甚至支持 Kindle 桌面/移动端导出的 HTML 文件。此外，它具备智能去重机制，能合并同一位置的多次编辑记录，并自动修复历史遗留的混乱笔记。对于没有 EPUB 版本的书籍，它能调用 Calibre 自动转换，确保链接始终有效，这在同类插件中较为少见。

使用前需注意，该插件仅限桌面端 Obsidian 使用，且要求本地已安装 Calibre 并配置好书库路径。同步或转换过程中，建议关闭 Calibre 桌面客户端，以避免数据库文件被锁定导致写入失败。如果你主要使用移动端 Obsidian，或者不需要与 Calibre 联动、仅希望简单导出划线文本，那么这款插件可能过于复杂，轻量级的纯文本导入插件或许更合适。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


