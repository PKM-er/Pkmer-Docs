---
uid: 1796981896887000
title: "Obsidian 插件：yuhanbo-opencode"
tags: ["自动化与AI", "文字处理", "效率工具", "obsidian插件"]
description: "用 OpenCode 和笔记聊天、改写选中文本，还能安排定期自动运行的工作流。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：yuhanbo-opencode

> [!Note] 插件名片
> - 插件名称：yuhanbo-opencode
> - 插件作者：余汉波
> - 插件说明：用 OpenCode 和笔记聊天、改写选中文本，还能安排定期自动运行的工作流。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['自动化与AI', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuhanbo758/obsidian-yuhanbo-opencode)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?yuhanbo-opencode)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuhanbo758/obsidian-yuhanbo-opencode/master/README.md)



## 概述

yuhanbo-opencode 将 OpenCode 集成至 Obsidian 侧边栏，让你直接通过自然语言与笔记库交互。核心功能包括基于笔记内容的问答、全文搜索、选中文字的改写与插入，以及将对话记录保存为 Markdown 文件。它本质上是为你现有的笔记库配备了一个可执行具体操作（如查找、引用、重写）的 AI 助手，而非单纯的聊天窗口。

典型场景如：在整理大量文献时，选中一段晦涩的文本，通过命令面板调用插件进行“替换”或“插入”改写后的内容；或者在撰写报告时，输入 `@` 选择相关笔记并提问，快速提取关键信息。对于进阶用户，还可以利用 Markdown 模板和本地 Skills 处理特定格式的数据，将重复性的文本处理工作交给自动化流程。

相比仅能聊天的插件，该工具强调“行动力”，支持直接修改笔记内容并支持通过 WikiLink 或 Dataview 查询结果批量更新笔记。其特色在于本地化运行，激活码验证完全离线，无遥测数据。此外，它允许用户配置 SMTP 邮件通知，在定时任务完成后自动发送结果，适合需要异步处理大量笔记维护工作的场景。

使用前需确保已在桌面端安装并配置好 OpenCode，插件依赖本地服务通信。免费版本已涵盖聊天、搜索和基础改写，但创建定时任务、批量覆盖笔记及邮件通知需购买激活码。若你仅需要简单的 AI 问答而不涉及笔记内容的直接写入或自动化调度，此插件可能过于复杂；同时注意，聊天内容会发送给配置的模型提供商，敏感数据需谨慎处理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


