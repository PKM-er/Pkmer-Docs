---
uid: 1796981892192000
title: "Obsidian 插件：Uncommitted"
tags: ["文件管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "列出所有与上次 Git 提交存在差异的文件，附带状态标识和简易差异视图。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Uncommitted

> [!Note] 插件名片
> - 插件名称：Uncommitted
> - 插件作者：dingzy53
> - 插件说明：列出所有与上次 Git 提交存在差异的文件，附带状态标识和简易差异视图。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/dingzy53/obsidian-uncommited)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?uncommitted)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/dingzy53/obsidian-uncommited/master/README.md)



## 概述

Uncommitted 专为使用 Git 管理笔记库的用户设计，核心功能是直观展示当前库中所有未提交的变更。它在左侧边栏生成一个类似文件浏览器的变更列表，清晰标记每个文件的状态，如新增、修改、删除或重命名，并显示具体的差异内容。这让你无需打开终端，就能快速掌握哪些笔记被改动，以及改动的具体细节，从而在提交前进行有效审查。

典型场景是当你完成一天的笔记整理后，准备提交版本。你可以直接打开变更列表，快速浏览所有修改过的 Markdown 文件，通过差异面板确认内容无误后再执行提交。另一个场景是当你误删了某个重要段落时，插件能显示删除状态，你可以通过“丢弃更改”功能一键恢复该文件至最近一次提交的状态，避免数据丢失。

相比其他仅显示差异的插件，Uncommitted 的最大特色在于其只读安全机制。它严格限制在读取层面，绝不执行暂存、提交或推送操作，确保你的 Git 历史不会被意外破坏。此外，它深度整合了 Better MD Diff 的能力，不仅支持 Markdown 的精细对比，还能处理 Canvas、PDF 甚至音频视频文件的字节级差异，并提供了键盘导航支持，提升了操作效率。

使用前请注意，该插件仅支持桌面端，且要求笔记库文件夹必须是 Git 仓库的根目录，若库位于大型仓库的子目录中则无法使用。同时，它不能与 Better MD Diff 同时启用，否则会导致视图冲突。如果你需要自动暂存、远程同步或复杂的代码审查工作流，此插件并不适合，因为它专注于本地变更的可视化与基础恢复，不涉及任何 Git 写操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


