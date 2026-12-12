---
uid: 1796981885215002
title: "Obsidian 插件：Shadow Meetings"
tags: ["第三方工具集成", "日历与时间", "自动化与AI", "效率工具", "obsidian插件"]
description: "展示由 Shadow Mac 应用录制的会议，包括其 AI 笔记和文字记录，以周时间线和人物卡片的形式呈现。需要 Shadow（Apple Silicon，macOS 14.2+）。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Shadow Meetings

> [!Note] 插件名片
> - 插件名称：Shadow Meetings
> - 插件作者：Jay Song
> - 插件说明：展示由 Shadow Mac 应用录制的会议，包括其 AI 笔记和文字记录，以周时间线和人物卡片的形式呈现。需要 Shadow（Apple Silicon，macOS 14.2+）。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '日历与时间', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/taper-labs/shadow-obsidian-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?shadow-meetings)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/taper-labs/shadow-obsidian-plugin/master/README.md)



## 概述

Shadow Meetings 将 Shadow Mac 应用记录的会议数据转化为可视化的周时间线与人物卡片，核心功能在于以 Bases 视图呈现会议的时间分布、时长及参会者，并提供按人物聚合的互动卡片。它不直接处理录音或转录，而是读取 Shadow 已写入 Obsidian 的会议页、人物页及关联属性，在库根目录生成一个 `.base` 文件，让用户无需手动整理即可直观掌握一周的会议全貌，并支持通过点击卡片或时间块直接跳转至对应的会议或人物详情页。

典型场景包括快速回顾本周工作节奏与人际互动。例如，当你需要准备周一的周会时，可通过时间线视图一眼看清上周所有会议的密集程度与重叠情况，避免日程冲突；或者在查看某位同事的人物卡片时，直接看到你们最近一次会议的时间与标题，点击即可调出当时的转录与笔记，无需在文件夹中翻找历史记录，极大提升了跨时间维度的信息检索效率。

相比同类插件，Shadow Meetings 的最大特色是“零侵入”与“原生集成”。它严格遵循 Shadow 的文件结构，绝不修改 Shadow 管理的页面，因此不会与 Shadow 的同步机制产生冲突。此外，它深度适配 Obsidian 的 Bases 核心插件，生成的视图文件完全属于用户，可自由编辑；同时提供上下文面板，在打开人物页时自动列出与该人的所有历史会议，在打开会议页时显示每位参会者的上次互动时间，这种基于邮件地址精准匹配人物的逻辑，确保了同名不同人时的数据隔离与准确性。

使用前需注意，该插件强依赖 Shadow Mac 应用（仅限 Apple Silicon 且 macOS 14.2+），本身不具备录音或 AI 转录能力，且需订阅 Shadow 服务才能使用 AI 笔记功能。它仅支持桌面端，不适合移动端用户或希望脱离 Shadow 生态独立使用录音功能的场景。插件完全离线运行，无网络请求与遥测，仅在你手动执行命令时写入 `.base` 文件或更新每日笔记链接，适合追求数据隐私与本地化工作流的 macOS 用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


