---
uid: 1796981890875000
title: "Obsidian 插件：Track Record"
tags: ["效率工具", "任务管理", "日历与时间", "obsidian插件"]
description: "将工作间隔和笔记状态历史记录为相互链接的 Markdown 记录。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Track Record

> [!Note] 插件名片
> - 插件名称：Track Record
> - 插件作者：Committed Sins
> - 插件说明：将工作间隔和笔记状态历史记录为相互链接的 Markdown 记录。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['效率工具', '任务管理', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/committed-sins/obsidian-plugin-track-record)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?track-record)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/committed-sins/obsidian-plugin-track-record/master/README.md)



## 概述

Track Record 将工作时长与笔记状态变化记录为独立的 Markdown 文件，而非直接修改源笔记。它通过启动和停止计时器来追踪跨设备的工作区间，并允许手动添加时间记录或状态事件。所有数据均以链接笔记的形式存储在库中，保持源文件不变，同时支持通过属性配置灵活定义字段结构，实现工作流与时间追踪的分离管理。

想象你正在撰写一篇长文，需要精确统计投入时间。你可以点击“为当前笔记启动计时器”，开始工作；切换设备或中断后，插件会保留未结束的计时状态，重新打开时可选择继续或结束。若需记录项目阶段变化，如从“草稿”变为“审核中”，可使用状态记录功能，系统会自动从历史数据中推荐常用状态值，并生成对应的链接笔记，方便后续检索与统计。

相比其他时间追踪插件，Track Record 的核心优势在于其非侵入性：它不修改原始笔记内容，所有记录均为独立文件，便于版本控制与同步。此外，它支持可选的用户标识，在多设备协作场景下能区分不同用户的计时记录。插件还具备智能的重建机制，应用重启后能恢复运行中的计时器，并提供重叠、重复 ID 等数据冲突警告，确保记录的一致性。

使用前需注意，该插件依赖本地文件系统存储记录，若库未同步，跨设备计时可能不可见。它不适合需要自动扣除空闲时间或复杂权限管理的场景，因为所有计时结束均需手动确认或编辑。此外，由于记录是独立笔记，若库内笔记数量庞大，频繁生成新文件可能会增加同步负担。对于仅需简单计时且不希望增加库内文件数量的用户，此插件可能显得过于复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


