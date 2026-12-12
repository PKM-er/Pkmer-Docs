---
uid: 1796981853543000
title: "Obsidian 插件：Gizmo"
tags: ["数据处理", "界面优化", "编程与脚本", "obsidian插件"]
description: "把笔记的 frontmatter 变成能跑的应用。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Gizmo

> [!Note] 插件名片
> - 插件名称：Gizmo
> - 插件作者：chauduyphanvu
> - 插件说明：把笔记的 frontmatter 变成能跑的应用。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['数据处理', '界面优化', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chauduyphanvu/obsidian-gizmo)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gizmo)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chauduyphanvu/obsidian-gizmo/master/README.md)



## 概述

Gizmo 将普通的 Obsidian 笔记转化为具备按钮、表单、图表及看板等交互功能的个人应用。它允许用户在不编写代码的情况下，通过纯 Markdown 格式和 Frontmatter 属性构建复杂工具。这种设计消除了对单一功能插件的依赖，让每个应用都成为库中一个可读、可维护的笔记文件，实现了数据与界面的统一。

典型场景包括个人预算管理和健康追踪。例如，你可以创建一个“预算应用”，实时查看当月支出与限额的对比，并通过单行输入快速记录账单；或者构建“药物日志”，记录每日剂量、查看下次服药时间并生成给医生的摘要。这些应用不仅提供直观的数据可视化，还能通过“模拟”功能预览未来一年的规划效果，帮助用户更好地管理生活细节。

相比堆叠 Dataview、Kanban 等多个独立插件，Gizmo 提供了一体化的解决方案。它内置了权限管理和撤销机制，确保应用在修改其他笔记前会请求许可，并支持在隔离沙箱中测试。此外，它原生支持 Obsidian Bases，可直接切换为看板、日历或时间线视图，且数据存储在纯 Markdown 中，兼容 Dataview 和 iCloud 同步，避免了传统插件常见的数据冲突问题。

需要注意的是，Gizmo 侧重于将结构化数据转化为交互式仪表盘，不适合需要复杂逻辑脚本或高度定制化前端交互的场景。它依赖 Frontmatter 进行配置，若对 YAML 语法不熟悉，可能需要适应其特定的属性格式。对于仅需简单文本笔记或偏好完全手动管理数据、不依赖自动同步和事件日志的用户，该插件可能显得过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


