---
uid: 1796981854079000
title: "Obsidian 插件：Gumroad Sales Ledger"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "把 Gumroad 的销售数据同步到你的仓库里：生成销售台账，在每个产品笔记里显示总销售额，并在每日笔记中嵌入一个区块，展示当天的销售情况。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Gumroad Sales Ledger

> [!Note] 插件名片
> - 插件名称：Gumroad Sales Ledger
> - 插件作者：Atlas Creative
> - 插件说明：把 Gumroad 的销售数据同步到你的仓库里：生成销售台账，在每个产品笔记里显示总销售额，并在每日笔记中嵌入一个区块，展示当天的销售情况。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/bzucker4-obsidian-gumroad-sales-ledger)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gumroad-sales-ledger)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/bzucker4-obsidian-gumroad-sales-ledger/master/README.md)



## 概述

Gumroad Sales Ledger 将你的 Gumroad 销售数据同步至 Obsidian 库中，自动生成一份包含所有产品销售额、毛利、扣除平台费后净额及退款情况的总账。它还会为每个产品创建独立笔记，并在其中维护一个“Gumroad 销售”章节，展示汇总数据和最近 20 笔交易记录。此外，插件会在你的每日笔记中嵌入一个代码块，实时显示当天的销售概况，让你无需离开笔记软件即可掌握店铺动态。

假设你是一名独立开发者或创作者，在 Gumroad 上销售电子书或软件。你可以利用插件生成的产品笔记，在“Gumroad 销售”章节周围自由撰写更新日志、营销文案或创意构思，插件不会干扰这些自定义内容。在每日笔记中，通过简单的代码块即可嵌入当日销售数据，配合模板使用，每天打开笔记时都能直观看到前一天的收入情况，方便记录经营心得或调整定价策略。

该插件的一大特色是灵活的数据嵌入能力，允许你在任意笔记中通过代码块指定日期范围来查看历史销售，而不仅仅是今日数据。同时，它具备自动追踪退款和拒付的功能，每次同步都会重新检查最近 30 天的交易状态，确保财务数据的准确性。产品笔记通过特定的属性标识进行关联，即使你重命名或移动笔记文件，插件也能正确识别并更新数据，提供了较高的内容管理自由度。

需要注意的是，插件显示的金额均为美元，且“扣除费用后”的净额仅减去 Gumroad 平台费，不包含支付处理费、税费或提现费用。如果你需要精确核算包含所有杂费的最终到手金额，可能需要手动计算。此外，该插件仅适用于 Gumroad 平台，如果你使用其他电商平台，则无法使用此功能。首次同步大量历史数据时可能需要较长时间，建议在网络稳定时执行。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


