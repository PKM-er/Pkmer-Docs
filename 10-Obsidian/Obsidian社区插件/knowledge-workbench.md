---
uid: 1796981859889000
title: "Obsidian 插件：Knowledge Workbench"
tags: ["任务管理", "文件管理", "效率工具", "搜索与排序", "obsidian插件"]
description: "按标签整理笔记，追踪到期和复习任务，并在你的仓库中打开或阅读笔记。所有数据均保存在本地，零网络请求。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Knowledge Workbench

> [!Note] 插件名片
> - 插件名称：Knowledge Workbench
> - 插件作者：Wintmos
> - 插件说明：按标签整理笔记，追踪到期和复习任务，并在你的仓库中打开或阅读笔记。所有数据均保存在本地，零网络请求。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['任务管理', '文件管理', '效率工具', '搜索与排序', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gintmos/knowledge-workbench)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?knowledge-workbench)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gintmos/knowledge-workbench/master/README.md)



## 概述

Knowledge Workbench 是一个完全本地化的笔记管理面板，旨在解决 Obsidian 中任务分散、复习缺乏节奏以及笔记难以快速回顾的问题。它核心功能包括聚合笔记中的待办事项、执行固定间隔的间隔复习，以及提供笔记朗读功能。所有数据均保留在本地库中，无需注册账号或依赖云端服务，确保隐私安全。

典型场景如下：当你需要处理截止日期时，打开“待办”页签，即可看到所有逾期或今日到期的任务，点击任务名可直接跳转至原文对应行进行编辑；若希望定期回顾重要笔记，点击“开始复习”后，系统会按 1、2、4 天等固定间隔在“复习”页签提醒你，完成复习后自动安排下一轮，无需手动计算时间。

相比同类插件，其最大特色是“零网络请求”的默认离线模式，仅在使用朗读功能且用户主动选择时才会联网。此外，它支持将提醒导出为 .ics 日历文件，解决了关闭 Obsidian 后无法接收推送提醒的痛点。复习间隔采用固定算法，不依赖复杂的自适应逻辑，简单透明，适合喜欢确定性工作流的笔记用户。

使用前需注意，关闭 Obsidian 后不会有任何推送提醒，必须手动将生成的日历文件导入手机或电脑系统日历才能收到通知。此外，Edge 自然语音仅在电脑端可用，手机端需配置自定义语音服务。该插件不提供云端数据导入、AI 摘要或自动轮询功能，不适合依赖云端同步或需要智能分析笔记内容的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


