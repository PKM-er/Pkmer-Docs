---
uid: 1796981879109000
title: "Obsidian 插件：Project Versioning"
tags: ["文件管理", "备份与恢复", "效率工具", "obsidian插件"]
description: "创建完整或部分项目快照，对比不同版本，并审计变更，无需依赖 Git 或外部工具。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Project Versioning

> [!Note] 插件名片
> - 插件名称：Project Versioning
> - 插件作者：Michael Perlitz
> - 插件说明：创建完整或部分项目快照，对比不同版本，并审计变更，无需依赖 Git 或外部工具。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '备份与恢复', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mikeperl/obsidian-project-versioning)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?project-versioning)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mikeperl/obsidian-project-versioning/master/README.md)



## 概述

Project Versioning 专为不想接触 Git 的用户设计，提供无需外部依赖的项目级版本管理。它通过创建完整的 ZIP 快照来记录 Vault 或指定文件夹的状态，并自动对比相邻版本，清晰展示文件的新增、修改、删除及重命名情况。对于文本文件，插件能生成行级差异报告，让你直观了解具体改动内容，从而在 Obsidian 内部构建可审计、可追溯的项目历史。

典型场景适用于需要定期备份写作素材或管理多文档项目的用户。例如，在整理长篇笔记时，你可以先创建基线快照，随后进行大规模结构调整，再运行一次归档。插件会立即生成对比报告，指出哪些段落被修改或哪些文件被移动，帮助你确认改动无误。此外，若需清理磁盘空间，你可以利用保留策略预览并删除旧快照，同时保留最新的完整备份，避免手动整理文件的繁琐。

相比依赖 Git 或外部脚本的方案，该插件完全内置于 Obsidian，无需安装 Python 或配置命令行工具。其特色在于支持“选择性快照”，默认保留 Markdown 文件，但可排除大型媒体、PDF 及 Obsidian 配置数据，从而生成更轻量且聚焦内容的备份。插件还具备智能去重功能，能自动识别并移除连续重复的快照，并在同一 Vault 中支持多个独立版本化项目，互不干扰，适合复杂工作流。

需要注意的是，该插件仅限桌面端使用，且选择性快照并非完整备份，被排除的文件无法从 ZIP 中恢复。它不适合需要精细控制每个文件历史、频繁回滚单个文件，或依赖 Git 协作功能的场景。如果工作流高度依赖代码仓库或需要多人实时协作，建议仍使用专业版本控制系统。此外，首次使用需手动配置项目源文件夹，且存储路径不能与源文件夹重叠，配置时需留意路径验证提示。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


