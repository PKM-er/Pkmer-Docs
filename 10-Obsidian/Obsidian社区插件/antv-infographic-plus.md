---
uid: 1796981844428000
title: "Obsidian 插件：AntV Infographic"
tags: ["图表与可视化", "第三方工具集成", "样式与美化", "obsidian插件"]
description: "使用 @antv/infographic 渲染信息图表。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AntV Infographic

> [!Note] 插件名片
> - 插件名称：AntV Infographic
> - 插件作者：morgenlicht
> - 插件说明：使用 @antv/infographic 渲染信息图表。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '第三方工具集成', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hcg1023/obsidian-infographic-plus)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?antv-infographic-plus)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hcg1023/obsidian-infographic-plus/master/README.md)



## 概述

AntV Infographic 利用 @antv/infographic 库，将代码块渲染为专业的信息图表。它支持列表、柱状图等多种内置模板，允许用户通过简单的 YAML 或 JSON 数据定义图表内容。插件不仅负责静态渲染，更提供了完整的交互体验，包括在笔记内直接缩放、平移图表，以及一键导出 PNG 或 SVG 文件，让数据可视化不再局限于静态图片，而是成为笔记中可交互、可复用的动态组件。

典型场景包括制作项目进度汇报或年度数据复盘。例如，你可以插入一个“年度营收增长”的柱状图模板，填入各年份的具体数值和描述，并添加图标以增强视觉效果；或者使用“水平箭头列表”展示工作流程的步骤。完成编辑后，你可以直接右键导出高清图片插入幻灯片，或复制源码分享给同事，无需额外截图或转换格式，极大提升了从笔记到演示的流转效率。

相比仅能渲染静态图片的同类插件，AntV Infographic 的特色在于其强大的交互与样式定制能力。它支持拖拽边缘手柄实时调整图表宽高，并将尺寸参数自动回写至代码块，确保布局持久化。此外，插件提供浅色、深色及手绘等多种主题，并支持粗糙、图案或渐变等风格化效果，且能实时预览。在窄屏或侧边栏中，工具栏会自动折叠，保证界面整洁，同时保留右键菜单以访问所有功能。

使用前需注意，该插件依赖特定的代码块语法，需熟悉其模板命名与数据结构，初次配置可能需要查阅文档。它不适合需要复杂自定义绘图逻辑或高频实时数据流更新的场景，因为图表主要基于静态数据渲染。若你的需求是绘制自由曲线或进行数学公式推导，建议结合其他绘图插件使用，而非依赖此插件的预设模板。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


