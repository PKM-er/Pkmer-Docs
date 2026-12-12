---
uid: 1796981843559003
title: "Obsidian 插件：Ad Recap"
tags: ["第三方工具集成", "数据分析", "自动化与AI", "obsidian插件"]
description: "把 Google Ads 和 Meta Ads 的广告数据直接拉进你的笔记里：花费、点击、转化、CPA 和 ROAS 一目了然，还能自动同步到每日笔记。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Ad Recap

> [!Note] 插件名片
> - 插件名称：Ad Recap
> - 插件作者：chilipeppers
> - 插件说明：把 Google Ads 和 Meta Ads 的广告数据直接拉进你的笔记里：花费、点击、转化、CPA 和 ROAS 一目了然，还能自动同步到每日笔记。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '数据分析', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chi-li-peppers/obsidian-ad-recap)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ad-recap)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chi-li-peppers/obsidian-ad-recap/master/README.md)



## 概述

Ad Recap 将 Google Ads 和 Meta Ads 的核心指标直接转化为 Obsidian 笔记中的 Markdown 表格，涵盖花费、点击、转化、CPA 及 ROAS 等关键数据。它支持每日笔记自动化，在新建当日笔记时自动插入前一日报表，并同步保存各项指标为笔记属性，方便后续通过 Bases 或 Dataview 插件进行趋势分析与可视化，让广告投放数据管理融入日常知识工作流。

对于依赖 Obsidian 管理营销工作的用户，典型场景包括：每天打开日记时，无需切换平台即可看到昨日各广告系列的投放效果，并直观对比前一周期的数据变化；或者在复盘笔记中插入“实时报告块”，随时刷新查看最近 7 天或自定义时间段的数据，甚至针对特定客户或广告系列设置独立的筛选与排序规则，实现灵活的多账户管理。

相比其他数据同步插件，Ad Recap 的一大特色是连接方式的灵活性：Google Ads 既支持官方 API，也提供无需开发者令牌、通过 Google Sheet 中转的简易方案，降低了配置门槛。此外，它内置了目标 CPA 红绿灯标记功能，能直观预警超支或零转化情况，且所有网络请求均通过 Obsidian 自身接口完成，确保在移动端也能稳定运行，数据隐私性较好。

需要注意的是，该插件目前仅支持 Google 和 Meta 两大平台，暂不支持 Microsoft Ads 或 TikTok Ads，若需管理其他渠道则不适用。另外，若使用 Google Sheet 方案，需确保发布链接的安全性；若使用 API 方案，则需自行处理 OAuth 令牌配置。插件不包含预算预警或广告组级别的细分数据，适合关注整体系列表现而非极细粒度数据的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


