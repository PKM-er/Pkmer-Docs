---
uid: 1796981857964003
title: "Obsidian 插件：Inline Calcul"
tags: ["效率工具", "数据处理", "编辑工具", "obsidian插件"]
description: "输入以 = 结尾的算式，结果会直接显示在行内；按 Tab 键即可插入。支持单位、变量、自定义函数、LaTeX 以及函数图像。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inline Calcul

> [!Note] 插件名片
> - 插件名称：Inline Calcul
> - 插件作者：panda09
> - 插件说明：输入以 = 结尾的算式，结果会直接显示在行内；按 Tab 键即可插入。支持单位、变量、自定义函数、LaTeX 以及函数图像。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '数据处理', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/theshiningroastpanda/calcul-inline)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?calcul-inline)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/theshiningroastpanda/calcul-inline/master/README.md)



## 概述

Inline Calcul 是一款专注于笔记内即时计算的工具，核心功能是在行内输入以等号结尾的算式后，立即在灰色字体中显示计算结果。它支持基础算术、常见数学函数、物理单位换算、LaTeX 公式以及自定义函数。用户只需按下 Tab 键，即可将计算出的结果直接插入到笔记正文中，实现从计算到记录的无缝衔接。

该插件特别适合需要频繁进行工程计算或学术推导的场景。例如，在记录电路实验时，你可以直接输入 `U = R * I =` 并定义电阻和电流变量，插件会自动算出电压值；或者在整理物理笔记时，输入 `100 km/h to m/s =` 快速完成单位转换。此外，它还能自动绘制函数图像，帮助直观理解正弦波等数学关系。

与同类插件相比，Inline Calcul 的最大特色在于对物理单位的深度支持和变量作用域管理。它基于 mathjs 引擎，能正确处理带前缀的单位（如 `kohm`、`nF`）和复杂换算。其变量定义具有行级作用域，下方行可引用上方定义的变量，且支持在代码块中批量更新结果。这种设计使得复杂的推导过程既清晰又易于维护，避免了手动更新数字的繁琐。

使用前需注意，插件界面主要为英文，且计算必须以数字、括号或变量开头，普通单词不会被误判为变量。它不适合需要离线复杂符号推导或纯文本排版优先的场景。另外，若变量名与单位符号冲突（如用 `A` 定义数值），结果会显示警告图标。对于仅需要简单加减法且不希望笔记中混入代码块的用户，此插件可能略显功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


