---
uid: 1796981865972004
title: "Obsidian 插件：Merchart"
tags: ["图表与可视化", "编辑工具", "效率工具", "obsidian插件"]
description: "不用写语法，轻松搞定 Mermaid 图表。选个类型，填上几行大白话，插入就行。支持 22 种类型，实时预览。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Merchart

> [!Note] 插件名片
> - 插件名称：Merchart
> - 插件作者：kieran-FENG
> - 插件说明：不用写语法，轻松搞定 Mermaid 图表。选个类型，填上几行大白话，插入就行。支持 22 种类型，实时预览。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kiefeng/merchart)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?merchart)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kiefeng/merchart/master/README.md)



## 概述

Merchart 旨在解决 Mermaid 图表语法复杂、易出错的问题，让用户无需记忆专业代码即可绘制图表。它提供 22 种图表类型的结构化输入界面，支持实时预览，用户只需按行填写内容并调整缩进，即可一键生成标准 Mermaid 代码并插入笔记。这种“所见即所得”的设计大幅降低了绘图门槛，让非技术背景用户也能轻松创建流程图、时序图等复杂图表。

在典型场景中，Merchart 特别擅长处理中文内容。例如，在绘制包含“医生”、“门诊”等中文节点的桑基图或 Git 分支图时，插件会自动将中文标签转换为 ASCII 标识符，并规范化全角标点，避免了原生 Mermaid 解析器常见的“Lexical error”。此外，当光标位于已有图表内时，点击出现的铅笔图标即可反向解析代码为结构化输入，方便快速修改现有图表，无需手动重写代码。

相比同类插件，Merchart 的核心特色在于其对中文输入的深度适配和 Obsidian 1.15 新渲染器 Pele 的原生支持。它不仅自动处理中文标识符和标点冲突，还能在 Sankey 图遇到中文节点限制时，智能降级为带数值箭头的流程图，确保图表始终可渲染。同时，插件提供可调整大小的对话框和缩放预览功能，界面跟随 Obsidian 语言设置，在桌面和移动端均有良好体验。

需要注意的是，Merchart 目前尚未上架社区插件商店，需手动安装。此外，Sankey 图的节点名称受渲染器限制必须为 ASCII，中文名称会自动转为流程图而非原生 Sankey；XY 图表暂不支持数据标签显示；反向编辑功能仅覆盖五种图表类型，且仅当代码能精确往返转换时生效，包含子图或复杂样式的图表将直接以代码形式打开。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


