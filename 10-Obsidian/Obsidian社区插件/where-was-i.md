---
uid: 1796981896136005
title: "Obsidian 插件：Where Was I"
tags: ["导航与状态栏", "效率工具", "界面优化", "obsidian插件"]
description: "打开仓库时，它会显示你上次停下的位置和下一步该做什么，让你一键无缝接上进度。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Where Was I

> [!Note] 插件名片
> - 插件名称：Where Was I
> - 插件作者：Captain H. Barter
> - 插件说明：打开仓库时，它会显示你上次停下的位置和下一步该做什么，让你一键无缝接上进度。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['导航与状态栏', '效率工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gudetamafu/where-was-i)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?where-was-i)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gudetamafu/where-was-i/master/README.md)



## 概述

Where Was I 旨在解决重新打开 Obsidian 库时“不知道上次写到哪里”的痛点。它会在库启动时自动展示面板，列出你最近编辑的项目、具体笔记、停留时长以及预设的下一步计划。点击“Pick up where I left off”按钮，光标会直接定位到你上次停止的那一行，让你无需翻找即可无缝继续工作。

典型场景如撰写长篇小说或处理复杂工作文档。例如，你在《小说》项目的第七章草稿中停笔，三天后重新打开库，面板会直接显示“Next: fix the ending”，一键点击即可回到该章节的特定段落。此外，若你在阅读时突然想到灵感，可使用“Park a thought”功能，用一行文字快速记录想法并关联当前章节，稍后在列表中统一处理，避免打断当前写作流。

相比同类插件，Where Was I 的核心优势在于零配置与数据透明。它无需手动标记，通过打开或编辑笔记自动追踪位置，且能智能跟随文件重命名与移动。所有记录仅存储在库内两个纯 Markdown 文件中，不仅人类可读，也方便 AI 助手或脚本通过命令行接口查询状态，完全无网络调用和遥测数据，隐私安全极高。

使用前需注意，该插件将顶层文件夹视为独立项目，若项目嵌套在特定文件夹下，需在设置中指定“Folders that hold projects”。它不适合需要精细追踪每个子文件夹状态或依赖复杂标签系统管理的用户。若你的库结构扁平且项目划分不清晰，其自动分组逻辑可能不符合预期，建议先整理好文件夹结构再启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


