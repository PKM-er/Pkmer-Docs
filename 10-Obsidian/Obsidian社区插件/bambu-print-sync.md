---
uid: 1796981845308000
title: "Obsidian 插件：Bambu Print Sync"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "用 Bases 规划 3D 打印任务，从 Bambu Lab 云端导入打印历史，并追踪耗材线轴及成本。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bambu Print Sync

> [!Note] 插件名片
> - 插件名称：Bambu Print Sync
> - 插件作者：GeorgeP
> - 插件说明：用 Bases 规划 3D 打印任务，从 Bambu Lab 云端导入打印历史，并追踪耗材线轴及成本。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/grissspy/obsidian-bambu-print-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bambu-print-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/grissspy/obsidian-bambu-print-sync/master/README.md)



## 概述

Bambu Print Sync 将 3D 打印任务转化为 Obsidian 笔记，自动从 Bambu Lab 云端同步打印历史、耗材及结果数据。它通过 Bases 构建可视化仪表盘，实时展示打印队列状态、月度统计及成本明细，让打印记录与你的知识库无缝融合，实现数据驱动的打印管理。

典型场景包括：在 Bambu Studio 切片后，直接将 .3mf 文件拖入仪表盘，插件会自动匹配耗材颜色并预估成本；或者粘贴 MakerWorld 等平台的模型链接，快速生成计划笔记。打印完成后，插件自动关联计划与实际结果，更新状态、耗时及重量，无需手动录入。

相比通用打印日志插件，其特色在于深度集成 Bambu Lab 生态，支持多打印机区分及耗材颜色智能匹配。成本计算涵盖耗材、电费、折旧及维护，且能根据失败打印的实际运行时长修正重量估算，避免数据偏差。此外，它支持通过 Obsidian 的 Bases 功能自定义表格视图，灵活展示月度趋势或耗材消耗。

需注意，该插件不自动追踪耗材剩余量，需用户手动更新；失败打印的重量估算在早期阶段可能偏高，建议手动修正。若你使用非 Bambu Lab 品牌打印机，或不需要云端同步仅想本地记录，此插件可能不适用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


