---
uid: 1796981880771000
title: "Obsidian 插件：Recursive Fold"
tags: ["编辑工具", "界面优化", "效率工具", "obsidian插件"]
description: "按住修饰键点击折叠箭头，即可连同其下所有嵌套内容一起折叠或展开标题或列表项。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Recursive Fold

> [!Note] 插件名片
> - 插件名称：Recursive Fold
> - 插件作者：rogerfan48
> - 插件说明：按住修饰键点击折叠箭头，即可连同其下所有嵌套内容一起折叠或展开标题或列表项。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rogerfan48/recursive-fold)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?recursive-fold)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rogerfan48/recursive-fold/master/README.md)



## 概述

Recursive Fold 旨在解决 Obsidian 原生折叠功能只能逐层展开或收起的繁琐问题。通过按住修饰键（macOS 为 Cmd，Windows/Linux 为 Ctrl）点击折叠箭头，你可以一次性展开或收起当前标题或列表项及其下方所有嵌套内容。这一机制将原本需要多次点击才能完成的深层级操作简化为单次动作，极大提升了长文档中导航和整理视图的效率。

在撰写长篇报告或管理复杂大纲时，该插件尤为实用。例如，当你需要快速浏览文档结构时，可以按住修饰键点击顶层标题的箭头，瞬间展开整个章节及其所有子标题；反之，若想隐藏某个庞大且结构复杂的列表分支，只需一次修饰键点击即可将其完全收起。此外，在文件资源管理器、书签、标签及大纲面板中，它同样支持对文件夹、书签组及嵌套标签进行递归式的展开与折叠，保持操作逻辑的一致性。

相比仅支持单层切换的默认行为，Recursive Fold 的核心特色在于其“递归”能力，且普通点击仍保留原有的单层切换逻辑，不会干扰日常习惯。它支持在阅读视图、实时预览及源码模式下工作，折叠状态会随笔记保存并在不同视图间同步。若需仅展开下一层，可先修饰键点击收起全部分支，再普通点击同一箭头，即可实现只展开第一层子项的效果。

需要注意的是，该插件不支持嵌入笔记、悬停预览及 Canvas 卡片。由于移动端缺乏修饰键，建议通过设置快捷键调用“递归切换折叠”命令来替代鼠标操作。此外，插件依赖 Obsidian 非公开 API 的部分机制，若软件更新导致底层变动，修饰键点击可能会暂时退化为单层切换，直至插件作者发布更新修复。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


