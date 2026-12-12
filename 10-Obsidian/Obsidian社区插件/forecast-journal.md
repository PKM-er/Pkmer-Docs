---
uid: 1796981852804000
title: "Obsidian 插件：Forecast Journal"
tags: ["数据分析", "第三方工具集成", "效率工具", "obsidian插件"]
description: "记录你的概率预测，并与 Kalshi、Polymarket 和 Manifold 的实时价格进行基准对比，自动从市场获取结果，并追踪你的校准情况。只读模式，无需账户或 API 密钥。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Forecast Journal

> [!Note] 插件名片
> - 插件名称：Forecast Journal
> - 插件作者：Casazium
> - 插件说明：记录你的概率预测，并与 Kalshi、Polymarket 和 Manifold 的实时价格进行基准对比，自动从市场获取结果，并追踪你的校准情况。只读模式，无需账户或 API 密钥。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据分析', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/casazium/obsidian-forecast-journal)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?forecast-journal)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/casazium/obsidian-forecast-journal/master/README.md)



## 概述

Forecast Journal 专为概率预测者设计，允许你在 Obsidian 笔记中记录对特定事件的概率判断，并自动抓取 Kalshi、Polymarket 或 Manifold 的市场实时价格作为基准。插件会在事件结束后自动从市场获取结果，计算你的 Brier 分数，从而量化你的预测校准程度。整个过程仅读取公开数据，无需注册账户或配置 API 密钥，也不涉及任何交易操作，确保使用过程安全且无额外负担。

典型场景包括追踪政治选举或体育赛事结果。例如，你可以输入“谁将赢得大选”并设定 60% 的概率，插件会立即记录当时市场的隐含概率供你对比。若事件延期，你可以手动更新预测日期或概率，插件会重新读取最新市场价，确保你的判断与市场波动保持同步。对于多选问题，如“哪位候选人会胜出”，插件支持为多个选项分别设定概率，并自动处理市场结算逻辑，让复杂预测的管理变得直观。

相比其他预测工具，该插件最大的特色是“盲测模式”。开启后，在你保存预测前不会显示市场价格，防止市场锚定效应干扰你的独立判断，保存后才展示市场数据供复盘。此外，它支持多种概率输入格式，如赔率、百分比或美式赔率，并能在仪表盘中以图表形式展示你的校准曲线、与市场的优势对比以及按主题分类的统计，帮助深入分析预测能力的强弱项。

需要注意的是，该插件仅适用于有明确市场定价的二元或多选事件，无法处理纯主观或无市场参照的预测。它不提供财务建议，也不支持手动交易。如果你的需求是进行实际投资或缺乏市场数据的事件推演，此插件并非合适选择。建议定期查看仪表盘中的“待解决”列表，虽然插件会自动检查结算，但手动确认能确保数据及时更新。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


