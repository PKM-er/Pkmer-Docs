---
uid: 1796981854245000
title: "Obsidian 插件：Hasbati Hijri Date"
tags: ["日历与时间", "文字处理", "效率工具", "obsidian插件"]
description: "在笔记中插入乌姆·古拉（Umm al-Qura）伊斯兰历日期，支持公历日期转换，添加伊斯兰历日期属性，并嵌入月度伊斯兰历日历。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Hasbati Hijri Date

> [!Note] 插件名片
> - 插件名称：Hasbati Hijri Date
> - 插件作者：hasbati
> - 插件说明：在笔记中插入乌姆·古拉（Umm al-Qura）伊斯兰历日期，支持公历日期转换，添加伊斯兰历日期属性，并嵌入月度伊斯兰历日历。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['日历与时间', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hasbati/hasbati-hijri-date-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?hasbati-hijri-date)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hasbati/hasbati-hijri-date-obsidian/master/README.md)



## 概述

Hasbati Hijri Date 将伊斯兰历（Umm al-Qura）深度集成至 Obsidian，核心功能包括在笔记中快速插入多种格式的今日公历对应日期、将现有日期在公历与回历间双向转换，以及将回历日期作为可排序的笔记属性存储。它允许用户在任意页面嵌入交互式月度回历视图，并支持通过状态栏直接查看和插入日期，实现无需联网即可在本地精准管理伊斯兰历时间。

典型场景如撰写每日日记时，输入 `@hijri` 即可弹出包含阿拉伯文、英文及纯数字等多种风格的日期列表供选择；或在规划斋月时，插入固定的 `hijri-calendar` 代码块以查看特定月份的网格视图。此外，当笔记中已有公历日期时，选中后运行转换命令，可一键将其替换为对应的回历日期，或保留原日期并追加回历对照，方便快速查阅。

相比同类插件，其独特之处在于支持多光标批量转换，并能识别阿拉伯-印度数字及波斯数字格式。属性值统一采用 `年-月-日` 的拉丁数字格式，确保在 Dataview 或 Bases 中排序和查询的准确性。此外，插件提供“新月观测偏移”设置，允许用户根据当地实际观测情况调整日期，适应不同地区的宗教习惯，且完全离线运行，保障数据隐私。

使用前需注意，该插件基于 Umm al-Qura 标准表，若所在地区采用本地新月观测且存在差异，需手动调整偏移量。它不适合需要实时网络同步全球各地不同历法差异的复杂场景，也不支持移动端的状态栏功能（因 Obsidian 移动端限制）。若仅需简单显示日期而不涉及属性查询或批量转换，此插件可能略显功能冗余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


