---
uid: 1796981857886002
title: "Obsidian 插件：Inkback"
tags: ["编辑工具", "移动端优化", "效率工具", "obsidian插件"]
description: "用钢笔或 Apple Pencil 直接在 Markdown 笔记上书写。墨迹会牢牢锚定在对应的行上，并保存为 JSON 侧车文件，供审阅代理读取。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inkback

> [!Note] 插件名片
> - 插件名称：Inkback
> - 插件作者：dreamyskyline
> - 插件说明：用钢笔或 Apple Pencil 直接在 Markdown 笔记上书写。墨迹会牢牢锚定在对应的行上，并保存为 JSON 侧车文件，供审阅代理读取。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '移动端优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/abhaymettu/obsidian-inkback)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inkback)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/abhaymettu/obsidian-inkback/master/README.md)



## 概述

Inkback 允许用户直接在 Markdown 笔记上使用钢笔或 Apple Pencil 进行手写标注。其核心机制是将笔迹锚定在特定的文本行上，当上方内容发生变动时，笔迹会随之移动，确保标注始终贴合原文。所有手写内容以 JSON 格式存储在笔记旁的独立文件中，这种结构化的数据形式使得自动审查代理能够读取并理解用户的标记意图。

典型场景包括对 AI 生成的计划进行人工复核：你可以圈出存疑的术语、在空白处画箭头或打勾，随后通过“发送”功能将标记提交给代理，代理会在对应位置回复，你再进行下一轮标记或批准。此外，它也适合作为独立的书写层，用于在笔记中快速添加高亮、下划线或手绘图示，无需切换至专门的绘图软件。

与同类插件相比，Inkback 的特色在于其专为“人机协作审查”设计的工作流。它支持多轮次管理，能通过“变暗”功能区分不同审查阶段的笔迹，避免视觉混乱。色彩方案采用对色觉障碍友好的 Okabe-Ito 色板，且兼容 Pencil Layer 的 v2 存储格式，意味着现有的 Pencil Layer 笔迹可以直接打开，无需迁移数据。

使用前需注意，笔迹仅锚定在编辑视图中，阅读视图下只能查看无法绘制。由于笔迹依赖文本行的哈希值定位，若笔记结构发生剧烈重构，部分笔迹可能无法完美跟随。此外，该插件主要面向需要与代理交互或进行精细手写标注的用户，若仅需简单的图片插入或无需与外部系统联动的纯手写记录，其复杂的 JSON 侧车文件机制可能显得多余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


