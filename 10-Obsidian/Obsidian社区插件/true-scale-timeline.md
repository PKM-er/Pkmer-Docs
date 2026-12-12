---
uid: 1796981891709000
title: "Obsidian 插件：True Scale Timeline"
tags: ["日历与时间", "图表与可视化", "导航与状态栏", "obsidian插件"]
description: "在连续且等比例的时间轴上，探索与笔记关联的事件。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：True Scale Timeline

> [!Note] 插件名片
> - 插件名称：True Scale Timeline
> - 插件作者：Denis
> - 插件说明：在连续且等比例的时间轴上，探索与笔记关联的事件。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['日历与时间', '图表与可视化', '导航与状态栏', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/deno-jpg/obsidian-true-scale-timeline)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?true-scale-timeline)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/deno-jpg/obsidian-true-scale-timeline/master/README.md)



## 概述

True Scale Timeline 将 Obsidian 笔记转化为连续线性时间轴上的事件，核心在于“真实比例”展示。事件间的距离严格对应实际时间跨度，无论缩放至何种程度，古代历史与当下在视图中的相对间距始终保持准确。它支持垂直滚动缩放、水平拖拽平移，并自动聚合过密事件为编号标记，点击即可深入查看，解决了传统时间轴在宏观视角下细节丢失或比例失真的问题。

典型场景包括构建个人生命大事记或梳理项目发展脉络。例如，你可以将“2020 年入职”和“2024 年晋升”设为点状事件，同时将“2021-2023 年攻读硕士”设为带起止年份的区间事件，直观呈现时间重叠关系。若研究历史，可添加“罗马帝国”（前 300年至公元 400 年）等长周期事件，通过缩放快速定位不同时代的关键节点，无需手动调整布局。

相比同类插件，其特色在于支持多时间线分组与保存视图。一个事件可属于多个组，方便按主题（如“技术”、“个人”）切换视角；保存的视图能固定特定的缩放范围、事件集合及分类颜色，便于重复访问特定研究区间。此外，它提供丰富的交互能力，包括按年份跳转、事件搜索、键盘导航及固定事件卡片，且界面完全适配 Obsidian 主题，支持移动端触控操作。

使用前需注意，事件必须通过笔记 YAML 头部的 `timeline-*` 字段定义，仅支持年份数值，无法解析具体日期或不确定性范围。若你的需求是展示复杂的甘特图依赖关系、非时间维度的流程图，或需要精确到日/时的调度管理，此插件并不适合。它专注于宏观时间维度的线性叙事，而非精细的项目进度追踪。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


