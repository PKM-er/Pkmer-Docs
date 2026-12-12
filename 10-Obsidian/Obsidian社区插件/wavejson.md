---
uid: 1796981895358000
title: "Obsidian 插件：WaveJSON"
tags: ["图表与可视化", "编辑工具", "效率工具", "obsidian插件"]
description: "在笔记中渲染 WaveJSON 时序图，并支持就地编辑。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WaveJSON

> [!Note] 插件名片
> - 插件名称：WaveJSON
> - 插件作者：udarent
> - 插件说明：在笔记中渲染 WaveJSON 时序图，并支持就地编辑。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/udarent/obsidian-plugins-wavejson)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wavejson)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/udarent/obsidian-plugins-wavejson/master/README.md)



## 概述

WaveJSON 允许你在 Obsidian 笔记中直接编写并渲染 WaveJSON 时序图，无需切换至外部工具。其核心功能是将 `wavejson` 代码块在阅读视图中转化为可视化的波形图，并支持在笔记内直接编辑。你只需在笔记中添加代码块，即可看到包含时钟、数据总线、相位偏移等元素的完整时序图，实现了从代码到图表的即时转换。

典型场景如记录数字电路设计或调试硬件接口。例如，你可以将一段 JSON 描述粘贴进笔记，立即看到 `clk` 和 `data` 信号的交互波形；若发现时序错误，直接点击图表右上角的铅笔图标，在弹出的编辑器中修改波形或数据标签，点击对勾后，笔记中的原始代码块会自动更新，无需手动复制粘贴或打开浏览器调试。

相比传统流程，该插件的最大特色是“原位编辑”与“样式隔离”。它复用了 WaveDrom 的渲染引擎，确保箭头、分组括号等视觉元素与标准一致，同时通过作用域样式避免与你的主题冲突。此外，图表宽度会自适应代码块宽度，并支持鼠标滚轮缩放，方便在不同屏幕尺寸下查看细节，且编辑过程中的撤销、重做功能提升了修改效率。

使用前需注意，该插件目前未进入社区插件列表，需通过 BRAT 或手动方式安装。它仅解析语法错误，若 JSON 结构正确但逻辑错误，图表可能显示异常而不会报错。此外，图表内容本身不可被 Obsidian 全文搜索索引，仅能搜索代码块源码。因此，它不适合需要频繁通过关键词检索图表内部信号名称，或依赖插件自动校验逻辑正确性的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


