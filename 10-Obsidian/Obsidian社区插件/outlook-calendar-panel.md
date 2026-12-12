---
uid: 1796981876349008
title: "Obsidian 插件：Outlook Calendar Panel"
tags: ["日历与时间", "第三方工具集成", "效率工具", "界面优化", "obsidian插件"]
description: "在侧边栏查看 Outlook 日历的某一天，并把日程拖进笔记里。它会跟着你的每日笔记走。只读模式。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Outlook Calendar Panel

> [!Note] 插件名片
> - 插件名称：Outlook Calendar Panel
> - 插件作者：A B
> - 插件说明：在侧边栏查看 Outlook 日历的某一天，并把日程拖进笔记里。它会跟着你的每日笔记走。只读模式。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '第三方工具集成', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/au2mater/obsidian-outlook-calendar-panel)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?outlook-calendar-panel)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/au2mater/obsidian-outlook-calendar-panel/master/README.md)



## 概述

Outlook Calendar Panel 在侧边栏展示当天的 Outlook 日历，让你无需切换窗口即可快速查看日程。核心功能包括将事件直接拖入笔记生成 Markdown 行，或通过加号按钮在光标处插入，还支持一键插入全天议程。面板会自动跟随当前打开的每日笔记显示对应日期的日程，并高亮显示正在进行的活动，过去的事件则会淡化显示，帮助你清晰区分时间状态。

典型场景如每日晨间规划：打开当天的每日笔记，侧边栏自动同步显示当日日程，你可以将重要的会议直接拖入笔记顶部，形成结构化的待办列表。若某项日程需要详细记录，点击事件可查看组织者信息及描述开头，并可通过“在 Outlook 中打开”链接跳转至完整详情。对于跨午夜的事件，面板会智能标注“从 22:00”或“至 06:00”，避免时间歧义。

相比其他日历插件，该工具具备独特的双向同步视觉反馈：当笔记中包含符合特定格式（如时间加标题）的事件行时，行尾会出现日历图标。点击该图标，侧边栏会自动跳转至对应日期并闪烁定位该事件，极大提升了在长笔记中查找特定日程的效率。此外，插件对已存在于当前笔记中的事件会隐藏加号按钮，防止重复插入，且严格遵循只读原则，绝不修改或创建 Outlook 中的任何数据。

使用前需注意，该插件仅支持只读访问，无法在 Outlook 中创建或修改事件。它需要用户自行在 Microsoft Entra 中注册应用并配置权限，且依赖 Microsoft 账户登录。若你的组织策略禁止设备代码登录，或你需要在 Obsidian 中直接编辑、删除 Outlook 日程，此插件并不适合。此外，缓存仅保留最近七天的数据，且图标匹配依赖特定的文本格式，非标准格式的日程行可能无法触发视觉反馈。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


