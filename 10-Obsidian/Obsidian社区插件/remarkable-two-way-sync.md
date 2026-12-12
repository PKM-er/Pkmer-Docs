---
uid: 1796981881347000
title: "Obsidian 插件：reMarkable Two-Way Sync"
tags: ["第三方工具集成", "文件管理", "备份与恢复", "obsidian插件"]
description: "通过 reMarkable 官方云服务，实现你的仓库与 reMarkable 平板之间的双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：reMarkable Two-Way Sync

> [!Note] 插件名片
> - 插件名称：reMarkable Two-Way Sync
> - 插件作者：Raccoon Overlord Dev
> - 插件说明：通过 reMarkable 官方云服务，实现你的仓库与 reMarkable 平板之间的双向同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/raccoon-overlord-dev/obsidian-remarkable-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?remarkable-two-way-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/raccoon-overlord-dev/obsidian-remarkable-sync/master/README.md)



## 概述

reMarkable Two-Way Sync 实现了 Obsidian 库与 reMarkable 平板之间基于官方云的双向同步。其核心优势在于将笔记同步为平板上可编辑的真实笔记本，而非静态 PDF，支持使用 Type Folio 键盘继续修改文本。同时，平板上的手写内容会以 SVG 图片形式导入 Obsidian，高亮标记也能在两端实时同步，确保数字笔记与纸质书写体验的无缝衔接。

典型场景包括：在 Obsidian 中撰写会议记录，同步到平板后利用手写功能补充草图或公式，再同步回库中作为图片嵌入；或者在平板上阅读电子书时进行高亮和批注，这些标记会自动以 Markdown 高亮语法形式返回 Obsidian 笔记中，方便后续整理和检索。

相比仅支持单向导出或生成 PDF 的同类工具，该插件保留了文本的可编辑性，并具备冲突检测机制。当两端同时修改同一笔记时，它不会覆盖数据，而是通过冲突标记保留两个版本供用户手动合并。此外，文件夹结构在两端镜像同步，且支持通过命令行接口触发同步，适合自动化工作流。

需注意该插件目前处于早期版本（0.1.5），仅支持桌面端，且要求 reMarkable Paper Pro 等支持官方云的设备。它不适合需要完全离线同步或依赖第三方云服务的用户。首次同步会修改笔记 Frontmatter，建议先备份库或在小范围测试。若笔记包含大量手写或复杂排版，同步后手写图片位置可能有轻微偏差，且含手写的笔记本无法反向推送回平板，以免破坏原有布局。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


