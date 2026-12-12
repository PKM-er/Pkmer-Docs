---
uid: 1796981852675000
title: "Obsidian 插件：Folder Forge"
tags: ["文件管理", "效率工具", "编辑工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Folder Forge

> [!Note] 插件名片
> - 插件名称：Folder Forge
> - 插件作者：gowntn
> - 插件说明：
> - 插件分类：['文件管理', '效率工具', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gowntn/obsidian-folder-forge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?folder-forge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gowntn/obsidian-folder-forge/master/README.md)



## 概述

Folder Forge 是一款旨在解决 Obsidian 库中手动创建大量文件夹和笔记效率低下的插件。它的核心功能是允许用户通过粘贴缩进文本或名称列表，一键批量生成对应的文件夹树结构和 Markdown 笔记。插件基于 Obsidian Vault API 构建，生成的文件会立即出现在文件资源管理器中，无需重启应用。它支持四种输入模式，能够自动识别层级关系，将带有子项的节点转换为文件夹，将叶子节点转换为笔记，极大地简化了库结构的初始化过程。

典型使用场景包括快速搭建项目目录或规划日记结构。例如，当你需要建立一个包含文档和代码子目录的项目时，只需在插件输入框中粘贴类似“ProjectA”、“Docs”、“readme”的缩进文本，插件便会自动生成 `ProjectA/Docs/readme.md` 等文件。另一个场景是创建年度日记，粘贴“Journal”、“2026”、“January”等层级文本，即可瞬间生成 `Journal/2026/January.md` 等笔记，省去了逐个新建文件的繁琐步骤。

相比同类插件，Folder Forge 的特色在于其灵活的模板系统和预设管理。它允许为不同层级的文件夹指定不同的内容模板，并支持在文件名和路径中使用日期、时间等占位符进行动态替换。此外，插件支持将当前的目录结构和配置保存为普通的 Markdown 预设笔记，方便复用。它还提供了“单笔记创建”功能，允许从树状结构中单独创建某个笔记及其缺失的父级文件夹，而不是必须一次性生成整个树，这种细粒度的控制对于维护大型库非常有用。

使用前需注意，该插件主要面向批量结构化创建，不适合用于频繁修改单个文件内容的场景。如果库中已存在同名文件，插件会根据设置询问、跳过或覆盖，建议提前确认冲突策略。此外，预设功能依赖于特定的 Markdown 笔记格式，若手动编辑预设笔记时破坏了 Frontmatter 结构，可能导致加载失败。对于只需要简单重命名或移动少量文件的用户，此插件可能显得功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


