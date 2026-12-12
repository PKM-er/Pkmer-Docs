---
uid: 1796981847999004
title: "Obsidian 插件：Consistent System Design"
tags: ["图表与可视化", "样式与美化", "效率工具", "obsidian插件"]
description: "把节点标记为数据库、队列或服务，你的 Obsidian 图表就会自动用主题配色里对应的颜色和形状画出来。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Consistent System Design

> [!Note] 插件名片
> - 插件名称：Consistent System Design
> - 插件作者：jase
> - 插件说明：把节点标记为数据库、队列或服务，你的 Obsidian 图表就会自动用主题配色里对应的颜色和形状画出来。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '样式与美化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jaskaran-sethy/consistent-system-design)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?consistent-system-design)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jaskaran-sethy/consistent-system-design/master/README.md)



## 概述

Consistent System Design 旨在解决 Obsidian 中 Mermaid 图表组件样式不统一的问题。它允许你通过简单的类标签（如 `:::db`）将节点标记为数据库、队列或服务等角色，插件会自动应用对应的颜色和形状。这些视觉元素直接取自当前主题的配色方案，确保图表在浅色和深色模式下都能保持美观且协调一致。

想象你在绘制一个电商系统的架构图，只需在代码中将 Postgres 标记为 `db`，Redis 标记为 `cache`，Kafka 标记为 `queue`，插件便会自动将数据库渲染为绿色圆柱体，缓存为红色圆柱体，队列为橙色横置圆柱体。这种自动映射不仅让图表瞬间具备专业感，还免去了手动编写繁琐样式代码的麻烦，让技术文档的视觉呈现更加高效。

与同类插件相比，该插件的核心特色在于高度的可定制性与灵活性。你不仅可以调整内置角色的颜色和形状，还能定义如 `search` 或 `auth` 等自定义角色。此外，它提供了 Soft、Outline 和 Solid 三种视觉风格，并支持通过 CSS 变量进行精细控制。特别值得一提的是，它能防止 Obsidian 将宽幅的从左到右图表强制转换为从上到下，确保你的布局意图得以保留。

使用前需注意，该插件仅作用于 Mermaid 流程图，且要求 Obsidian 版本在 1.15 及以上。如果你习惯在图表内部通过 `classDef` 或 `style` 手动指定颜色，这些手动设置将优先于插件的自动样式。此外，它不适合需要完全脱离 Mermaid 语法、使用独立绘图工具的场景，也不适用于那些对图表方向没有特定要求、或者希望完全手动控制每一个像素细节的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


