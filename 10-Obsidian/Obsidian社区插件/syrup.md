---
uid: 1796981886972010
title: "Obsidian 插件：Syrup"
tags: ["图表与可视化", "编程与脚本", "学习与教育", "obsidian插件"]
description: "运行并高亮显示 Syrup 电路代码块，附带电路图。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Syrup

> [!Note] 插件名片
> - 插件名称：Syrup
> - 插件作者：tinnyterr
> - 插件说明：运行并高亮显示 Syrup 电路代码块，附带电路图。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '编程与脚本', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tinnyterr/syrup-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?syrup)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tinnyterr/syrup-obsidian/master/README.md)



## 概述

Syrup 插件专为斯特拉斯克莱德大学的 CS103 和 CS106 课程设计，核心功能是在 Obsidian 笔记中直接运行并高亮 Syrup 电路代码。它允许用户在 Markdown 中通过特定代码块执行电路逻辑，并实时展示运行结果，将笔记从静态文档转化为可交互的电路实验环境，方便学生即时验证代码逻辑。

典型场景包括编写电路定义并立即查看输出。例如，你可以使用 `syrup-add` 代码块定义共享电路模块而不显示输出，随后在下方使用 `syrup-compute` 块调用这些模块并展示执行结果。这种“定义-调用”的工作流让笔记内的代码块按顺序共享同一个文件状态，使得复杂的电路逻辑可以分步骤构建和测试，无需切换到外部编辑器。

相比其他通用代码高亮插件，Syrup 的独特之处在于其“共享文件”机制和隐藏代码功能。通过 `syrup-compute-add` 等指令，你可以让代码块既产生输出又贡献到共享环境，或者用 `%% ... %%` 包裹代码块来隐藏内容但仍参与计算。这种能力使得笔记不仅能记录代码，还能作为完整的电路仿真工作区，支持更复杂的逻辑依赖管理。

需要注意的是，该插件目前仅完整支持 Syrup 语言，Ask 语言仅支持语法高亮，尚无法执行。此外，由于 Syrup 的 JavaScript 实现仍在开发中，部分复杂电路的执行结果可能不够稳定，建议对关键结果保持审慎态度。如果你主要学习 Ask 语言或需要完全成熟的工业级电路仿真，此插件可能暂时无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


