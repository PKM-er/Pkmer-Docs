---
uid: 1796981878996005
title: "Obsidian 插件：Price Ratio Chart"
tags: ["图表与可视化", "数据分析", "第三方工具集成", "obsidian插件"]
description: "绘制实时价格比率图表（一个股票代码除以另一个），包含200/400/1,000天回归线及标准差带、14天RSI面板和200天z分数，数据来自Yahoo Finance。- 此插件未经过Obsidian官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Price Ratio Chart

> [!Note] 插件名片
> - 插件名称：Price Ratio Chart
> - 插件作者：phointellectual
> - 插件说明：绘制实时价格比率图表（一个股票代码除以另一个），包含200/400/1,000天回归线及标准差带、14天RSI面板和200天z分数，数据来自Yahoo Finance。- 此插件未经过Obsidian官方人工审核。
> - 插件分类：['图表与可视化', '数据分析', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/phointellectual/obsidian-price-ratio-chart)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?price-ratio-chart)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/phointellectual/obsidian-price-ratio-chart/master/README.md)



## 概述

Price Ratio Chart 将两只股票或 ETF 的相对强弱转化为一条直观的比率曲线，取代传统的双图对比。它在图表中绘制了 200、400 及 1000 日的回归线，并辅以标准差带、14 日 RSI 指标以及 200 日 Z 分数。这种设计让投资者能直接通过比率偏离自身趋势的程度，量化判断资产是被高估还是低估，而非依赖主观视觉观察。

假设你持有甲骨文（ORCL）并关注纳指 ETF（QQQ），只需在笔记中创建一个代码块，指定 `top: ORCL` 和 `bottom: QQQ`，即可生成实时比率图。若比率线远离回归带，Z 分数会给出具体数值，提示当前相对强度处于历史何种位置。此外，使用 `asof` 参数可回溯至特定日期，复盘当时图表是否支持当时的交易决策，非常适合用于事后分析。

该插件的核心特色在于模拟彭博终端的多周期自动回归模板，将不同时间窗口的趋势线以不同颜色区分，并允许自定义标准差带级别。它仅从 Yahoo Finance 获取日线收盘价，数据缓存于本地库中，支持离线查看。插件无账号体系、无遥测功能，不读取或修改笔记内容，仅在渲染图表时联网，隐私安全性较高。

需要注意的是，该插件依赖网络连接获取数据，若拼写错误代码或无缓存且断网，将显示错误信息而非图表。它仅支持 Yahoo Finance 覆盖的股票、ETF 或指数，不适用于加密货币或期货。此外，由于数据基于日线收盘价，它不适合需要分钟级实时数据的高频交易场景，仅适用于基于日线级别的趋势跟踪与相对强弱分析。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


