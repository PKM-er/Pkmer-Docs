---
uid: 1796981851071000
title: "Obsidian 插件：Dynamic Properties"
tags: ["编辑工具", "界面优化", "效率工具", "obsidian插件"]
description: "为 Obsidian 原生属性编辑器添加支持标签的智能建议。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Dynamic Properties

> [!Note] 插件名片
> - 插件名称：Dynamic Properties
> - 插件作者：呓语rained
> - 插件说明：为 Obsidian 原生属性编辑器添加支持标签的智能建议。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/acloudofdream/obsidian-dynamic-properties)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?acloudofdream-dynamic-properties)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/acloudofdream/obsidian-dynamic-properties/master/README.md)



## 概述

Dynamic Properties 旨在解决 Obsidian 原生属性面板候选列表固定、缺乏上下文感知的问题。它通过读取当前笔记的标签，动态扩展“添加属性”时的候选项。例如，当笔记包含特定标签时，插件会将预设的属性（如作者、链接）插入候选列表顶部，并自动应用配置好的数据类型；若笔记未命中标签，则严格保持原生列表，不显示任何额外属性，确保界面整洁。

典型场景包括管理读书笔记或文献笔记。假设你为笔记添加了 `#读书笔记` 标签，点击“添加属性”时，`author` 和 `url` 会直接出现在候选列表首位，选择后自动填充为文本类型。若配置了 `rating` 为数字类型，选择该属性后，Obsidian 会自动将其识别为数字控件，无需手动调整类型，大幅简化了元数据录入流程。

相比同类插件，Dynamic Properties 的核心特色在于其“标签驱动”的精准过滤机制。它支持嵌套标签匹配（如 `#读书笔记/小说` 可匹配规则 `读书笔记`），且仅在命中标签时展示额外候选，未命中标签的笔记完全不受干扰。此外，它通过直接修补原生建议接口实现，无需独立命令或全局轮询，性能开销极低，且卸载时能完整还原原型方法，不影响其他插件。

使用前需注意，属性类型是 Obsidian 的全局概念，写入 `types.json` 会影响整个库中同名属性的类型，插件仅控制候选可见性，不改变类型系统的全局语义。因此，它不适合需要为不同笔记使用同名但不同类型属性的场景，也不适合不依赖标签体系、仅希望全局统一添加固定属性列表的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


