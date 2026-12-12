---
uid: 1796981875916000
title: "Obsidian 插件：ONNX Graph Preview"
tags: ["图表与可视化", "编程与脚本", "学术与科研", "obsidian插件"]
description: "将 ONNX 代码块中以文本形式编写的 ONNX 模型渲染为 Netron 风格的图形，并提供一个按钮，可在图形视图和源代码之间切换。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ONNX Graph Preview

> [!Note] 插件名片
> - 插件名称：ONNX Graph Preview
> - 插件作者：reox86
> - 插件说明：将 ONNX 代码块中以文本形式编写的 ONNX 模型渲染为 Netron 风格的图形，并提供一个按钮，可在图形视图和源代码之间切换。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编程与脚本', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/reonarudo/onnx-graph-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?onnx-graph-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/reonarudo/onnx-graph-preview/master/README.md)



## 概述

ONNX Graph Preview 专为在笔记中可视化 ONNX 模型结构而设计，核心功能是将代码块中编写的 ONNX 文本自动渲染为直观的图形。它支持 ONNX 文本语法、Protobuf 文本及 JSON 三种格式，无需手动转换即可识别。插件仅负责绘制模型结构，绝不执行模型运算，确保在查看网络拓扑时安全且轻量，适合需要快速理解模型内部连接关系的用户。

典型场景包括在技术笔记中记录模型架构，或在阅读模式下审阅复杂的神经网络设计。例如，当你粘贴一段包含卷积、池化和全连接层的 ONNX 代码时，插件会立即将其转化为类似 Netron 风格的流程图，清晰展示数据流向。若模型较宽，在移动端可横向滚动查看，确保标签清晰可读，方便随时回顾模型细节。

相比其他绘图工具，该插件的最大特色是高度兼容 Obsidian 的多种视图，包括阅读视图、实时预览、嵌入笔记、Canvas 卡片及导出的 PDF。它支持按算子类型着色，区分层、激活函数和归一化等组件，并允许通过代码块选项自定义流向（向下或向右）、标题和对齐方式。此外，插件完全离线运行，不收集任何数据，且能完美适配深色与浅色主题，保持视觉一致性。

使用前需注意，插件无法直接处理二进制 `.onnx` 文件，需先转换为文本格式。单个代码块限制在 100 万字符和 1000 个节点以内，超大模型建议拆分处理。它不适合需要运行模型推理、调试具体数值或进行复杂交互式编辑的场景，仅作为静态结构预览工具。若布局超时，可在设置中调整超时时间或简化模型结构。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


