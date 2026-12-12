---
uid: 1796981888255004
title: "Obsidian 插件：Threat Modelling"
tags: ["图表与可视化", "安全与隐私", "效率工具", "obsidian插件"]
description: "在笔记里写威胁模型，把它们看作 C4 风格的架构图、时序图和数据流图，并附带一份 STRIDE 威胁报告。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Threat Modelling

> [!Note] 插件名片
> - 插件名称：Threat Modelling
> - 插件作者：Kevin Mulholland
> - 插件说明：在笔记里写威胁模型，把它们看作 C4 风格的架构图、时序图和数据流图，并附带一份 STRIDE 威胁报告。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '安全与隐私', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/27escape/threat-model-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?threat-model)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/27escape/threat-model-obsidian/master/README.md)



## 概述

Threat Modelling 允许你在笔记中直接编写威胁模型，并将其可视化为 C4 风格的结构图、序列图和数据流图。它基于 STRIDE 框架生成威胁报告，帮助你系统化地识别系统组件、信任边界及数据流动中的潜在安全风险。这种“即写即绘”的方式，让安全分析不再是独立于文档之外的孤立任务，而是融入日常笔记工作流的自然部分。

想象你正在设计一个用户登录系统，只需在笔记中用简单的语法描述用户、API 和数据存储之间的关系，插件便会立即渲染出带有风险标记的结构图。例如，当你在数据流中标记出“密码传输”这一环节时，插件能直观展示该路径上的加密状态，并自动关联相关的威胁项。这种即时反馈机制，使得在架构设计早期阶段就能发现并评估潜在漏洞，大幅降低了后期修复成本。

与仅生成静态图表的工具不同，该插件支持通过点击图表直接编辑模型，实现了可视化与文本的双向同步。它还能将分析结果导出为包含风险矩阵和行动计划的独立笔记报告，方便非技术背景的利益相关者阅读。此外，插件完全本地运行，利用 Obsidian 内置的 Mermaid 渲染器，无需依赖外部网络服务，确保了敏感架构信息的安全性。

需要注意的是，该插件要求 Obsidian 1.15 或更高版本，且主要面向桌面端用户，移动端虽可查看但下载功能受限。如果你只需要简单的流程图绘制，或者希望使用 AI 自动从代码库生成模型，可能需要考虑其配套的 Web 应用或 AI 技能模块，而非仅依赖此插件。它更适合那些希望将威胁建模作为日常文档习惯，且对数据隐私有较高要求的开发者或安全工程师。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


