---
uid: 1796981863652001
title: "Obsidian 插件：Mainframe Code Blocks"
tags: ["编程与脚本", "样式与美化", "obsidian插件"]
description: "为 COBOL 和 JCL 代码块提供语法高亮和列参考线，在阅读视图、实时预览和源码模式下均保持一致。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Mainframe Code Blocks

> [!Note] 插件名片
> - 插件名称：Mainframe Code Blocks
> - 插件作者：raggedy-j
> - 插件说明：为 COBOL 和 JCL 代码块提供语法高亮和列参考线，在阅读视图、实时预览和源码模式下均保持一致。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nickolaij94/obsidian-mainframe-code)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mainframe-code-blocks)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nickolaij94/obsidian-mainframe-code/master/README.md)



## 概述

Mainframe Code Blocks 专为在 Obsidian 中处理 COBOL 和 JCL 代码块提供语法高亮与列指南。它模拟 ISPF 或现代大型机编辑器的视觉效果，在阅读视图、实时预览和源码模式下保持一致的显示效果。插件通过垂直细线标示固定格式的关键列位置，如 COBOL 的第 6、7、11 和 72 列，以及 JCL 的第 2、10、16、71 和 72 列，帮助用户直观理解代码结构。此外，它支持可选的列标尺，在代码块上方显示类似 ISPF 的刻度尺，进一步辅助定位。

典型使用场景包括整理遗留系统文档或调试大型机作业。例如，当你将一段 COBOL 程序粘贴到笔记中时，插件会自动识别关键字、内置函数、数字和字符串，并淡化序列号和识别区，使核心逻辑更加清晰。对于 JCL 作业，它能区分作业名、步骤名、数据集名及操作符，并将流内数据与 JCL 语句视觉分离。另一个例子是查看 SORT 步骤，插件可以展示其读取的字段、保留的记录及输出结果，无需实际运行作业即可预览数据流向。

相比通用代码高亮插件，该插件的核心特色在于对固定格式代码的深度适配。它确保 80 列代码在窄窗口中不会换行，而是自动缩小字体以完整显示所有列，保持布局稳定。此外，它提供独特的“布局预览”功能，基于 COBOL 数据定义直接生成打印报告预览，无需编译；以及“SORT 预览”，模拟 DFSORT 步骤处理样本记录的过程。这些功能使得大型机代码在 Markdown 环境中不仅可读，而且具备初步的验证能力。

使用前需注意，该插件仅针对 COBOL 和 JCL 语言，不支持其他编程语言。它依赖 Obsidian 的代码块语法，需使用 `cobol`、`jcl` 等特定围栏标识。虽然支持移动端浏览器 API，但部分高级功能如 Tab 键跳转列停可能在某些移动设备上体验受限。如果你主要处理自由格式代码、非大型机语言，或不需要列对齐和固定格式预览，此插件可能并非必需。此外，它不会修改代码内容，仅提供视觉增强和局部预览，不替代大型机开发环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


