---
uid: 1796981865139000
title: "Obsidian 插件：Meal Journal"
tags: ["自动化与AI", "图片与PDF", "效率工具", "数据处理", "obsidian插件"]
description: "随手拍张餐食照片或手动输入记录，用你自己的 AI API 密钥（BYOK）估算卡路里和宏量营养素，然后自动记入每日 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Meal Journal

> [!Note] 插件名片
> - 插件名称：Meal Journal
> - 插件作者：rshift123
> - 插件说明：随手拍张餐食照片或手动输入记录，用你自己的 AI API 密钥（BYOK）估算卡路里和宏量营养素，然后自动记入每日 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '图片与PDF', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/rshift123/obsidian_plugin_meal_journal)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?meal-journal)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/rshift123/obsidian_plugin_meal_journal/master/README.md)



## 概述

Meal Journal 是一款专为 Obsidian 设计的本地优先饮食记录插件，旨在解决手动记录饮食繁琐且易出错的问题。它允许用户通过拍摄餐食照片、扫描条形码或输入文字来记录饮食，利用自带的 AI API 自动估算卡路里与宏量营养素，并将数据以美观的卡片形式自动写入每日 Markdown 笔记中。整个过程无需依赖第三方服务器，数据完全保存在本地，兼顾了记录的便捷性与数据的隐私安全。

在日常使用中，你可以直接拍摄午餐照片，AI 会识别菜品并估算营养数据，你只需在预览界面微调克数即可保存；或者将常喝的咖啡设为“收藏模板”，下次只需点击一下即可零消耗快速记录。此外，插件支持在午夜自动回顾全天饮食并生成总结卡片，帮助你轻松掌握每日摄入情况，无需额外操作。

相比同类插件，Meal Journal 的特色在于其灵活的“自带密钥”（BYOK）模式，支持 OpenAI、Gemini等多种 AI 服务商，且内置了离线食材参考表和免费的 Open Food Facts 数据库，能自动修正 AI 估算偏差。它还提供了独特的文件夹结构切换功能，允许用户在年/月、扁平化等目录结构间自由转换，并自动更新链接，同时支持 Dataview 查询，方便进行长期数据统计。

使用前需注意，该插件必须配置有效的 AI API 密钥才能使用核心识别功能，且照片识别依赖网络质量。它不适合那些完全拒绝使用 AI 服务、或需要记录极其复杂医疗级饮食数据的用户。此外，虽然插件本身轻量，但频繁调用 AI 接口可能会产生相应的 API 费用，建议合理设置每日记录频率。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


