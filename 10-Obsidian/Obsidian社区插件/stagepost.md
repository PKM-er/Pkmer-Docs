---
uid: 1796981886375002
title: "Obsidian 插件：Stagepost"
tags: ["任务管理", "图表与可视化", "效率工具", "obsidian插件"]
description: "展示每个任务在“梳理 → 规格 → 工单 → 实现 → 评审”流程中的当前阶段，以阶段轨迹的形式渲染在任务标题下方。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Stagepost

> [!Note] 插件名片
> - 插件名称：Stagepost
> - 插件作者：muzaijian
> - 插件说明：展示每个任务在“梳理 → 规格 → 工单 → 实现 → 评审”流程中的当前阶段，以阶段轨迹的形式渲染在任务标题下方。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['任务管理', '图表与可视化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/muzaijian/obsidian-stagepost)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?stagepost)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/muzaijian/obsidian-stagepost/master/README.md)



## 概述

Stagepost 旨在解决计划驱动型工作流中“任务实际进度不明”的痛点。它通过读取磁盘上已存在的规格文档、工单状态及阻塞关系，在任务标题下方渲染出一条直观的“阶段轨迹”。该插件不创建或修改任何文件，仅作为只读视图，将分散在文件系统中的工作痕迹转化为可视化的进度条，让你无需依赖记忆即可快速掌握当前任务处于 Grill、Spec、Tickets、Implement 还是 Review 阶段。

典型场景适用于遵循“grill → spec → tickets → implement → review”流程的项目。例如，当你打开一个名为“用户实名制”的任务时，若 `.scratch` 目录下已存在对应的规格文件和部分完成的工单，插件会自动显示“full”轨道，直观呈现“3/8 工单完成，2 个阻塞”的状态；若是一个简单的两小时修复任务，未拆分工单，则自动匹配“lite”轨道，仅显示 Grill 和 Implement 两个阶段，避免无关的空置阶段干扰视线。

相比同类插件，Stagepost 的核心特色在于“双轨自适应”与“零写入”。它能根据是否存在特性文件夹自动切换长/短轨道，且随着文件创建自动升级轨道，无需手动切换设置。此外，它严格限制读取范围，仅访问配置的 scratch 根目录，不读取系统环境变量或用户信息，确保隐私安全。对于推断错误的情况，支持通过 `stage:` 或 `flow:` 字段手动固定状态，提供精确控制。

使用前需注意，该插件仅支持桌面端，因移动端无法访问 vault 外部文件系统。它要求任务标题与特性文件夹名称一致，或通过 `feature:` 字段显式指定，否则无法渲染。若你的工作流不依赖 `.scratch` 目录结构，或不需要跨仓库任务管理，此插件可能不适用。此外，若仓库分散在不同 Obsidian vault 中，需在每个 vault 中单独安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


