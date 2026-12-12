---
uid: 1796981854300000
title: "Obsidian 插件：Heading Status Tracker"
tags: ["学习与教育", "任务管理", "导航与状态栏", "效率工具", "obsidian插件"]
description: "在 Markdown 标题旁追踪已读、已写以及缺失或多余的复习主题，并提供进度统计和导航命令。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Heading Status Tracker

> [!Note] 插件名片
> - 插件名称：Heading Status Tracker
> - 插件作者：Atharva Savnerkar 
> - 插件说明：在 Markdown 标题旁追踪已读、已写以及缺失或多余的复习主题，并提供进度统计和导航命令。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学习与教育', '任务管理', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ayush4265/heading-status-tracker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?heading-status-tracker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ayush4265/heading-status-tracker/master/README.md)



## 概述

Heading Status Tracker 允许你在 Markdown 标题旁直接标记学习状态，核心功能是将知识点分为“已读”、“已写”和“缺失/额外”三类。它通过简单的按钮交互，帮助你在阅读视图或实时预览中直观地追踪每个章节的掌握程度，并自动统计整体进度，让复习重点一目了然。

典型场景如整理课程笔记或备考复习。例如，当你读完某章的“背景介绍”小节，点击标题旁的 R 按钮即可标记为已读；若发现某处知识点遗漏，可标记为“缺失”。插件会实时计算进度，你可以通过命令快速跳转到下一个未读标题，无需在长文档中手动滚动查找，极大地提升了碎片化时间的利用效率。

相比其他笔记插件，其最大特色是自动化的父级状态同步。当所有子标题标记为“已读”时，父标题会自动更新状态；取消任一子项标记，父级状态也会随之清除。这种层级联动避免了手动维护大纲状态的繁琐。此外，进度数据以 HTML 注释形式存储在 Markdown 源码中，不依赖外部数据库，完全离线运行，隐私安全且易于同步。

使用前需注意，该插件仅支持哈希前缀的标准标题，下划线式标题及代码块内的标题不会被追踪。它不适合需要复杂任务管理或跨文档关联的场景，主要服务于单篇文档内的线性学习追踪。若你偏好完全手动控制状态，需在设置中关闭自动同步功能，以免父级状态被意外覆盖。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


