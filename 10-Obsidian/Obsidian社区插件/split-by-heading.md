---
uid: 1796981886308003
title: "Obsidian 插件：Split by Heading"
tags: ["文件管理", "编辑工具", "效率工具", "obsidian插件"]
description: "将笔记按标题拆分为独立笔记，并在原笔记中保留反向链接。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Split by Heading

> [!Note] 插件名片
> - 插件名称：Split by Heading
> - 插件作者：siulved54
> - 插件说明：将笔记按标题拆分为独立笔记，并在原笔记中保留反向链接。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/perezamadorluisenrique-gif/split-by-heading)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?split-by-heading)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/perezamadorluisenrique-gif/split-by-heading/master/README.md)



## 概述

Split by Heading 旨在解决长笔记难以独立管理的问题，核心功能是将单篇笔记按标题层级拆分为多篇独立笔记。它支持选择特定标题级别进行批量拆分，或仅拆分光标所在章节，拆分后源笔记中对应位置会保留链接或嵌入，方便回溯。此外，它还提供了反向合并功能，可将分散的笔记重新整合回源文件，并支持在合并后自动清理原文件，实现笔记结构的灵活重组。

典型场景包括整理长篇教程或会议记录。例如，当你有一篇包含多个大章节的技术文档，希望将每个章节独立出来以便单独编辑或分享时，只需选择一级标题即可快速拆分。另一个场景是项目复盘，将不同模块的笔记合并回主文档以生成完整报告，合并操作支持撤销，确保数据安全性。

相比同类插件，其特色在于双向操作的可逆性与安全性。拆分和合并均视为单步编辑操作，支持一键撤销，且若文件在创建过程中发生变更，插件会中止操作以避免数据损坏。它还能智能处理文件名冲突，自动添加序号，并保留 Front Matter 和代码块不受影响，确保元数据完整性。

使用前需注意，其他笔记中指向源笔记特定标题或块 ID 的链接不会被自动重写，需手动更新。若将拆分后的笔记移至不同文件夹，内部相对 Markdown 链接也会失效，但 Wikilink 链接保持正常。该插件不适合需要频繁跨文件夹移动且依赖大量相对路径链接的场景，也不支持自动重写外部链接，适合注重结构化管理且链接体系以 Wikilink 为主的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


