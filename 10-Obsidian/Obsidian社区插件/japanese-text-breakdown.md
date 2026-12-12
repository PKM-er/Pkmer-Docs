---
uid: 1796981858292005
title: "Obsidian 插件：Japanese Text Breakdown"
tags: ["文字处理", "数据分析", "效率工具", "obsidian插件"]
description: "统计当前打开的笔记或选中内容的字符数、行数和句子数，其中平假名、片假名和汉字分别单独计数。仅显示数字。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Japanese Text Breakdown

> [!Note] 插件名片
> - 插件名称：Japanese Text Breakdown
> - 插件作者：t-ruki
> - 插件说明：统计当前打开的笔记或选中内容的字符数、行数和句子数，其中平假名、片假名和汉字分别单独计数。仅显示数字。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['文字处理', '数据分析', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/t-ruki/japanese-text-breakdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?japanese-text-breakdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/t-ruki/japanese-text-breakdown/master/README.md)



## 概述

Japanese Text Breakdown 专为日语学习者及写作者提供精准的文本统计功能。它不仅能统计当前笔记或选中区域的总字符数，还能将平假名、片假名、汉字、英文字母、数字及标点符号进行分类计数。该插件以纯数字形式呈现结果，帮助用户快速掌握文本的构成比例，无需复杂的分析界面，直接聚焦于数据本身。

典型使用场景包括日语写作练习与语言学习。例如，当你撰写一篇日语短文时，可以通过状态栏实时查看总字数，确保篇幅符合作业要求；或者在复习时，选中一段课文，查看其中汉字与假名的具体占比，从而针对性地补充词汇或语法练习。这种细粒度的统计对于监控语言输入输出平衡非常实用。

相比其他通用的字数统计插件，其核心特色在于对日语字符类型的精细化区分。它严格依据 Unicode Script 标准，将「々」归类为汉字，而长音符号「ー」则归入其他类别，确保了统计逻辑的严谨性。此外，插件完全离线运行，不连接网络、不写入文件、不保存任何设置或历史数据，所有统计结果仅在显示期间存在，极大保障了隐私安全与数据纯净。

需要注意的是，该插件目前仅在桌面版经过验证，移动端体验未做测试。统计基于 Markdown 原始文本，因此标题符号「#」或加粗符号「*」也会被计入字符数，若需纯净字数需手动忽略这些标记。此外，它仅提供数量统计，不具备语法检查或文本质量评估功能。如果你需要的是实时语法纠错或复杂的排版分析，此插件并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


