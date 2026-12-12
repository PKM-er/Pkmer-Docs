---
uid: 1796981844213000
title: "Obsidian 插件：Alt Text Checker"
tags: ["图片与PDF", "编辑工具", "效率工具", "obsidian插件"]
description: "在笔记中查找那些缺失、文件名或通用替代文本的图片，只需写一次描述，即可自动保存到该图片被使用的每一个地方。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Alt Text Checker

> [!Note] 插件名片
> - 插件名称：Alt Text Checker
> - 插件作者：Atlas Creative
> - 插件说明：在笔记中查找那些缺失、文件名或通用替代文本的图片，只需写一次描述，即可自动保存到该图片被使用的每一个地方。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-alt-text-checker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?alt-text-checker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-alt-text-checker/master/README.md)



## 概述

Alt Text Checker 旨在解决 Obsidian 笔记中图片缺乏替代文本（Alt Text）的问题，确保内容在屏幕阅读器、搜索引擎或导出场景下依然可访问。它能自动扫描笔记，识别出缺失描述、仅显示文件名或使用“截图”等通用词汇的图片。核心功能在于“一次编写，多处同步”：当同一张图片在多篇笔记中复用时，你只需在报告中输入一次描述，插件便会将其安全地写入所有引用该图片的位置，极大提升了维护效率。

典型场景适用于计划将笔记发布到 Obsidian Publish、个人博客或数字花园的用户。例如，你有一张销售数据图表，原本只叫 `chart.png`，插件会标记它缺乏描述。你只需输入“柱状图：三月至六月销售额翻倍”，插件就会更新所有引用该图的笔记。另一个场景是清理大量粘贴的截图，插件能识别出 `Pasted image` 这类无意义名称，帮助你批量补充有效描述，提升笔记的专业度。

相比同类工具，Alt Text Checker 的最大特色是“智能去重”与“安全保存”。它会将分散在不同笔记中的同一张图片合并为一条记录，避免重复劳动。同时，它在保存前会重新读取笔记，若你已手动修改过某处，插件会跳过该处并在报告中提示，防止覆盖你的手动编辑。此外，它支持将装饰性图片（如分隔线）标记为“无需描述”，从而在后续检查中自动忽略，保持列表清爽。

需要注意的是，该插件主要服务于“内容导出”或“无障碍访问”需求。如果你的笔记仅用于个人本地阅读，且从不分享给他人或发布，那么替代文本的重要性较低，可能无需安装。此外，插件默认不下载网络图片预览，若需查看外链图片需手动开启该选项。它不会自动修改笔记，所有更改均需你确认保存，适合对数据完整性有较高要求的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


