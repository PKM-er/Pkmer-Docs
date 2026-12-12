---
uid: 1796981862679000
title: "Obsidian 插件：Local PlantUML"
tags: ["图表与可视化", "第三方工具集成", "效率工具", "obsidian插件"]
description: "完全离线渲染 PlantUML 图表，内置引擎和标准库。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Local PlantUML

> [!Note] 插件名片
> - 插件名称：Local PlantUML
> - 插件作者：DeeliN
> - 插件说明：完全离线渲染 PlantUML 图表，内置引擎和标准库。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图表与可视化', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/deelin221/obsidian-local-plantuml)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?local-plantuml)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/deelin221/obsidian-local-plantuml/master/README.md)



## 概述

Local PlantUML 让 Obsidian 用户无需安装 Java 或运行外部服务器，即可在笔记中直接渲染 PlantUML 图表。该插件内置了渲染引擎和布局工具，实现了完全离线的工作流程。你只需在笔记中插入标记为 `plantuml` 或 `puml` 的代码块，即可生成序列图、类图等标准图表，无需依赖网络连接或额外的系统环境配置。

典型的使用场景包括快速绘制系统交互逻辑或记录软件架构设计。例如，在编写技术文档时，你可以直接嵌入一段描述用户登录流程的序列图代码，插件会即时将其转换为可视化的流程图。另一个例子是在整理学习笔记时，用类图展示对象之间的关系，所有渲染过程均在本地完成，确保数据隐私且响应迅速。

相比依赖在线服务或复杂本地环境的其他方案，Local PlantUML 的最大特色是“零依赖”的离线渲染能力。它自动适配 Obsidian 的浅色或深色主题，使图表风格与笔记界面保持一致。此外，插件支持桌面端和移动端，且对中文显示进行了优化，直接使用系统 CJK 字体，避免了传统 PlantUML 环境配置中常见的字体缺失问题。

使用前需注意，如果笔记中已存在其他渲染 PlantUML 代码块的插件，需先禁用以避免冲突。该插件目前不支持通过 `!include` 引入 PlantUML 标准库文件，仅支持基础语法。此外，切换主题后需重新打开笔记以刷新图表显示。对于需要频繁使用标准库高级特性或依赖复杂外部资源的项目，此插件可能无法满足需求，更适合追求轻量、快速且离线可用的图表绘制场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


