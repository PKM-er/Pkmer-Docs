---
uid: 1796981853098003
title: "Obsidian 插件：GB Table Calculations"
tags: ["表格", "数据处理", "数据分析", "obsidian插件"]
description: "在 Markdown 表格中，用 sum^ 或 avg< 这类简短公式，轻松算出总和、平均值、最小值、最大值等。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GB Table Calculations

> [!Note] 插件名片
> - 插件名称：GB Table Calculations
> - 插件作者：Georgi Bogdanov
> - 插件说明：在 Markdown 表格中，用 sum^ 或 avg< 这类简短公式，轻松算出总和、平均值、最小值、最大值等。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['表格', '数据处理', '数据分析', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jorobogdanov/gb-table-calculations)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gb-table-calculations)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jorobogdanov/gb-table-calculations/master/README.md)



## 概述

GB Table Calculations 让 Markdown 表格具备实时计算能力，支持求和、平均值、中位数、极值、计数、乘除等运算。只需在单元格输入如 `sum^` 或 `avg<` 的简短公式，光标移出后即刻显示结果，点击可重新编辑。它兼容实时预览、阅读模式、嵌入块及 PDF 导出，无需额外配置即可在笔记中直接查看数据汇总。

典型场景如制作购物清单或项目预算表：在“数量”和“单价”列旁添加“小计”列，输入 `mul<2:3` 自动计算每行金额；在底部“总计”行输入 `sum^` 即可汇总上方所有小计。若需排除中间行，可使用范围限定如 `sum^2:5`，避免重复计算子项，实现灵活的数据聚合。

相比同类插件，其公式支持方向限定（上、下、左、右）及行号范围，且能识别多种语言数字格式（如德语 `1.234,50` 或英语 `1,234.50`），自动忽略货币符号或单位文本。公式结果可被其他公式引用，形成链式计算。此外，提供货币格式化、小数位控制及科学计数法选项，错误时显示 `#ERR` 并悬停提示原因，细节处理更完善。

使用前需注意：该插件与 Simple Table Math 功能冲突，不可同时启用，否则会导致公式解析异常。它不适合需要复杂逻辑判断（如条件求和）或动态数据源更新的场景，仅适用于静态表格内的数值运算。若表格结构频繁变动，需手动调整公式中的行号范围，缺乏自动重排能力。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


