---
uid: 1796981886593010
title: "Obsidian 插件：StudyPilot"
tags: ["学习与教育", "任务管理", "日历与时间", "效率工具", "obsidian插件"]
description: "自动追踪你的复习会话，每次结束后进行自测，并更新每个笔记的进度和下次复习日期。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：StudyPilot

> [!Note] 插件名片
> - 插件名称：StudyPilot
> - 插件作者：Clément Cornille
> - 插件说明：自动追踪你的复习会话，每次结束后进行自测，并更新每个笔记的进度和下次复习日期。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学习与教育', '任务管理', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cyber-obs/StudyPilot)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?study-pilot)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cyber-obs/StudyPilot/master/README.md)



## 概述

StudyPilot 旨在自动化复习流程，通过记录学习时长、生成随堂测验以及更新笔记属性来管理复习进度。打开笔记即自动开始计时，结束时会基于笔记内容生成简短问答，用户自评后，插件会自动计算并写入下次复习日期及进度百分比，无需手动维护复习计划。

典型场景包括备考或学习新技能时，例如复习历史章节或编程概念。你可以直接打开相关笔记开始学习，结束后进行快速自测，插件会根据你的得分自动安排未来的复习时间点。此外，它还会生成一个追踪笔记，列出所有待复习和已逾期的笔记，帮助你在启动应用时快速了解当天的复习任务。

该插件的特色在于其灵活的卡片解析机制，支持多种格式，且卡片语法与 Spaced Repetition 插件完全兼容，两者可无缝共用同一套笔记。用户可以选择由 StudyPilot 自行调度复习，或委托给 Spaced Repetition 插件处理，从而保留后者的标签和日期系统。这种兼容性使得它既能独立使用，也能作为现有间隔重复工作流的增强组件，提供额外的进度追踪和会话管理功能。

使用前需注意，该插件依赖笔记中特定的格式（如 Callout、特定分隔符）来提取问题，若笔记结构混乱，可能只能生成“凭记忆总结”这类低质量问题。此外，若选择委托 Spaced Repetition 插件调度，插件需调用其内部命令，这依赖于 Obsidian 的内部特性，若该插件缺失则会自动回退到自身调度。它不适合需要复杂数据统计或跨设备同步的用户，因为所有数据仅存储在本地 Vault 中，无网络功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


