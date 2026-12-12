---
uid: 1796981892692000
title: "Obsidian 插件：Vault Activity Timeline"
tags: ["图表与可视化", "日历与时间", "效率工具", "obsidian插件"]
description: "在彩色时间轴上查看笔记的创建和编辑时间。你可以直接从图表中打开笔记，并追踪重复编辑的情况。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Activity Timeline

> [!Note] 插件名片
> - 插件名称：Vault Activity Timeline
> - 插件作者：remriel
> - 插件说明：在彩色时间轴上查看笔记的创建和编辑时间。你可以直接从图表中打开笔记，并追踪重复编辑的情况。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图表与可视化', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/remriel/vault-activity-timeline)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-activity-timeline)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/remriel/vault-activity-timeline/master/README.md)



## 概述

Vault Activity Timeline 将你的笔记库转化为可视化的彩色日历，直观展示笔记的创建与编辑历史。它无需复杂配置，直接基于 Obsidian 的元数据工作，让你一眼看清过去1 到 30 天内哪些天有写作活动，并能从图表中直接点击打开对应的笔记。该插件支持三种视角：基于 Frontmatter 或文件名的“笔记日期”、文件最后修改时间的“修改视图”，以及记录具体编辑次数的“编辑活动”视图，帮助你追踪重复修改的频率。

典型场景包括回顾每日写作习惯或追踪特定项目的进展。例如，你可以查看过去 14 天中，每天在“日记”文件夹中产生了多少次编辑，从而量化自己的投入度；或者在回顾月度总结时，通过颜色编码快速定位那些带有特定标签的重要笔记，无需手动翻阅文件列表即可找到目标内容。

相比其他仅提供简单统计的插件，它的特色在于对“编辑活动”的精细记录。它能捕捉到同一文件在短时间内的多次修改，例如将六次保存视为六次编辑，这有助于分析写作节奏。此外，它允许设置“焦点文件夹”，专门追踪如日记等特定目录的活动，且笔记颜色自动关联首个标签，使得时间线不仅记录时间，还隐含了内容分类。

需要注意的是，该插件仅支持桌面版 Obsidian，移动端暂不可用。编辑活动数据从启用插件后开始记录，此前或 Obsidian 关闭期间的修改无法追溯。若依赖文件创建时间，需注意文件复制可能导致日期变化，建议重要笔记使用 Frontmatter 日期。如果你需要的是实时协作编辑或云端同步状态监控，此插件并不适合，因为它仅处理本地库内的元数据且不发送网络请求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


