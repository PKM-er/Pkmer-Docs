---
uid: 1796981854041000
title: "Obsidian 插件：grooph"
tags: ["图表与可视化", "图谱", "编辑工具", "obsidian插件"]
description: "从 Grooph 代码块绘制工作流图表：包括图形和操作映射，支持平面或 3D 静态视图，并适配你的主题。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：grooph

> [!Note] 插件名片
> - 插件名称：grooph
> - 插件作者：Ryan Kamp
> - 插件说明：从 Grooph 代码块绘制工作流图表：包括图形和操作映射，支持平面或 3D 静态视图，并适配你的主题。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '图谱', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ryanjosephkamp/grooph-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?grooph)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ryanjosephkamp/grooph-obsidian/master/README.md)



## 概述

grooph 允许你在 Obsidian 笔记中直接渲染工作流图表。它通过解析 `grooph` 代码块，将图或操作地图转换为可视化图像，其绘图效果与 grooph 官方应用及命令行工具保持一致。该插件支持阅读模式和实时预览模式，让复杂的流程逻辑以直观图形呈现，无需离开笔记即可查看结构。

典型场景包括记录多智能体协作流程或审批工作流。例如，你可以绘制一个包含“起草”、“编辑”和“完成”节点的循环图，清晰展示失败时的回退路径和通过时的结束条件。或者，使用3D 静态视图展示不同阶段的会话交接，使原本抽象的 JSON 配置变成一目了然的视觉地图，便于团队快速理解业务逻辑。

相比其他绘图插件，grooph 的独特之处在于它严格遵循 grooph 文档规范，并支持多种 3D 静态视图，如楼梯、窗格、螺旋等。绘图颜色默认跟随 Obsidian 主题，确保在浅色和深色模式下都保持视觉和谐。此外，插件完全离线运行，不发送任何遥测数据，且生成的图表下方提供“在 grooph 中打开”链接，方便进一步编辑或分享。

使用前需注意，grooph 文档有规模限制，图最多支持 500 个节点和 2000 条边，操作地图最多 200 个会话。它不适合需要实时交互或动态模拟的场景，仅用于静态展示。如果你需要绘制非工作流类的通用流程图，或者希望图表能直接编辑节点属性，此插件可能不是最佳选择，因为它主要作为 grooph 生态的可视化前端。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


