---
uid: 1796981896297000
title: "Obsidian 插件：Wolai Migration"
tags: ["第三方工具集成", "文件管理", "模板与链接处理", "obsidian插件"]
description: "从一个 HTML ZIP 文件将 Wolai 笔记迁移到 Obsidian，保留页面层级、布局、附件，并支持可解析的链接。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Wolai Migration

> [!Note] 插件名片
> - 插件名称：Wolai Migration
> - 插件作者：Irv
> - 插件说明：从一个 HTML ZIP 文件将 Wolai 笔记迁移到 Obsidian，保留页面层级、布局、附件，并支持可解析的链接。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/irvinfaith/wolai-migration)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wolai-migration)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/irvinfaith/wolai-migration/master/README.md)



## 概述

Wolai Migration 旨在解决 Wolai 导出 HTML 后多维表格数据丢失的问题，实现笔记库的整体迁移。核心功能是将 Wolai 的 ZIP 导出包导入 Obsidian，完整还原页面层级、排版布局及附件，并将原有的页面和块引用转换为 Obsidian 双链，确保数据结构在迁移后依然完整可用。

典型场景适用于希望彻底告别 Wolai 并保留原有工作流的用户。例如，当你的知识库包含大量父子嵌套页面和复杂排版时，插件能确保分栏、折叠块及合并单元格表格在阅读视图中原样呈现；若库中包含多维表格，配合浏览器插件可批量读取记录与视图，将其转化为 Obsidian Bases，让每条记录成为可独立编辑的笔记，支持表格、看板等多种视图切换。

相比仅做文字转换的同类工具，该插件的最大特色在于“体验一致性”。它通过 Obsidian 插件与浏览器扩展协同工作，不仅补齐了导出数据中的数据库缺口，还在导入后提供 wolai 风格的侧栏导航，支持在正文中直接新建子页面、拖动排序，甚至保留模板按钮功能。这种设计让用户无需改变原有操作习惯，即可在 Obsidian 中继续高效管理内容。

使用前需注意，若库中有大量多维表格，需额外安装浏览器插件进行解析，且受限于单批1,000 张表及每表 10,000 条记录的上限，超大库需分批处理。此外，该插件专为从 Wolai 迁移至 Obsidian 设计，不适用于其他笔记软件的数据导入，也不适合仅需简单文本备份而无需保留复杂层级与数据库交互的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


