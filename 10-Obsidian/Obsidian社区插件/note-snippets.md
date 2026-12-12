---
uid: 1796981871856002
title: "Obsidian 插件：Note Snippets"
tags: ["编辑工具", "obsidian插件"]
description: "从你自己的笔记中查找并插入 Markdown 片段、可复用的公式和表格。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Snippets

> [!Note] 插件名片
> - 插件名称：Note Snippets
> - 插件作者：zhaoyunxi
> - 插件说明：从你自己的笔记中查找并插入 Markdown 片段、可复用的公式和表格。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zhaoyunxi802-star/note-snippets)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-snippets)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zhaoyunxi802-star/note-snippets/master/README.md)



## 概述

Note Snippets 旨在解决写作过程中反复输入相同 Markdown 或 LaTeX 代码的繁琐问题。其核心功能是通过在光标处输入简短触发词（如 `//`加别名），快速预览并插入预设的常用素材。这些素材可以是单行公式、复杂表格、Callout 提示框甚至代码块，用户只需在普通笔记中定义一次，即可在任意位置通过搜索词调用，极大提升了笔记编写的连贯性与效率。

典型场景包括数学推导与复习笔记整理。例如，在推导矩阵运算时，无需手动敲写冗长的 `\begin{pmatrix}` 源码，只需输入 `//matrix` 即可直接插入矩阵结构，光标还会自动定位到矩阵内部以便继续填写。又如整理复习笔记时，若需复用上周设计的对照表或特定提示框，输入对应别名（如 `//回顾`）即可将整块 Markdown 内容插入当前笔记，且插入后的内容可独立修改，互不干扰。

相比同类插件，Note Snippets 的特色在于其基于普通 Markdown 笔记的轻量级存储方式，无需复杂的数据库或专用格式。它支持通过标题进行多级分组，并允许为分组设置快捷别名，实现层级化的素材浏览。此外，它具备“边写边存”的能力，当搜索不到内容时，可直接将当前输入收录为新素材，并支持在素材中设置 `$0` 等占位符，插入后通过 Tab 键快速跳转填写，适合需要频繁填充动态数据的场景。

使用前需注意，素材必须预先在指定的“默认素材笔记”或带有特定标签的笔记中整理好，否则无法被搜索到。该插件主要服务于文本和公式的快速复用，不适合用于需要实时同步外部数据、复杂宏逻辑或自动脚本执行的需求。若你的工作流依赖动态生成内容或高度定制化的自动化流程，此插件可能无法满足预期。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


