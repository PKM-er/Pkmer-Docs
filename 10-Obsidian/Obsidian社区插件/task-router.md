---
uid: 1796981887691002
title: "Obsidian 插件：TaskRouter"
tags: ["任务管理", "模板与链接处理", "效率工具", "obsidian插件"]
description: "将带标签的任务移动到收集它们的笔记中，按最新优先排列在“Tasks”标题下，并在你原本写下任务的位置留下一个链接。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TaskRouter

> [!Note] 插件名片
> - 插件名称：TaskRouter
> - 插件作者：Kevin Mulholland
> - 插件说明：将带标签的任务移动到收集它们的笔记中，按最新优先排列在“Tasks”标题下，并在你原本写下任务的位置留下一个链接。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['任务管理', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/27escape/task-router-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?task-router)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/27escape/task-router-obsidian/master/README.md)



## 概述

TaskRouter 旨在解决任务记录与执行地点分离的问题，核心功能是将带有特定标签的任务自动迁移至指定的收集笔记中。它通过识别目标笔记中的 `taskrouter` 属性，将匹配标签的任务移至该笔记的 `## Tasks` 标题下，并在原位置保留反向链接，确保信息流转的完整性与可追溯性。

典型场景如会议记录管理：在周记或会议笔记中写下 `- [ ] 跟进许可证 #acme`，插件会自动将其移至专门负责 Acme 项目的笔记中。原会议笔记仅保留指向新位置的链接，既保持了会议记录的简洁，又让项目笔记集中了所有相关待办，无需手动复制粘贴或维护双向链接。

相比同类插件，TaskRouter 具备严格的路由安全机制。它要求任务必须且仅包含一个被认领的路由标签，若出现冲突或标签歧义，任务会被拦截并列入问题面板，防止错误移动。此外，它支持桌面与移动端，兼容 Tasks 插件，且所有操作均在本地运行，无需依赖外部服务。

使用前需注意，插件默认开启预览模式，需手动关闭才会执行移动。它不适合需要即时、无延迟同步的场景，因为存在静默等待期以避免误操作。若你的工作流依赖多设备同时编辑同一任务，或需要复杂的多标签路由逻辑，此插件可能无法满足需求，建议谨慎评估后再安装。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


