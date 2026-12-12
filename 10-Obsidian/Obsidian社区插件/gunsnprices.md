---
uid: 1796981854080000
title: "Obsidian 插件：GunsNPrices"
tags: ["数据处理", "表格", "效率工具", "obsidian插件"]
description: "把枪械和弹药列表的标题转成规格表，汇总弹药购买日志并计算单发成本，同时统一口径格式。支持离线使用。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GunsNPrices

> [!Note] 插件名片
> - 插件名称：GunsNPrices
> - 插件作者：GunsNPrices
> - 插件说明：把枪械和弹药列表的标题转成规格表，汇总弹药购买日志并计算单发成本，同时统一口径格式。支持离线使用。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['数据处理', '表格', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gunsnprices/obsidian-gunsnprices)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gunsnprices)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gunsnprices/obsidian-gunsnprices/master/README.md)



## 概述

GunsNPrices 将枪械与弹药的商品标题转化为结构化的规格表格，并支持统计弹药购买日志。它利用内置解析器识别品牌、型号、口径、容量及价格，自动计算单发成本，同时提供命令将非标准口径名称统一为 293 种标准格式。所有解析均在本地完成，无需联网、账号或 API 密钥，确保数据隐私与离线可用性。

典型场景包括对比不同商家的弹药报价或记录个人采购历史。例如，在笔记中列出 Federal 和 Winchester 的 9mm 弹药标题并启用对比布局，可直观看到每发成本差异；或在日志中记录多次购买，插件会自动汇总总发数、总支出及平均单价，若涉及多种口径，还会生成各口径的独立统计子表，方便追踪不同弹药的消耗情况。

相比同类插件，其核心特色是深度集成 GunsNPrices 网站的解析数据，能准确识别 50 个枪械品牌及复杂的标题格式（如 `x4` 表示数量、`total` 表示总价）。它不仅能处理单一商品，还能通过 `layout: compare` 实现多商品横向对比。此外，口径标准化命令具有智能保护机制，仅重写纯口径文本，避免误删如 `9mm +P` 中的压力标识，且支持将口径链接至外部比价页面（默认关闭）。

使用需注意：插件仅解析代码块内的内容，普通文本不受影响；iOS 用户需系统版本 16.4 以上才能正常运行。它不适合需要自动抓取实时市场价格或管理复杂库存系统的用户，因为它是纯本地解析工具，不连接任何后端服务。若你的笔记中价格格式极度混乱或非标准，可能需要手动调整标题格式以确保解析准确。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


