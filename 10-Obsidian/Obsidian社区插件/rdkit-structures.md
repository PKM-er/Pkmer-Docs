---
uid: 1796981880401000
title: "Obsidian 插件：RDKit Structures"
tags: ["学术与科研", "图表与可视化", "数据处理", "obsidian插件"]
description: "使用 RDKit 将 SMILES、SMARTS 及反应 SMILES 代码块渲染为化学结构，支持子结构高亮和分子属性展示。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：RDKit Structures

> [!Note] 插件名片
> - 插件名称：RDKit Structures
> - 插件作者：Marius Rueve
> - 插件说明：使用 RDKit 将 SMILES、SMARTS 及反应 SMILES 代码块渲染为化学结构，支持子结构高亮和分子属性展示。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '图表与可视化', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mariusrueve/obsidian-rdkit-structures)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?rdkit-structures)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mariusrueve/obsidian-rdkit-structures/master/README.md)



## 概述

RDKit Structures 允许在 Obsidian 笔记中直接渲染 SMILES、SMARTS 和反应 SMILES 代码块，将其转化为可视化的化学结构图。它支持在阅读视图和实时预览中显示分子，并能在结构下方展示分子式、分子量、cLogP 等理化性质。此外，插件还能高亮显示分子中匹配特定 SMARTS 模式的子结构，帮助快速识别官能团或反应位点，无需离开笔记界面即可进行化学结构的直观检查。

典型场景包括药物化学研究或有机化学学习。例如，在整理非甾体抗炎药笔记时，可以列出布洛芬、萘普生等分子，并通过 `@highlight` 选项高亮它们的羧酸基团，同时对比各自的分子量和脂水分配系数。另一个场景是记录合成路线，使用 `reaction` 代码块绘制 Suzuki 偶联反应，清晰展示反应物、催化剂（如钯）及产物，使复杂的反应机理一目了然。

相比同类插件，该工具的核心优势在于完全离线运行且注重安全。RDKit 引擎嵌入在插件内部，不发送任何数据到网络，确保隐私安全。它采用 Web Worker 隔离渲染进程，即使某个结构导致引擎崩溃或超时，也不会冻结整个 Obsidian 应用。此外，插件对 SVG 输出进行了严格的 XML 解析和过滤，杜绝了 HTML 注入风险，且支持深色模式自适应及立体化学标签显示。

使用前需注意，插件文件体积较大（约 3.3 MB），因为包含了 RDKit 的 WebAssembly 模块，但仅在打开含化学代码块的笔记时才会启动引擎。它不适合需要实时编辑分子结构或进行复杂量子化学计算的需求，仅用于静态展示和性质查询。若笔记中包含超过 50 个结构或单行字符超过 2000 个，可能无法完整渲染。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


