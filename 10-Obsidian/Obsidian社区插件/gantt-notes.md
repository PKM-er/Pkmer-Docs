---
uid: 1796981853042009
title: "Obsidian 插件：Gantt Notes"
tags: ["图表与可视化", "任务管理", "日历与时间", "obsidian插件"]
description: "笔记里的甘特时间轴：泳道、可拖拽的条形图、备注。纯文本存储，对 Remotely Save 友好。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Gantt Notes

> [!Note] 插件名片
> - 插件名称：Gantt Notes
> - 插件作者：camoka
> - 插件说明：笔记里的甘特时间轴：泳道、可拖拽的条形图、备注。纯文本存储，对 Remotely Save 友好。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '任务管理', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/camokas/Obsidian-Gantt-Notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gantt-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/camokas/Obsidian-Gantt-Notes/master/README.md)



## 概述

Gantt Notes 将甘特图直接嵌入普通的 Markdown 笔记中，让你无需切换工具即可在 Obsidian 内管理项目时间线。它支持通过拖拽快速创建、移动和调整任务条，并为每个任务添加标题、日期、进度及带有双向链接的自由备注。所有数据以纯文本 JSON 格式存储在笔记中，保持了 Obsidian 原有的搜索、链接和版本历史功能，同时确保文件在同步时不会产生巨大的差异。

典型场景如规划个人项目或团队协作任务。例如，你可以新建一个笔记，通过拖拽在泳道中创建“规划”和“执行”两个阶段，直接拖动边缘调整工期，并在任务条上添加指向详细规格文档的链接。若需查看整体进度，可切换至月视图，利用周末阴影和今日线快速定位当前时间点，所有操作均支持撤销重做，方便随时修正。

相比其他甘特图插件，Gantt Notes 的核心优势在于其“纯文本友好”的存储机制和与 Remotely Save 的深度兼容。它采用确定性顺序的 JSON 行格式，使得版本控制产生的差异极小，且能智能合并不同设备上的独立编辑。此外，插件默认不发起任何网络请求，仅在真实编辑后写入文件，保证了隐私安全与同步稳定性，界面也完全跟随 Obsidian 主题，深色模式下体验更佳。

需要注意的是，该插件由 AI 辅助编写，桌面端测试较充分，但 Android 端的触控手势相对较新，建议重要笔记做好备份。它不适合需要只读预览嵌入场景的用户，因为在阅读模式或嵌入其他笔记时，仅显示代码块而非图表。此外，若两台设备对同一字段做出不同修改，系统会保留本地打开的值，无法自动合并冲突，因此跨设备协作时需留意编辑顺序。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


