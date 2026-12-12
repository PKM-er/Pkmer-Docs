---
uid: 1796981887371005
title: "Obsidian 插件：Tahoe Math"
tags: ["效率工具", "数据处理", "学习与教育", "obsidian插件"]
description: "输入以 = 结尾的表达式，答案会随你输入实时显示，支持变量、函数、单位、换算、百分比、货币和日期。- 此插件尚未由 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tahoe Math

> [!Note] 插件名片
> - 插件名称：Tahoe Math
> - 插件作者：Krishnan
> - 插件说明：输入以 = 结尾的表达式，答案会随你输入实时显示，支持变量、函数、单位、换算、百分比、货币和日期。- 此插件尚未由 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '数据处理', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/krishnanefx/obsidian-tahoe-math)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tahoe-math)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/krishnanefx/obsidian-tahoe-math/master/README.md)



## 概述

Tahoe Math 将笔记变成了即时计算器，核心功能是在普通文本行末尾输入等号，答案便会实时显示在等号后。它支持变量、函数、单位换算、百分比、货币及日期计算，无需代码块或特殊语法，直接在笔记中即可完成精确运算，让数据记录与计算无缝融合。

典型场景如旅行预算规划，你可以输入 `flights = $420` 和 `hotel = $135 * 3`，随后输入 `flights + hotel =` 即可得到总额 $825.00。另一场景是单位转换，输入 `3 ft to cm =` 会直接显示 91.44 cm。变量和函数在整个笔记中有效，后续行可引用前文定义的值，例如定义 `f(t) = t^2 + 1` 后，输入 `f(4) =` 即可得到 17。

相比同类插件，Tahoe Math 的最大特色在于其“无侵入性”：它不依赖代码块或内联代码，而是直接作用于以等号结尾的普通文本行。这意味着它不会干扰笔记中的其他格式，且变量作用域覆盖整个笔记，而非局限于某个代码块。此外，它支持从笔记属性中读取数值作为变量，并能通过 `@total` 快速汇总上方列表的数值，操作直观且灵活。

使用前需注意，该插件完全离线运行，不发送任何网络请求，数据仅保存在本地库中。它不适合需要跨笔记引用数据、从 Dataview 获取值或需要 TeX 渲染样式的用户，这些功能需依赖其他插件。若你习惯在代码块中进行复杂编程或需要自动补全功能，此插件可能无法满足需求。对于希望在日常笔记中快速进行精确数学计算的用户，它是一个轻量且高效的工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


