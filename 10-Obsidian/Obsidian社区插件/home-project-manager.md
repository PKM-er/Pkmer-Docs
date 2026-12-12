---
uid: 1796981856178000
title: "Obsidian 插件：Home Project Manager"
tags: ["效率工具", "界面优化", "obsidian插件"]
description: "一个由纯文本笔记搭建的个人仪表盘和项目页面：包含动态信息流、能承接任务进度的会话笔记，以及一种可供编码智能体写入的更新格式。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Home Project Manager

> [!Note] 插件名片
> - 插件名称：Home Project Manager
> - 插件作者：TheronWang
> - 插件说明：一个由纯文本笔记搭建的个人仪表盘和项目页面：包含动态信息流、能承接任务进度的会话笔记，以及一种可供编码智能体写入的更新格式。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/theronwang/home-project-manager)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?home-project-manager)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/theronwang/home-project-manager/master/README.md)



## 概述

Home Project Manager 将普通的 Markdown 笔记转化为可视化的项目仪表盘，核心功能包括展示项目健康度、截止日期及八周活动趋势图。它通过解析笔记的元数据和文件名，自动聚合整个库的活动流，并支持将项目归档或恢复，确保所有数据保留在纯文本中，无需依赖外部数据库或隐藏状态，让用户在单一界面掌握所有项目进展。

典型场景包括跟踪多个并行项目或管理会议任务。例如，在创建新的会议笔记时，插件会自动列出自上次会议以来已完成的任务和仍未关闭的事项，避免手动重复记录上周的待办清单。此外，完成的任务勾选会被计入活动统计，确保真实的进度不会隐藏在旧笔记中，让图表和动态流始终反映最新的工作状态。

与同类插件相比，其特色在于对编码智能体的原生支持。它提供标准化的更新格式和脚本，允许 Claude Code、Codex 等 AI 代理直接写入进度报告，实现人机协作的自动化记录。同时，该插件强调“无锁定”设计，所有数据均为可读的 Markdown 文件，即使卸载插件，笔记依然保持完整和可用，极大降低了迁移成本。

使用前需注意，该插件依赖特定的文件夹结构和 Frontmatter 格式（如 `type: project`），需手动配置或遵循约定才能正确识别项目。它不适合需要复杂数据库关系、实时多人协同编辑或高度定制化工作流的用户。若你的需求是替代专业的项目管理软件（如 Jira）进行精细的权限管理和流程控制，此插件可能过于轻量，它更适合作为个人知识管理中的轻量级项目追踪工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


