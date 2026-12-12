---
uid: 1796981895019000
title: "Obsidian 插件：Vertepnyk"
tags: ["图表与可视化", "编程与脚本", "obsidian插件"]
description: "设计和模拟 Vertep 状态图：支持 SCXML 和 YAML 图表文件、图表代码块以及嵌入内容。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vertepnyk

> [!Note] 插件名片
> - 插件名称：Vertepnyk
> - 插件作者：Volodymyr Pavlyshyn
> - 插件说明：设计和模拟 Vertep 状态图：支持 SCXML 和 YAML 图表文件、图表代码块以及嵌入内容。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/volland/vertepnyk)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vertepnyk)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/volland/vertepnyk/master/README.md)



## 概述

Vertepnyk 是一款专为 vertep 状态图表设计的可视化编辑器与模拟器，支持 SCXML 和 YAML 格式文件。它允许用户通过图形界面直接绘制和编辑包含原子、复合、并行及历史状态的状态图，无需手写代码。核心亮点在于其“所见即所得”的模拟能力，内置 vertep 的 WebAssembly 解释器，确保你在编辑器中看到的运行结果与生产环境完全一致，从而大幅降低状态逻辑调试的复杂度。

典型使用场景包括复杂业务逻辑的可视化梳理与验证。例如，当你需要设计一个包含多个并行子流程的订单处理系统时，可以直接在画布上拖拽状态节点并配置转换条件；或者在 Obsidian 笔记中嵌入状态图代码块，通过发送带有负载的事件来实时观察状态机的上下文变化，快速定位逻辑断点。

相比其他通用流程图工具，Vertepnyk 的最大特色是保持文本文件为唯一事实来源。视觉编辑仅生成最小化的补丁，确保原有的注释、格式以及 Git 差异记录不受影响，布局信息存储在保留命名空间中，不会改变图表的内容哈希。此外，它支持在 VS Code、Obsidian 及独立桌面应用中运行，实现了设计工具与代码仓库的无缝集成，让状态图管理融入日常开发工作流。

需要注意的是，该插件目前处于 0.1.0 预览版本，仅支持桌面版 Obsidian。它专门针对 vertep 生态设计，如果你不使用 SCXML 或 vertep YAML 标准，或者仅需要简单的流程图绘制而非状态机模拟，此插件可能不适用。另外，首次打开新图表时自动布局会写入文件，导致文件显示为已修改状态，且目前仅支持在代码块中嵌入图表，不支持直接绑定 `.vt.yaml` 文件扩展名。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


