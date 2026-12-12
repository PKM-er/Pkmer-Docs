---
uid: 1796981891360001
title: "Obsidian 插件：Traffic Recap"
tags: ["第三方工具集成", "数据分析", "自动化与AI", "obsidian插件"]
description: "将 Google Analytics 4、Google Search Console、Plausible 和 PostHog 的流量数据拉取到你的笔记中，并支持每日笔记自动化。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Traffic Recap

> [!Note] 插件名片
> - 插件名称：Traffic Recap
> - 插件作者：chilipeppers
> - 插件说明：将 Google Analytics 4、Google Search Console、Plausible 和 PostHog 的流量数据拉取到你的笔记中，并支持每日笔记自动化。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '数据分析', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chi-li-peppers/obsidian-traffic-recap)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?traffic-recap)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chi-li-peppers/obsidian-traffic-recap/master/README.md)



## 概述

Traffic Recap 将 Google Analytics 4、Search Console、Plausible 和 PostHog 的网站流量数据直接同步至 Obsidian 笔记中。它自动抓取访客数、会话量、页面浏览量、跳出率以及搜索控制台中的点击、展示和平均排名等核心指标，并将其整理为清晰的 Markdown 表格或笔记属性。这一功能解决了手动从多个分析平台导出数据并记录到笔记中的繁琐过程，让网站运营数据与日常笔记无缝融合，便于长期追踪和分析。

典型场景包括每日自动化记录和灵活嵌入查看。例如，配合 Obsidian 的 Daily Notes 或 Periodic Notes 插件，它能在你创建每日笔记时自动写入前一天的流量和 SEO 数据，形成连续的数据日志。此外，你可以在任何笔记中嵌入 `traffic-recap` 代码块，通过设置时间范围（如最近 7 天、本月）和数据来源，实时查看特定时间段内的详细报表，甚至支持按页面路径或搜索词进行过滤。

相比仅支持单一数据源的插件，Traffic Recap 的核心特色在于多平台兼容与数据可视化友好性。它不仅支持主流分析工具，还允许在 GA4 和 GSC 数据中启用对比模式，直观展示指标变化。写入笔记的属性（如 `traffic_visitors`）可直接被 Bases 或 Dataview 插件读取，无需额外处理即可生成图表。此外，它支持 Obsidian 1.11.4+ 的内置 Secret Storage，确保 API 密钥安全存储，且兼容移动端使用。

使用前需注意，该插件需要配置各平台的 API 密钥或 OAuth 凭证，初次设置涉及 Google Cloud Console 等外部平台操作，具有一定技术门槛。它主要服务于拥有独立网站并依赖上述分析工具的用户，若你仅使用本地笔记管理或依赖其他非标准分析系统，此插件可能不适用。此外，虽然支持 Demo 模式，但实际数据获取依赖网络请求，离线状态下无法更新最新指标。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


