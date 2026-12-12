---
uid: 1796981846810006
title: "Obsidian 插件：ChemHover"
tags: ["学术与科研", "学习与教育", "图表与可视化", "obsidian插件"]
description: "将鼠标悬停在标记的化学物质名称上，即可查看其结构和性质。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ChemHover

> [!Note] 插件名片
> - 插件名称：ChemHover
> - 插件作者：Tiago
> - 插件说明：将鼠标悬停在标记的化学物质名称上，即可查看其结构和性质。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学术与科研', '学习与教育', '图表与可视化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tiaguinho-code/ChemHover)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chemhover)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tiaguinho-code/ChemHover/master/README.md)



## 概述

ChemHover 允许你在 Obsidian 笔记中通过标记化学名称，在鼠标悬停时直接查看其分子结构图和关键属性。它支持在笔记中嵌入化学式预览，无需离开当前页面即可获取化合物的详细信息，如分子式、分子量及同义词等，让化学内容的阅读体验更加直观和高效。

想象一下，你在撰写有机化学实验报告或复习笔记时，只需在文本中输入 `\ch Aspirin`，鼠标移上去就能看到阿司匹林的结构图；或者在整理多语言文献时，使用 `\ch{ácido acetilsalicílico}` 查看葡语名称对应的结构。此外，你还可以利用快捷键打开化学搜索启动器，快速查找并插入常用化合物，极大提升了笔记编辑时的检索效率。

与同类插件相比，ChemHover 具备强大的离线回退能力。它优先从维基百科获取高质量结构图，若网络不佳或图片缺失，会自动调用内置的 RDKit 引擎在本地实时渲染结构，确保预览不中断。同时，它支持英语、巴西葡萄牙语和德语名称识别，并能通过 PubChem 和 Wikidata 进行多级匹配，解决了许多插件在离线或非英语环境下无法显示结构的问题。

需要注意的是，首次查询化合物名称时需要联网以获取数据并建立缓存，离线状态下仅能查看已缓存的化合物。该插件仅识别明确的 `\ch` 标记语法，代码块、数学公式或普通文本中的化学名不会被自动识别。如果你希望插件能自动扫描并标记笔记中所有出现的化学名称，或者需要处理极其复杂的动态交互，ChemHover 可能无法满足需求，它更适合作为静态结构预览工具使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


