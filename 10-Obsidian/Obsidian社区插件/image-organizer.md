---
uid: 1796981857138000
title: "Obsidian 插件：Image Organizer"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "按笔记文件夹扫描、预览、整理并重命名仓库中的图片，支持一键安全撤销和孤儿文件报告。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Image Organizer

> [!Note] 插件名片
> - 插件名称：Image Organizer
> - 插件作者：Mariano Insaurralde
> - 插件说明：按笔记文件夹扫描、预览、整理并重命名仓库中的图片，支持一键安全撤销和孤儿文件报告。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/marianoinsa/obsidian-image-organizer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?image-organizer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/marianoinsa/obsidian-image-organizer/master/README.md)



## 概述

Image Organizer 旨在解决 Obsidian 库中图片文件命名混乱、存放位置无序的问题。它通过扫描库内所有图片，依据笔记所在的文件夹结构，自动规划并执行图片的移动与重命名。核心功能包括按笔记层级镜像整理、去除数字前缀、规范化文件夹名称，以及为“粘贴的图片”等通用文件名赋予更具描述性的名称，从而让附件管理变得系统化且易于检索。

典型的使用场景包括整理长期积累的笔记库。例如，当你将散落在根目录或临时文件夹中的截图，按照其所在笔记的层级结构（如“大学/人工智能”）自动归类到对应的附件子文件夹中；或者在清理库时，利用其只读的孤儿报告功能，快速找出那些未被任何 Markdown、Canvas 或 HTML 文件引用的冗余图片，以便手动决定删除或保留，而无需担心误删正在使用的资源。

相比同类插件，Image Organizer 最显著的特色是其极致的安全性设计。它强制执行“干跑预览”机制，在执行任何移动前，允许用户逐条审查计划，并明确标记出因 Canvas 文本节点、Excalidraw 绘图或 HTML 标签引用而可能被阻断的图片，确保零静默链接断裂。此外，它提供了一键安全撤销功能，通过事务日志预验证反向移动，确保操作可逆。整个流程完全本地运行，无网络请求，保护隐私。

使用前需注意，该插件要求开启 Obsidian 的“自动更新内部链接”设置，否则无法执行移动操作。它目前仅支持只读报告孤儿图片，不会自动删除文件。因此，如果你希望插件能自动清理未引用图片，或者需要处理非标准格式的图片引用，该插件可能不完全符合需求。此外，首次使用需运行设置向导以检测库结构，适合追求安全、可控整理体验的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


