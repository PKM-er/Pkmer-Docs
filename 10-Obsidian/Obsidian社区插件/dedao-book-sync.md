---
uid: 1796981849375000
title: "Obsidian 插件：Dedao Book Sync"
tags: ["第三方工具集成", "文件管理", "学习与教育", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dedao Book Sync

> [!Note] 插件名片
> - 插件名称：Dedao Book Sync
> - 插件作者：曹猛
> - 插件说明：
> - 插件分类：['第三方工具集成', '文件管理', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/leschamy4-del/obsidian-dedao-book-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dedao-book-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/leschamy4-del/obsidian-dedao-book-sync/master/README.md)



## 概述

Dedao Book Sync 旨在解决得到电子书划线与笔记无法直接融入 Obsidian 工作流的问题。它通过官方开放接口，将你在得到大脑中的划线内容及个人批注，自动转换为结构化的 Markdown 笔记。插件遵循“一书一文件夹、一线一笔记”的原则，确保每条划线都拥有独立的文件，并自动附带日期、序号及摘要作为文件名，同时保留稳定的唯一标识符，方便后续检索与管理。

想象你刚读完《纳瓦尔宝典》，书中多处划线引发了你的思考。启用该插件后，这些划线会自动整理到“纳瓦尔宝典”专属文件夹中。每条划线生成一个独立文件，其中不仅包含原文，还专门设有“💭 我的想法”区块，精准收录你在 App 中手写的批注。这种结构让你能迅速回顾特定章节的感悟，无需在海量笔记中翻找，实现了从碎片化阅读到系统化知识沉淀的无缝衔接。

相比其他同步工具，该插件具备独特的“自动书籍发现”能力，能通过数据流自动识别所有含划线的书籍，即使新书未被列表接口收录也能同步。此外，它采用本地优先策略，划线数据先存入本地仓库，写入笔记时不消耗 API 配额，且仅在内容变化时更新文件。内置的独立定时器提供八档间隔选择，配合断点续传与限流保护机制，确保同步过程稳定高效，互不干扰。

使用前需确保你拥有得到大脑 OpenAPI 的凭据，并建议在设置中完成初始配置。该插件专注于将得到内容同步至本地 Vault，所有数据仅存储在本地，无遥测或第三方上传。然而，它并不适合那些希望将笔记同步回得到 App 或需要跨平台（如微信读书）统一管理划线的用户。若你仅依赖得到 App 内的阅读体验，无需将笔记导出至 Obsidian，则无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


