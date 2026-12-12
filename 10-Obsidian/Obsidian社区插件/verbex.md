---
uid: 1796981894989000
title: "Obsidian 插件：Verbex"
tags: ["自动化与AI", "文字处理", "编辑工具", "效率工具", "obsidian插件"]
description: "一个用于文档工作的 AI 智能体，它把你的仓库当作工作区：回答有据可依，事实基于工具，编辑需你批准且可恢复。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Verbex

> [!Note] 插件名片
> - 插件名称：Verbex
> - 插件作者：everydaymind
> - 插件说明：一个用于文档工作的 AI 智能体，它把你的仓库当作工作区：回答有据可依，事实基于工具，编辑需你批准且可恢复。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/everydaymind/obsidian-verbex)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?verbex)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/everydaymind/obsidian-verbex/master/README.md)



## 概述

Verbex 是一款以你的 Obsidian 仓库为工作区的 AI 文档代理。它不仅能基于笔记、数据文件和文档提供有据可依的回答，还能直接执行文档操作。与常见的聊天机器人不同，Verbex 强调“工具化事实”，通过确定性工具处理计数、日期计算等任务，避免模型猜测。所有文件修改都会以差异对比形式展示，经你批准后才应用，并自动创建检查点，确保每一步操作都可追溯和恢复。

典型场景包括基于现有笔记生成报告或整理数据。例如，你可以询问“统计每个状态下的政策数量”，它会读取 Bases 数据并给出准确数字；或者要求“从 CSV 文件生成年度投资堆叠柱状图”，它会调用 Chart Hands 插件生成可交互的 Plotly 图表。此外，它还能自动遵循仓库约定，如根据文件夹结构和新笔记的属性模板，将新笔记归档到正确位置并填充相应属性。

相比同类插件，Verbex 的核心特色在于深度集成 Obsidian 核心插件生态。它能直接读取 Bases、Canvas、Daily Notes 等核心功能的数据，并支持通过 MCP 服务器接入其他插件的工具。其“仓库约定”功能允许 AI 学习你的笔记组织逻辑，使生成内容更符合个人习惯。此外，它支持在聊天中直接校验插件语法，并允许用户定义可复用的 Skills 和 Workflows，将复杂的多步骤操作标准化。

需要注意的是，Verbex 仅支持桌面端，且界面语言跟随 Obsidian 设置（韩语或英语）。它不适合需要实时协作或移动端使用的场景。对于不涉及文件修改、仅追求快速问答的用户，其审批流程可能显得繁琐。此外，部分高级功能如图表生成需配合 Chart Hands 插件使用，且对 Obsidian 核心插件的启用状态有一定依赖，使用前需确保相关核心插件已开启。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


