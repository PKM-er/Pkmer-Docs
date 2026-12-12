---
uid: 1796981876191008
title: "Obsidian 插件：Org Todo Planner"
tags: ["任务管理", "日历与时间", "效率工具", "obsidian插件"]
description: "在 Org 文件里管理待办事项：支持日历和周视图、截止日期、重复任务、列表及子项，还能拖拽操作。需要安装 Org Reader 插件。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Org Todo Planner

> [!Note] 插件名片
> - 插件名称：Org Todo Planner
> - 插件作者：esenonfossiio
> - 插件说明：在 Org 文件里管理待办事项：支持日历和周视图、截止日期、重复任务、列表及子项，还能拖拽操作。需要安装 Org Reader 插件。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['任务管理', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/esenonfossiio/obsidian-org-todo-planner)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?org-todo-planner)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/esenonfossiio/obsidian-org-todo-planner/master/README.md)



## 概述

Org Todo Planner 专为在 Obsidian 中管理待办事项而设计，核心功能是将任务存储在纯文本的 Org 文件中。它提供直观的日历视图（支持月/周切换）和类 Google Tasks 的任务面板，支持截止日期设置、重复任务、子项列表以及拖拽排序。由于底层是标准 Org 格式，所有数据均可在 Emacs 或任意文本编辑器中直接阅读和修改，确保了数据的长期可读性与可迁移性。

典型使用场景包括生活与工作任务的分离管理。例如，你可以创建 `home.org` 和 `work.org` 两个独立文件，分别存放家庭琐事和工作项目。在日历视图中，你可以直观地看到本周所有到期任务，并通过拖拽将“给妈妈打电话”从周五移至周六。若任务包含多个步骤，如“购买食材”，可添加“燕麦”、“牛奶”等子项，逐项勾选完成，进度一目了然。

相比其他依赖专有数据库或复杂配置的插件，Org Todo Planner 的特色在于其开放性与简洁性。它不锁定数据格式，用户无需担心软件停止维护导致数据丢失。此外，它支持将特定文件夹设为“任务文件夹”，该目录下所有 `.org` 文件自动纳入管理，无需手动注册。重复任务功能允许设置每周或每月的周期性提醒，并在日历中自动显示后续日期，适合处理定期家务或会议。

使用前请注意，该插件强依赖 Org Reader 插件，必须同时安装并启用，且需禁用 Orgmode (cm6) 以避免冲突。它不适合需要复杂项目依赖关系、甘特图或团队协作功能的用户。若你偏好 Markdown 原生语法而非 Org 格式，或希望任务数据完全封闭在 Obsidian 内部，此插件可能不是最佳选择。此外，虽然支持移动端，但复杂的多文件管理在手机上操作体验可能不如桌面端流畅。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


