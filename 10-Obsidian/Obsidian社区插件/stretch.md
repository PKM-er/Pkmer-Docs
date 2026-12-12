---
uid: 1796981886563000
title: "Obsidian 插件：Stretch"
tags: ["文字处理", "界面优化", "效率工具", "obsidian插件"]
description: "Stretchtext：在嵌套的无序列表中，阅读视图下会显示为一段文字；点击时，每句话会在原地展开一个层级。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Stretch

> [!Note] 插件名片
> - 插件名称：Stretch
> - 插件作者：Channing Walton
> - 插件说明：Stretchtext：在嵌套的无序列表中，阅读视图下会显示为一段文字；点击时，每句话会在原地展开一个层级。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文字处理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/channingwalton/obsidian-stretch)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?stretch)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/channingwalton/obsidian-stretch/master/README.md)



## 概述

Stretch 插件旨在解决长文档中层级信息难以快速浏览的问题，它利用 Stretchtext 技术，将嵌套的项目符号列表在阅读视图中渲染为连贯的段落。核心机制是让用户先看到顶层句子，点击带有下划线的句子或标记符号，即可在原地展开下一层级的细节，再次点击则收起。这种设计让复杂的层级结构在视觉上保持简洁，仅在需要时展示深度内容，从而降低阅读时的认知负荷。

典型场景包括记录技术故障排查或食谱步骤。例如，在记录构建失败原因时，顶层句子概括“构建因缓存过期而失败”，点击后可展开查看“CI 缓存仅基于 package.json 键控”等具体原因，甚至进一步展开到频率细节。又如记录烹饪步骤，顶层是主要动作，点击后显示具体的调料配比或火候细节。这种交互方式让读者能按需深入，而不被冗长的子列表干扰主线阅读。

相比普通的折叠列表或手风琴组件，Stretch 的特色在于它严格遵循“句子即节点”的原则，且完全融入 Obsidian 的 Callout 语法。它不需要额外的复杂配置，只需在 stretch callout 内编写嵌套列表即可。此外，它支持键盘操作，Tab 键可聚焦到展开按钮，Enter 或 Space 即可触发，提升了无障碍访问体验。值得注意的是，展开状态仅在会话内按笔记位置记忆，不持久化保存，这意味着每次重新打开笔记时，所有层级都会恢复为初始的折叠状态。

使用前需注意，该插件仅对笔记顶层的 stretch callout 生效，嵌套在其他引用或列表中的 callout 不会被渲染为 Stretchtext。此外，任务复选框在展开状态下无法直接勾选，代码块或表格若出现在句子内部会破坏段落流。因此，它不适合需要频繁编辑深层内容、依赖持久化展开状态，或包含大量非文本元素（如复杂表格）的笔记场景。如果主要需求是静态展示或打印，PDF 导出时所有层级会强制展开，可能影响版面整洁。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


