---
uid: 1796981891667000
title: "Obsidian 插件：Trip Planner"
tags: ["文件管理", "日历与时间", "效率工具", "模板与链接处理", "obsidian插件"]
description: "为每次旅行自动搭建专属文件夹，包含航班、交通信息，并为每一天生成独立笔记，让你从一个仪表盘就能快速跳转到任意一次旅行。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Trip Planner

> [!Note] 插件名片
> - 插件名称：Trip Planner
> - 插件作者：david-peled
> - 插件说明：为每次旅行自动搭建专属文件夹，包含航班、交通信息，并为每一天生成独立笔记，让你从一个仪表盘就能快速跳转到任意一次旅行。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['文件管理', '日历与时间', '效率工具', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/davidpeled/Obsidian-Trip-Planner)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?trip-planner)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/davidpeled/Obsidian-Trip-Planner/master/README.md)



## 概述

Trip Planner 旨在解决旅行笔记结构混乱的问题，通过一键生成标准化的旅行文件夹架构，自动创建包含航班、交通、每日行程及酒店门票等子笔记的完整目录。它提供统一的仪表盘视图，将行程按“进行中”、“即将开始”和“已结束”分组，并显示倒计时与进度，让你能从单一入口快速跳转至任意旅行的具体页面，无需在杂乱的笔记间手动查找。

典型场景如规划“日本 2026”之旅时，只需输入名称、地点和日期，插件即生成包含 Overview、Flights及每日日程的完整文件夹。在旅行期间，你可以直接在仪表盘查看“第 3 天/共 10 天”的状态，并一键跳转至当天的笔记或紧急联系人列表。对于已存在的旧旅行，仪表盘也能自动识别并展示，方便回顾或补充信息，无需重新整理文件夹结构。

相比同类插件，Trip Planner 的特色在于其深度集成 AI 协作能力。生成的文件夹中包含 `AGENTS.md` 文件，指导 AI 代理（如 Claude Code）如何填充笔记内容，并设定了严格的安全护栏，例如禁止读取敏感文档或 PDF。此外，它通过特定的 `type` 属性标记笔记，使得你可以灵活使用 Dataview 或 Bases 进行自定义查询，同时支持嵌套文件夹结构，适应复杂的旅行规划需求。

使用前需注意，删除旅行会移除整个文件夹下的所有内容，包括你手动添加的文件，因此操作需谨慎。该插件主要服务于结构化笔记管理，若你仅需要简单的待办清单或不想建立严格的文件夹层级，可能觉得其生成的文件过多。此外，AI 辅助功能依赖于代理能读取到 `AGENTS.md`，若从 Vault 根目录启动代理，可能无法自动加载该配置，需手动指定路径。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


