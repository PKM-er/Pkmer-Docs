---
uid: 1796981876070000
title: "Obsidian 插件：Open Threads"
tags: ["任务管理", "日历与时间", "效率工具", "obsidian插件"]
description: "记住和每个人之间还没聊完的事：每个话题单独建一个笔记，把截止日期、后续跟进和定期回访都列在对应的笔记里。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Open Threads

> [!Note] 插件名片
> - 插件名称：Open Threads
> - 插件作者：Arnaud 
> - 插件说明：记住和每个人之间还没聊完的事：每个话题单独建一个笔记，把截止日期、后续跟进和定期回访都列在对应的笔记里。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/arnaudmm/obsidian-open-threads)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?open-threads)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/arnaudmm/obsidian-open-threads/master/README.md)



## 概述

Open Threads 旨在解决“与特定人物相关的待办事项容易遗忘”的痛点。它将每个未结事项（如请求协助、等待回复或计划中的跟进）记录为独立的笔记线程，并关联到对应的人物笔记中。插件通过属性（Properties）管理截止日期、跟进时间和状态，确保所有未结事项在人物笔记中清晰可见，避免遗漏任何需要回应的请求或承诺。

典型场景包括：你向同事 Marc 请求 API 访问权限，创建一个线程并设定两周后到期；或者你答应向朋友发送设计稿，设定一周后跟进。在人物笔记中插入 `threads` 代码块，即可看到所有未结事项，超期项会标红提醒。完成事项后，只需勾选复选框，插件会自动记录关闭时间并归档，同时保留最近 30 天的已关闭记录供查阅。

相比其他任务管理插件，Open Threads 的特色在于其“人物中心化”的管理逻辑。它不依赖复杂的数据库，而是利用 Obsidian 原生的笔记和属性系统，使得线程笔记可被搜索和 Bases 插件识别。此外，它支持全局视图，允许在周记或主页中通过 `with: all` 参数汇总所有人物的未结事项，方便进行全局回顾和优先级排序，且日期选择器智能处理周末，自动将跟进日移至周一。

使用前需注意，该插件要求 Obsidian 1.13 或更高版本，且需要手动为每个人物笔记添加 `type: person` 属性。它不适合管理没有明确“责任人”的通用项目任务，也不适合需要复杂工作流或多人协作审批的场景。如果你更习惯使用看板视图或需要精细化的子任务分解，此插件可能显得过于简洁。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


