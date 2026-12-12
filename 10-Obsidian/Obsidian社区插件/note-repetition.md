---
uid: 1796981871830002
title: "Obsidian 插件：Note Repetition"
tags: ["学习与教育", "效率工具", "任务管理", "obsidian插件"]
description: "将整篇笔记加入间隔重复队列，或按固定间隔定期复习。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Repetition

> [!Note] 插件名片
> - 插件名称：Note Repetition
> - 插件作者：Timon Wendland
> - 插件说明：将整篇笔记加入间隔重复队列，或按固定间隔定期复习。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '效率工具', '任务管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/timonwendland/obsidian-note-repetition)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-repetition)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/timonwendland/obsidian-note-repetition/master/README.md)



## 概述

Note Repetition 旨在解决笔记“只写不读”导致的知识遗忘问题，其核心功能是将整篇笔记纳入定期复习队列。你只需在笔记属性中添加特定标记，即可选择固定间隔或间隔重复模式。该插件不依赖闪卡语法，而是直接调度原始 Markdown 文件，确保笔记内容保持原貌，复习计划完全存储在笔记属性中，无需额外转换格式。

典型场景包括保存了一篇改变你认知的深度文章，或记录了一个复杂的概念笔记。例如，你可以将一篇长文设为每月复习一次，或者对关键知识点启用间隔重复。当复习日期到来时，插件会提醒你阅读原文，你只需根据记忆情况选择“困难”、“良好”或“简单”等评级，系统便会自动计算下次复习时间，无需手动拆解内容。

与常见的闪卡插件不同，Note Repetition 专注于“整篇笔记”的回顾，而非碎片化卡片。它基于 SM-2 算法的变体，通过调整记忆难度系数来优化复习间隔，且所有数据均保留在本地 Markdown 文件中，不依赖外部数据库或网络传输。这种设计使得笔记库更加纯粹，便于迁移和备份，同时提供了状态栏提醒、随机抽取笔记等灵活选项，适应不同的复习习惯。

需要注意的是，该插件要求笔记必须包含正确的 YAML 属性才能加入队列，配置错误会导致队列显示报错。它不适合需要频繁拆分笔记为独立闪卡、或依赖复杂卡片语法（如 LaTeX 公式嵌入卡片）的用户。此外，插件目前尚未进入 Obsidian 社区插件列表，需手动安装，且部分高级参数（如基础难度系数）需修改插件配置文件才能调整，对普通用户而言略显繁琐。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


