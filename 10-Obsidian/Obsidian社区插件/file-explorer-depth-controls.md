---
uid: 1796981852157000
title: "Obsidian 插件：File Explorer Depth Controls"
tags: ["文件管理", "界面优化", "效率工具", "obsidian插件"]
description: "控制 Obsidian 文件浏览器中文件夹的展开深度。你可以展开到指定层级，或者展开全部文件夹，并可选择保持当前笔记所在文件夹路径的展开状态。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：File Explorer Depth Controls

> [!Note] 插件名片
> - 插件名称：File Explorer Depth Controls
> - 插件作者：XXY910
> - 插件说明：控制 Obsidian 文件浏览器中文件夹的展开深度。你可以展开到指定层级，或者展开全部文件夹，并可选择保持当前笔记所在文件夹路径的展开状态。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xxy910/file-explorer-depth-controls)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?file-explorer-depth-controls)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xxy910/file-explorer-depth-controls/master/README.md)



## 概述

File Explorer Depth Controls 专为解决 Obsidian 文件树折叠繁琐的问题而设计。它不重构原生资源管理器，仅在上方增加一行深度按钮，允许用户一键将文件夹树折叠至指定层级（如 L2 或 L3）或完全展开。这种“按层级折叠”的功能填补了原生交互的空白，让你无需逐个点击箭头，即可快速切换视图深度，大幅减少重复性手动操作。

想象一下，当你的笔记库嵌套了五层文件夹时，你只想快速浏览顶层结构。以往需要手动折叠十几个箭头，现在只需点击“L2”按钮，整个树状图瞬间收敛至两层；若需深入查找，点击“L3”或“All”即可恢复。此外，插件提供“更深”和“更浅”的键盘命令，适合习惯使用快捷键、希望全程不离开键盘进行高效导航的用户。

与同类插件相比，其核心特色在于极简与原生融合。它不改变排序、搜索或文件创建逻辑，所有折叠状态均与手动操作完全一致，确保界面行为符合直觉。特别值得一提的是“保持当前文件可见”功能，在折叠深层目录时，会自动展开当前编辑笔记的祖先路径，防止你正在处理的文件被隐藏。同时，插件支持启动时自动恢复上次的深度状态，避免每次重启 Obsidian 后都要重新设置视图。

使用前请注意，该插件仅控制文件夹的折叠状态，不会修改任何笔记内容，且完全离线运行，无隐私风险。但它不适合需要复杂自定义过滤、标签着色或网络同步的用户，因为它不提供这些高级功能。此外，深度上限默认为 L6，若你的目录结构超过此层级，建议直接使用“All”按钮。对于追求极致轻量、仅希望优化文件夹浏览效率的用户，这是一个理想的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


