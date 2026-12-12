---
uid: 1796981845244000
title: "Obsidian 插件：Backgammon XGID Display"
tags: ["图表与可视化", "数据处理", "效率工具", "obsidian插件"]
description: "绘制西洋棋局面，并基于 XGID 代码块进行 eXtreme Gammon 分析。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Backgammon XGID Display

> [!Note] 插件名片
> - 插件名称：Backgammon XGID Display
> - 插件作者：johnhscottdev
> - 插件说明：绘制西洋棋局面，并基于 XGID 代码块进行 eXtreme Gammon 分析。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/johnhscottdev/obsidian-backgammon)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?backgammon-xgid)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/johnhscottdev/obsidian-backgammon/master/README.md)



## 概述

Backgammon XGID Display 允许你在 Obsidian 笔记中直接渲染西洋双陆棋的棋盘局面。只需将 eXtreme Gammon 软件生成的 XGID 字符串粘贴到标记为 `xgid` 的代码块中，插件便会自动绘制出对应的棋盘布局。如果代码块内还包含了分析数据，插件会同步展示这些内容，让你无需切换软件即可在笔记中直观查看棋局状态，实现了从文本代码到可视化棋盘的无缝转换。

想象一下，你正在整理一局精彩的对局复盘。你可以直接从 eXtreme Gammon 复制带有分析数据的 XGID 字符串，粘贴到笔记中，瞬间就能看到棋盘以及每一步的胜率、置信度和最佳走法建议。无论是记录开局策略，还是分析中盘的骰子决策，你都能在笔记中保留完整的视觉上下文，方便日后回顾和对比不同局面的优劣。

该插件的核心优势在于对 eXtreme Gammon 输出格式的高度兼容，不仅支持简单的棋盘显示，还能完整呈现包含胜率计算和骰子决策（Cube Action）的详细分析文本。它同时支持桌面端和移动端，确保你在任何设备上打开笔记时，棋盘和分析数据都能正常渲染，无需担心格式错乱或图片加载问题，保持了笔记库在不同平台间的一致性。

需要注意的是，该插件仅作为展示工具，不具备棋局计算或分析功能，所有数据必须预先由 eXtreme Gammon 生成。如果你希望直接在笔记中模拟走棋、计算胜率或进行实时对战分析，此插件无法满足需求。此外，请确保 XGID 字符串格式正确且分析数据与 XGID 位于同一代码块内，否则可能导致棋盘显示异常或分析内容缺失。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


