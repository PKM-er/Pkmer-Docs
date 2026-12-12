---
uid: 1796981888283000
title: "Obsidian 插件：Tickets"
tags: ["任务管理", "第三方工具集成", "快捷键", "obsidian插件"]
description: "一键热键将清单项和笔记转为工单，并让复选框与工单状态实时同步。支持 tk 命令行工具。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tickets

> [!Note] 插件名片
> - 插件名称：Tickets
> - 插件作者：Mark Hougaard
> - 插件说明：一键热键将清单项和笔记转为工单，并让复选框与工单状态实时同步。支持 tk 命令行工具。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '快捷键', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/markhougaard/tickets)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tickets)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/markhougaard/tickets/master/README.md)



## 概述

Tickets 插件旨在解决 Obsidian 中待办事项与任务管理脱节的问题，核心功能是通过一个快捷键将选中的文本、列表项或整篇笔记直接转化为结构化的工单（Ticket）。它能在保持 Markdown 纯文本格式的同时，自动建立工单与原始笔记的双向链接，并支持将工单状态与复选框实时同步，实现从“记录”到“执行”的无缝流转。

典型场景包括：当你阅读笔记时选中几行关键任务，按下快捷键即可将其拆分为独立的工单，原位置保留带链接的复选框；或者当你完成某项工作后，只需勾选对应的复选框，插件会自动关闭关联的工单。若你在终端或其他设备通过 `tk` 工具修改了状态，重启 Obsidian 后所有关联的复选框也会自动更新，确保多端状态一致。

相比其他任务插件，Tickets 的最大特色是与 `tk` 命令行工具深度兼容，工单文件即普通 Markdown，既可在 Obsidian 内操作，也能在终端或 AI 代理中处理。此外，它提供“就绪列表”侧边栏，直观展示进行中、可开始和被阻塞的任务，并支持通过 Obsidian Bases 创建看板视图，拖拽卡片即可变更状态，且能自动修复其他插件可能破坏的 frontmatter 格式。

需要注意的是，该插件不设置默认快捷键，用户需在设置中手动绑定。若你依赖 Obsidian 原生的复杂属性面板编辑，或不需要与终端工具联动，此插件可能显得多余。另外，虽然支持移动端，但部分高级同步功能依赖桌面端环境，纯移动用户可能无法体验完整的多端同步能力。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


