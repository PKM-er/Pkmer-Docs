---
uid: 1796981884871000
title: "Obsidian 插件：Search Report PDF"
tags: ["图片与PDF", "搜索与排序", "表格", "效率工具", "obsidian插件"]
description: "根据搜索结果生成简洁、商务风格的 PDF 报告，包含公共属性汇总表、待办任务以及关联笔记章节。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Search Report PDF

> [!Note] 插件名片
> - 插件名称：Search Report PDF
> - 插件作者：Javi
> - 插件说明：根据搜索结果生成简洁、商务风格的 PDF 报告，包含公共属性汇总表、待办任务以及关联笔记章节。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图片与PDF', '搜索与排序', '表格', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/javicordara/search-report-pdf)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?search-report-pdf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/javicordara/search-report-pdf/master/README.md)



## 概述

Search Report PDF 将 Obsidian 原生搜索结果一键转化为结构严谨的 A4 企业级 PDF 报告。它自动扫描匹配笔记的 Frontmatter 和标签，生成包含共享属性统计、未完成任务清单的摘要表，并保留搜索时的排序逻辑。生成的报告具备清晰的章节导航，每篇笔记独立成页，适合用于正式文档输出。

典型场景如项目进度汇报或团队任务同步。例如，搜索 `task-todo:""` 可快速生成待办事项汇总报告，摘要表直接列出所有未勾选任务；或搜索特定客户标签，生成包含该客户所有相关笔记摘要、状态统计及内部链接的专属档案，方便直接发送给非 Obsidian 用户查看。

相比普通导出插件，其特色在于智能 A4 分页算法，能自动将短笔记合并至同一页，避免内容割裂，同时确保长笔记从新页开始。报告内置交互式导航，摘要表可点击跳转至具体章节，章节末尾设有返回索引链接，且笔记间的内部链接在 PDF 中自动转化为可点击的章节跳转，阅读体验流畅。

需注意，该插件仅支持英文和西班牙语界面，且 PDF 样式固定为白底黑字的企业风格，无法随编辑器主题切换。它不适合需要高度自定义排版、复杂图表嵌入或实时协作编辑的场景。若你的需求是生成带有动态交互网页效果的报告，或需要支持其他语言的本地化界面，此插件可能无法满足要求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


