---
uid: 1796981850344009
title: "Obsidian 插件：Diary Weather with China AQI"
tags: ["日历与时间", "第三方工具集成", "地图与位置", "obsidian插件"]
description: "自动从 Open-Meteo 获取每日天气和中国空气质量指数（HJ 633-2026 / HJ 633-2012），并填充到日记笔记中。无需 API密钥。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Diary Weather with China AQI

> [!Note] 插件名片
> - 插件名称：Diary Weather with China AQI
> - 插件作者：Syuan Venn
> - 插件说明：自动从 Open-Meteo 获取每日天气和中国空气质量指数（HJ 633-2026 / HJ 633-2012），并填充到日记笔记中。无需 API密钥。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '第三方工具集成', '地图与位置', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/syuanvenn/obsidian-diary-weather-china-aqi)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?diary-weather-china-aqi)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/syuanvenn/obsidian-diary-weather-china-aqi/master/README.md)



## 概述

Diary Weather with China AQI 旨在解决日记中天气与空气质量数据缺失或手动填写繁琐的问题。它通过 Open-Meteo 数据源，自动将指定城市的天气状况及基于中国国标（HJ 633-2026/2012）计算的 AQI 值写入笔记的 frontmatter。整个过程无需申请或配置任何 API Key，安装后即可使用，支持桌面端与移动端。

典型场景包括日常记录与历史补全。例如，当你打开一篇标记为“上海”的当日日记时，运行命令即可自动填入“多云（18~25℃）”及对应的 AQI 等级；若你有一批过去一个月的日记缺少这些数据，可使用批量补全功能，插件会先展示只读预览，确认无误后再逐条写入，确保数据准确且可追溯。

相比同类插件，其核心特色在于内置了约 3200 个中国大陆行政区索引，支持离线通过中文、拼音或别名快速选城，无需依赖网络地理编码。此外，它严格遵循中国空气质量标准进行计算，并具备“谨慎写入”机制，普通填充仅补充空字段，保留笔记正文及已有值，避免意外覆盖用户内容。

使用前需确保笔记 frontmatter 中包含正确的日期和地点属性，且地点名称需与插件设置中的缓存名称一致。该插件主要服务于中国大陆地区的用户，不适用于需要海外详细气象数据或官方监测站实时读数的场景，因为其 AQI 结果为模型估算值。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


