---
uid: 1796981888074001
title: "Obsidian 插件：Text Versioning"
tags: ["文字处理", "编辑工具", "备份与恢复", "obsidian插件"]
description: "在同一个笔记中，创建、预览并提交所选文本片段的多个版本——此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Text Versioning

> [!Note] 插件名片
> - 插件名称：Text Versioning
> - 插件作者：Devin Newby
> - 插件说明：在同一个笔记中，创建、预览并提交所选文本片段的多个版本——此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '编辑工具', '备份与恢复', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/devinnewbyart/Obsidian-Text-Versioning)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?text-versioning)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/devinnewbyart/Obsidian-Text-Versioning/master/README.md)



## 概述

Text Versioning 专为写作场景设计，允许你在同一笔记内为选中的文本段落创建、预览并提交多个替代版本。核心功能在于无需复制笔记或创建重复文件，即可在保持当前正文不变的前提下，将其他版本的文字存储在插件的数据文件中。通过点状下划线标识版本化段落，你可以直观地管理同一处文字的多种表达方式，实现版本间的快速切换与对比。

典型使用场景包括小说创作中的情节推敲或学术写作中的句式优化。例如，当你写出一段对话后，想尝试另一种更含蓄的表达，只需选中该段落执行创建版本命令，直接在笔记中修改文字并保存草稿。此时，原始文本被保留，新文本成为备选版本。你可以悬停或点击预览新写法，若满意则双击提交替换原文；若不满意，直接离开即可恢复原状，整个过程无需手动备份或复制粘贴。

相比同类插件，Text Versioning 的特色在于其非侵入式的版本管理机制。它不依赖外部文件，而是将非活动版本存储在独立的 data.json 中，确保笔记本身的 Markdown 结构保持整洁。插件提供了实时的悬停预览和箭头键循环浏览功能，让你能在不离开编辑器的情况下流畅比较不同版本。此外，它支持对已保存版本的直接编辑，并在笔记重命名时自动保留版本记录，避免了因文件移动导致的版本丢失问题。

使用前需注意，该插件要求 Obsidian 1.8.7 及以上版本，且所有非活动版本数据仅存在于 data.json 文件中，因此备份库时务必包含该文件。它不适合需要复杂分支合并、历史时间线回溯或多人协作的版本控制需求，主要服务于个人写作中的局部文本迭代。若在笔记末尾创建版本，插件会自动添加一个换行符以避免输入冲突，需点击该空行继续普通编辑。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


