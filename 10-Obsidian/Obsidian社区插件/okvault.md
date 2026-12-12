---
uid: 1796981875744000
title: "Obsidian 插件：okvault"
tags: ["自动化与AI", "搜索与排序", "文件管理", "obsidian插件"]
description: "像智能体那样向仓库的 FAQ 提问（kb_ask），并查看 OKF 捆绑包：包括章节、类型、链接以及需要审阅的笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：okvault

> [!Note] 插件名片
> - 插件名称：okvault
> - 插件作者：baschen-dev
> - 插件说明：像智能体那样向仓库的 FAQ 提问（kb_ask），并查看 OKF 捆绑包：包括章节、类型、链接以及需要审阅的笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '搜索与排序', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/baschen-dev/okvault)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?okvault)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/baschen-dev/okvault/master/README.md)



## 概述

okvault 将你的 Obsidian 库转化为团队与 AI 助手共享的知识库。它允许你在常规笔记中记录内容，同时让 Claude Code 等 AI 助手能够检索这些笔记、获取预设的常见问题解答，并记录其学习成果。该插件的核心在于让你直观地看到 AI 助手所看到的内容，并通过本地运行的伴侣程序确保所有数据仅存储在你的电脑上，无需上传至任何在线服务。

想象一下，当 AI 助手在协助你工作时，你可以直接在插件中询问特定问题，立即获得与助手相同的答案或最相关的笔记片段。例如，你可以使用“Bundle map”视图，在一个圆形地图上查看整个库的结构，文件夹呈弧形分布，笔记按类型着色，并通过曲线展示笔记间的链接。这种可视化方式让你能迅速定位需要关注的笔记，如断链、过时内容或尚未人工审核的草稿。

相比同类插件，okvault 的独特之处在于其“知识缺口”功能，它能列出 AI 助手曾询问但尚无笔记回答的问题，并允许一键将其转化为草稿 FAQ。此外，它提供了详细的笔记检查器，显示笔记的作者、审核者、所有者及格式问题，并支持一键修复。对于使用 Git 的团队，插件还能同步状态并标记待审核笔记，甚至可与 Jira 工单关联，实现从知识管理到工作流跟踪的闭环。

需要注意的是，okvault 仅支持桌面端（Windows、macOS、Linux），且必须手动下载并配置一个名为 okvault 的本地伴侣程序，这比纯插件稍显繁琐。如果你不需要 AI 助手集成、团队协作或复杂的知识图谱可视化，仅希望简单管理个人笔记，那么此插件可能过于复杂。此外，若你的团队已使用 Obsidian Git 插件，需关闭其自动提交功能以避免冲突。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


