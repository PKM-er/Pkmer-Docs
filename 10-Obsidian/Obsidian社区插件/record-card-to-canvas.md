---
uid: 1796981880759000
title: "Obsidian 插件：Record Card to Canvas"
tags: ["白板", "数据处理", "界面优化", "obsidian插件"]
description: "在 Canvas 画布上，将 Markdown 记录卡片转换为紧凑的文本卡片，并按类型自动归入不同颜色的分组中。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Record Card to Canvas

> [!Note] 插件名片
> - 插件名称：Record Card to Canvas
> - 插件作者：keonho
> - 插件说明：在 Canvas 画布上，将 Markdown 记录卡片转换为紧凑的文本卡片，并按类型自动归入不同颜色的分组中。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['白板', '数据处理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/keonholuv/record-card-to-canvas-source)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?record-card-to-canvas)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/keonholuv/record-card-to-canvas-source/master/README.md)



## 概述

Record Card to Canvas 旨在解决 Obsidian Canvas 原生拖入 Markdown 笔记时仅生成文件节点、无法形成整齐卡片墙的问题。该插件将 Markdown 记录卡片转换为紧凑的文字卡，并根据笔记 frontmatter 中的类型字段，自动将其归类到画布中对应颜色的分组框内，实现视觉上的有序排列。

典型场景包括构建个人书影音墙或旅行地图墙。例如，当你完成一部电影观看后，只需在 Markdown 笔记中填写导演、年份及封面路径，勾选“加入画布”开关，即可在画布的电影分组中生成一张包含标题、创作者、封面及一句话短评的标准卡片，无需手动调整布局。

相比同类插件，其核心特色在于采用“内容快照”机制。每次生成卡片都是基于当时 Markdown 内容的独立副本，后续修改原笔记不会影响已生成的卡片，确保历史记录的稳定性。此外，插件直接读写 Canvas 的 JSON 文件而非依赖内部 API，兼容性强，且支持桌面与移动端运行，分组框颜色会自动继承给新卡片。

使用前需注意，画布中必须预先创建好包含类型关键词（如“电影”、“Books”）的分组框，插件不会自动创建分组。若找不到匹配分组，卡片将被跳过。由于卡片是静态快照，不会随 Markdown 编辑实时同步，适合用于归档固定内容，不适合需要频繁动态更新同一张卡片内容的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


