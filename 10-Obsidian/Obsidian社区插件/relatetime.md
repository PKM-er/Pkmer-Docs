---
uid: 1796981881288000
title: "Obsidian 插件：RelateTime"
tags: ["图表与可视化", "日历与时间", "图谱", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：RelateTime

> [!Note] 插件名片
> - 插件名称：RelateTime
> - 插件作者：liushisan
> - 插件说明：
> - 插件分类：['图表与可视化', '日历与时间', '图谱', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/deepsealight/obsidian-relatetime)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?relatetime)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/deepsealight/obsidian-relatetime/master/README.md)



## 概述

RelateTime 专为小说作者和世界观构建者设计，核心功能是将 Markdown 笔记中的人物属性转化为随时间动态演变的角色关系图谱。它不仅能可视化人物间的静态联系，还能通过底部的时间轴展示关系在不同历史时期的状态变化。插件采用 React 与 D3.js 构建，将枯燥的文本数据转化为直观的动态网络，帮助用户直观把握复杂的人物脉络。

以创作长篇网文为例，当你需要梳理某位角色从出生到成年的经历时，只需拖动时间轴，图谱会实时显示该时间点下有效的师徒、夫妻等关系。若涉及跨代际或复杂的姻亲关系，插件能自动补全未明确写出的逻辑链条。例如，设定了“张三”是“李四”的师父，且“李四”是“王五”的父亲，插件可辅助推断出“张三”与“王五”的师祖关系，避免手动核对遗漏。

相比传统静态图谱，RelateTime 的最大特色在于其混合推理引擎与冲突检测机制。本地规则引擎零延迟处理确定性逻辑，而集成 LLM 后可进行全局知识补全，自动推断旁系及跨代关系。此外，插件具备智能校验能力，若发现性别设定与关系标签矛盾（如男性角色被标记为妻子），会以红色警告线高亮显示，并悬浮展示详细冲突分析，有效防止逻辑漏洞。

使用前需确保笔记 Frontmatter 包含规范的人物属性，且深度推理功能需配置 OpenAI 兼容的 LLM API。该插件不适合仅需简单联系人管理或无时间维度需求的用户，也不适合完全离线且无法配置本地模型环境的使用场景。若人物关系极其简单，其复杂的布局与推理功能可能显得冗余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


