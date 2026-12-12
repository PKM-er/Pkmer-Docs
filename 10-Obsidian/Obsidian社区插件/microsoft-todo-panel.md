---
uid: 1796981866887003
title: "Obsidian 插件：Microsoft To Do Panel"
tags: ["任务管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "从侧边栏把 Microsoft To Do 的任务拖进笔记，还能一眼看出哪些任务已经躺在笔记里了。只读模式。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Microsoft To Do Panel

> [!Note] 插件名片
> - 插件名称：Microsoft To Do Panel
> - 插件作者：A B
> - 插件说明：从侧边栏把 Microsoft To Do 的任务拖进笔记，还能一眼看出哪些任务已经躺在笔记里了。只读模式。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['任务管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/au2mater/obsidian-microsoft-todo-panel)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?microsoft-todo-panel)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/au2mater/obsidian-microsoft-todo-panel/master/README.md)



## 概述

Microsoft To Do Panel 在 Obsidian 侧边栏展示你的 Microsoft To Do 任务，支持将任务拖拽至笔记中插入为 Markdown 格式，或通过加号按钮在光标处添加。插件能实时识别笔记中已包含的任务并高亮标记，点击任务可直接定位到对应行。此外，它还支持在笔记中通过图标反向定位到侧边栏的任务，实现双向导航，让任务管理与笔记记录无缝衔接。

典型场景包括：在每日笔记中规划工作时，直接从侧边栏拖入“回复客户邮件”等任务，避免手动复制粘贴；或者在整理项目文档时，通过搜索框输入 `list:{{title}}` 快速筛选出与当前笔记同名的任务列表，高效关联上下文。若开启“紧凑模式”，面板还会自动只显示当前笔记涉及的任务，减少视觉干扰。

相比其他同步插件，该插件的核心特色是“只读”与“双向定位”。它绝不修改 To Do 中的任何数据，确保任务状态以微软平台为准，避免冲突。同时，其强大的搜索功能支持 `due-date:`、`is:` 等高级语法，且能根据当前笔记名称动态匹配任务，这是许多静态列表插件不具备的灵活性。

使用前需注意，该插件需要用户自行在 Microsoft Entra 注册应用并配置权限，初始设置稍显繁琐，适合有一定技术基础的用户。它不适合希望直接在 Obsidian 内完成、编辑或删除 To Do 任务的用户，因为插件不具备写入能力。此外，若你的组织策略禁止设备代码登录，或你主要依赖移动端而非桌面端工作，此插件可能无法发挥最大效用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


