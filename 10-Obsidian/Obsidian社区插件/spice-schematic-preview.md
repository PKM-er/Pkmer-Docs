---
uid: 1796981886293006
title: "Obsidian 插件：SPICE Schematic Preview"
tags: ["图表与可视化", "学术与科研", "编程与脚本", "obsidian插件"]
description: "在 SPICE 代码块中，将 SPICE 网表绘制为电路原理图，并配备一个按钮，方便在原理图和源代码之间一键切换。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SPICE Schematic Preview

> [!Note] 插件名片
> - 插件名称：SPICE Schematic Preview
> - 插件作者：reox86
> - 插件说明：在 SPICE 代码块中，将 SPICE 网表绘制为电路原理图，并配备一个按钮，方便在原理图和源代码之间一键切换。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '学术与科研', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reonarudo/spice-schematic-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?spice-schematic-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reonarudo/spice-schematic-preview/master/README.md)



## 概述

SPICE Schematic Preview 允许你在笔记中直接编写 SPICE 网表代码块，并自动将其渲染为可视化的电路原理图。它支持 ngspice、LTspice 等六种主流方言，能在阅读视图和实时预览中展示电路结构。插件专注于图形化呈现，不会执行任何电路仿真，确保你的笔记环境保持轻量且专注。

想象你在撰写一份放大器设计文档，只需在 Markdown 中嵌入一段包含电阻、电容和晶体管定义的 `spice` 代码块，复杂的连接关系即刻转化为清晰的原理图。你还可以利用 `.include` 指令引用库文件中的子电路，使文档结构更整洁。在阅读模式下，点击原理图角落的按钮，能瞬间切换回原始代码或查看物料清单（BOM）表格，方便核对元件参数。

相比其他仅支持单一方言或需联网渲染的插件，该工具完全离线运行，保护隐私且加载迅速。它具备独特的 BOM 视图功能，能自动汇总相同元件的数量与参数，极大提升了硬件文档的审阅效率。此外，原理图会自动适配你的深色或浅色主题，并支持在 Canvas 卡片和导出 PDF 中正常显示，确保跨平台的一致性。

需要注意的是，该插件目前仅支持桌面端，移动端用户无法使用。如果你的工作流依赖电路仿真数据输出，此插件无法满足需求，因为它只负责绘图。对于包含数百个元件的复杂电路，若渲染超时，需手动调整布局超时设置。它不适合需要实时交互仿真或移动端阅读的场景，但非常适合用于静态电路文档的编写与归档。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


