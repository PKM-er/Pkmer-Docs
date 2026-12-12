---
uid: 1796981886090009
title: "Obsidian 插件：SMILES Structure Preview"
tags: ["图表与可视化", "学术与科研", "样式与美化", "obsidian插件"]
description: "将 SMILES 和 SMARTS 代码块渲染为化学结构，并提供按钮，让你在每个结构与其源码之间自由切换。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SMILES Structure Preview

> [!Note] 插件名片
> - 插件名称：SMILES Structure Preview
> - 插件作者：reox86
> - 插件说明：将 SMILES 和 SMARTS 代码块渲染为化学结构，并提供按钮，让你在每个结构与其源码之间自由切换。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '学术与科研', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reonarudo/smiles-structure-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?smiles-structure-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reonarudo/smiles-structure-preview/master/README.md)



## 概述

SMILES Structure Preview 允许直接在笔记中渲染化学结构，核心功能是将 SMILES 或 SMARTS 代码块可视化为分子图。它支持在桌面端和移动端的阅读视图、实时预览、嵌入笔记、悬停预览、Canvas 卡片以及导出的 PDF 中显示结构。你只需在笔记中编写带有 `smiles` 标签的代码块，分子便会原地呈现，无需外部工具或网络支持。

典型场景包括快速记录分子结构或展示子结构模式。例如，你可以输入阿司匹林的 SMILES 字符串，直接在笔记中看到其化学结构；或者使用 `smarts` 标签绘制羧酸等子结构模式，每个约束条件都会标记在对应的原子或键上。若需对比多个分子，只需每行写一个分子并添加标签，它们会并排显示并自动换行，适合在笔记中直观对比不同化合物。

相比同类插件，该插件完全离线运行，不连接互联网、不收集数据，隐私性极佳。它深度适配 Obsidian 主题，在深色模式下会自动调整原子颜色以保证可读性，同时保留元素特征色（如氧为红、氯为绿）。此外，它提供便捷的切换按钮，允许在阅读视图中直接查看源码，且 Obsidian 会记忆切换状态，重启后依然有效，极大提升了查阅效率。

使用前需注意，单行字符串长度限制为 4000 字符，复杂分子若渲染超时需手动调整设置中的超时时间。该插件不适合需要编辑化学结构或进行复杂化学计算的用户，它仅用于静态展示。如果你主要依赖在线化学数据库或需要交互式建模，此插件可能无法满足需求，它更适合作为笔记中的静态插图工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


