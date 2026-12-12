---
uid: 1796981868096000
title: "Obsidian 插件：Monthly Markdown Calendar"
tags: ["日历与时间", "文件管理", "编辑工具", "obsidian插件"]
description: "查看基于本地 Markdown 文件支持的月度日历，并在原生编辑器中编辑条目。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Monthly Markdown Calendar

> [!Note] 插件名片
> - 插件名称：Monthly Markdown Calendar
> - 插件作者：lwg342
> - 插件说明：查看基于本地 Markdown 文件支持的月度日历，并在原生编辑器中编辑条目。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['日历与时间', '文件管理', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lwg342/obsidian-monthly-view)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?monthly-markdown-calendar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lwg342/obsidian-monthly-view/master/README.md)



## 概述

Monthly Markdown Calendar 旨在解决 Obsidian 中缺乏直观月度概览的问题，它通过读取本地 Markdown 文件生成离线月历视图。核心功能是将每月的日程数据集中存储在一个单一的 `.md` 文件中，桌面端采用左右分栏布局展示 1-15 日与其余日期，窄屏设备则自动切换为单列时间轴。用户无需依赖云端服务，即可在 Obsidian 内直接查看整月安排，并点击任意日期跳转至原生编辑器进行内容修改，实现了数据可视化与编辑流程的无缝衔接。

典型使用场景包括个人月度计划管理与项目进度追踪。例如，你可以将每月的研究计划、会议记录或待办事项写入对应的日期标题下，在日历视图中快速浏览全月负载，发现时间冲突或空白时段。当需要详细记录某天的工作内容时，直接点击该日期即可在原生笔记中展开三级标题、列表或任务清单，编辑完成后日历会即时刷新，无需手动同步或切换视图，适合习惯用 Markdown 管理生活的用户。

相比其他日历插件，该插件最大的特色在于其“纯本地、无后端”的架构。它不建立额外的 JSON 数据库，也不发起任何网络请求，所有数据完全保留在普通的 Markdown 文本中，确保了数据的长期可移植性和隐私安全。此外，它利用 Obsidian 官方渲染引擎展示内容，支持完整的 Markdown 语法，且对已有文件采取只追加策略，绝不覆盖或重排用户原有内容，极大降低了对现有笔记库结构的影响风险。

使用前需注意，该插件要求 Obsidian 版本不低于 1.7.2，且界面目前仅支持中文标签。它不适合需要复杂双向链接图谱分析、多日历同步或移动端真机深度优化的需求，因为移动端布局仅在桌面窄视口下经过验证，未在 iOS 或 Android 真机上测试。若你的工作流依赖外部日历集成或复杂的自动化脚本，此轻量级插件可能无法满足需求，它更适合作为个人笔记库内的静态月度索引工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


