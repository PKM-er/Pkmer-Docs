---
uid: 1796981854317000
title: "Obsidian 插件：Health Connect and Biometrics Dashboard"
tags: ["第三方工具集成", "图表与可视化", "数据处理", "obsidian插件"]
description: "无缝同步来自 Google Health、Fitbit 和 Apple Health 的睡眠、HRV、运动和营养数据到每日笔记，并即时生成可视化仪表盘。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Health Connect and Biometrics Dashboard

> [!Note] 插件名片
> - 插件名称：Health Connect and Biometrics Dashboard
> - 插件作者：Alex Jarecki
> - 插件说明：无缝同步来自 Google Health、Fitbit 和 Apple Health 的睡眠、HRV、运动和营养数据到每日笔记，并即时生成可视化仪表盘。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '图表与可视化', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jare0014/obsidian-health-connect)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?health-connect-readiness)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jare0014/obsidian-health-connect/master/README.md)



## 概述

Health Connect and Biometrics Dashboard 将 Google Health、Fitbit 及 Apple Health 中的睡眠、HRV、运动及营养数据同步至 Obsidian 每日笔记，并渲染为可视化的仪表盘。它支持自动同步云端数据、监听本地 JSON 文件导入，以及手动记录习惯。通过嵌入 `health-dashboard` 代码块，用户可在笔记中直接查看 KPI 卡片、趋势图及关键指标，实现健康数据的集中管理与直观呈现。

典型场景包括：健身爱好者利用双向同步功能，将手表记录的运动与 Obsidian 中的本地日志自动合并，避免重复条目；或饮食控制者使用内置的快速记录器，直接录入餐食并同步至 Google Health，同时更新笔记中的营养数据。此外，用户可定义如“蛋白质热量占比”等自定义公式，自动计算并回写至笔记属性，无需手动统计。

相比同类插件，其核心优势在于隐私优先的架构与零依赖的可视化。数据直接在 Obsidian 与 API 或本地文件间传输，无中间服务器，密钥存储于系统钥匙串。仪表盘采用 SVG 绘制，完美适配主题且无额外依赖。此外，它支持灵活的数据格式解析，兼容 YAML、Dataview 及列表格式，并允许自定义字段映射，适应不同用户的笔记结构。

使用前需注意，若通过 Syncthing 或 iCloud 同步库，务必仅在单一主设备上开启自动同步，以防多端写入冲突。该插件主要依赖 Google Health 云端接口或本地 JSON 文件，暂不支持直接调用 Android 设备端的 Health Connect SDK（此为后续计划功能）。因此，若你完全拒绝使用 Google 账号且无法配置本地 JSON 导入脚本，或期望直接读取 Android 本地健康数据库，此插件目前可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


