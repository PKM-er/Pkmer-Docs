---
uid: 1796981879109004
title: "Obsidian 插件：Projects Milestones and GPT Tasks"
tags: ["任务管理", "效率工具", "数据处理", "obsidian插件"]
description: "在仪表盘视图里追踪项目、里程碑和 GPT 任务。数据就存在带 frontmatter 的纯文本笔记里，没有锁定风险。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Projects Milestones and GPT Tasks

> [!Note] 插件名片
> - 插件名称：Projects Milestones and GPT Tasks
> - 插件作者：Tom Dibble Dempsey
> - 插件说明：在仪表盘视图里追踪项目、里程碑和 GPT 任务。数据就存在带 frontmatter 的纯文本笔记里，没有锁定风险。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['任务管理', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tdempsey/Project-Milestones)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?project-milestone-gpt-tracker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tdempsey/Project-Milestones/master/README.md)



## 概述

Projects Milestones and GPT Tasks 为 Obsidian 仓库提供了一个直观的仪表盘视图，专门用于追踪项目、里程碑及 GPT 任务。其核心机制完全基于纯 Markdown 笔记与 Frontmatter，无需依赖外部数据库。通过直接编辑笔记的元数据，仪表盘会自动刷新状态，实现了数据与展示的实时同步，让用户在保持笔记自由度的同时获得结构化的管理体验。

典型使用场景包括个人知识管理或小型团队协作。例如，你可以创建一个“产品发布”项目，在其下添加多个里程碑，并关联具体的 GPT 任务。当某个里程碑过期未完成时，仪表盘会自动将其标记为“Overdue”并列入“Needs attention”列表，帮助你快速识别阻塞项或高风险任务，无需手动整理进度。

相比同类插件，该工具的最大特色在于“零锁定”与自动化计算。项目进度既可手动设定，也可根据下属里程碑的完成比例自动推导；同时，它会自动统计关联到特定项目的 GPT 任务数量。此外，界面设计遵循 Obsidian 主题风格，支持明暗模式切换，并采用独特的红色作为强调色，确保在视觉上的统一性与辨识度。

使用前需注意，该插件要求数据严格存放在指定的三个文件夹中，且依赖 Frontmatter 格式，若笔记结构不规范可能导致数据无法显示。它不适合需要复杂工作流自动化、多用户实时协同编辑或移动端重度操作的用户。由于数据分散在独立笔记中，若需跨设备同步，必须确保同步工具包含隐藏的插件配置文件夹及所有相关笔记，否则仪表盘状态将无法正确恢复。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


