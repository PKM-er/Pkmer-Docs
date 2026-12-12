---
uid: 1796981886496002
title: "Obsidian 插件：Stock Price Tracker"
tags: ["第三方工具集成", "图表与可视化", "数据处理", "obsidian插件"]
description: "在笔记里直接看雅虎财经的实时股票和加密货币价格。输入像 $TSLA 这样的代码，按一下空格，就能获取报价和实时图表；输入 $WATCHLIST，则能查看笔记中所有代码的自选股列表。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Stock Price Tracker

> [!Note] 插件名片
> - 插件名称：Stock Price Tracker
> - 插件作者：MelonHub
> - 插件说明：在笔记里直接看雅虎财经的实时股票和加密货币价格。输入像 $TSLA 这样的代码，按一下空格，就能获取报价和实时图表；输入 $WATCHLIST，则能查看笔记中所有代码的自选股列表。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '图表与可视化', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/melonhubz/Obsidian-Stock-Price-Tracker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?stock-price-tracker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/melonhubz/Obsidian-Stock-Price-Tracker/master/README.md)



## 概述

Stock Price Tracker 让 Obsidian 笔记直接接入 Yahoo Finance 的实时数据，核心功能是在文档中快速插入股票或加密货币的报价与图表。只需在笔记中输入代码如 `$TSLA` 并空格，即可生成包含价格、买卖盘及当日涨跌幅的报价行，下方自动附带实时更新的交互式图表。此外，输入 `$WATCHLIST` 能自动汇总笔记中所有提到的股票代码，生成动态观察列表，无需手动维护清单。

典型场景如撰写投资日记或行业分析时，直接嵌入关键标的的实时走势，避免频繁切换浏览器查看行情。例如，在记录特斯拉财报分析时，插入 `$TSLA` 即可看到最新股价与 K 线图；若需对比多只资产，可使用 Sparkline 列表功能，将 AAPL、MSFT 等最多 25 个代码并列展示，通过迷你趋势线直观比较短期表现。

相比其他插件，其特色在于数据与笔记内容的深度联动。观察列表会自动识别笔记中所有出现的代码，增删代码后列表即时更新，无需重新配置。图表支持盘前盘后交易数据展示，并以灰色区分非交易时段，同时提供面积图、折线图及蜡烛图多种样式切换。所有数据每分钟自动刷新，确保阅读笔记时信息保持最新，且无需配置 API 密钥。

使用前需注意，该插件依赖 Yahoo Finance 的非官方公共接口，数据可能存在延迟，且接口稳定性不受保障，随时可能变更或失效。它仅作为信息获取的便利工具，不提供交易执行功能，也不构成任何投资建议。若你需要高频交易、精确到秒的实时数据或复杂的量化回测功能，此插件并不适合，建议转向专业金融终端或官方数据源。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


