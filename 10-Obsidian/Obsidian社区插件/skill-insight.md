---
uid: 1796981885870001
title: "Obsidian 插件：Skill Insight"
tags: ["图表与可视化", "数据分析", "自动化与AI", "obsidian插件"]
description: "自动检测已安装的技能，挖掘近期智能体会话记录中的技能使用情况，并可视化展示使用量、会话及修订历史。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Skill Insight

> [!Note] 插件名片
> - 插件名称：Skill Insight
> - 插件作者：Vito Wang
> - 插件说明：自动检测已安装的技能，挖掘近期智能体会话记录中的技能使用情况，并可视化展示使用量、会话及修订历史。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图表与可视化', '数据分析', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/minybear/obsidian-skill-insight)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?skill-insight)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/minybear/obsidian-skill-insight/master/README.md)



## 概述

Skill Insight 是一款专为桌面端 Obsidian 设计的插件，旨在将你的 AI 代理会话转化为可视化的洞察仪表盘。它自动扫描配置目录中的技能文件，生成对应的仪表盘卡片，并通过挖掘最近七天的本地会话记录来追踪技能的使用频率、所属会话及版本演变。该插件无需手动确认即可初始化，能够回溯统计卡片创建前的历史使用数据，并在后续每次打开仪表盘时增量摄取新记录，从而直观展示你如何依赖特定技能以及这些技能随时间的演化轨迹。

典型使用场景包括回顾过去一周的工作习惯，例如查看哪些编码辅助技能在特定项目中被高频调用，或通过热力图发现某日异常的高活跃度并下钻至具体会话细节。另一个场景是监控技能库的健康度，当插件检测到 `SKILL.md` 文件发生未注册的变更时，会以黄色草稿形式提示差异预览，待你填写变更原因和验证结果后，才将其正式记录为新的版本修订，帮助你有序管理技能库的迭代历史。

相比同类插件，Skill Insight 的特色在于其严格的隐私保护机制与精细的信号检测算法。所有数据解析均在本地完成，不产生任何网络请求，且绝不写入你的笔记库，所有数据仅存储于插件私有文件夹中。在信号识别上，它优先统计显式的工具调用和 `$skill-name` 指令，忽略目录列表和工具输出等噪音，并具备去重逻辑以避免同一会话中的重复计数。此外，它支持 Codex CLI、Claude Code 及 DSH 等多种代理的会话记录解析，提供了从概览排名到单技能时间线的多维度视图。

使用前的注意事项是，该插件仅支持桌面端环境，且依赖 Node.js 的文件系统访问权限，移动端用户无法使用。它目前仅支持挖掘 Codex CLI、Claude Code 和 DSH 的会话记录，其他 Claudian 后端尚在计划中。此外，对于压缩为 `.zst` 格式的 Codex 存档会被跳过，而 DSH 会话需要 Node.js 22.15 或更高版本的支持。如果你主要依赖移动端进行笔记管理，或使用的 AI 代理不在上述支持列表中，该插件可能无法满足你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


