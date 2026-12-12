---
uid: 1796981858405004
title: "Obsidian 插件：Journal Scroll Assistant"
tags: ["自动化与AI", "文字处理", "日历与时间", "obsidian插件"]
description: "Gemini 助手，专为 Journal Scroll 打造：聊聊你的一天，和偶像对比一下，给条目起标题，写月度时间线，所有内容都直接存进你的笔记里。——此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Journal Scroll Assistant

> [!Note] 插件名片
> - 插件名称：Journal Scroll Assistant
> - 插件作者：Karthik B
> - 插件说明：Gemini 助手，专为 Journal Scroll 打造：聊聊你的一天，和偶像对比一下，给条目起标题，写月度时间线，所有内容都直接存进你的笔记里。——此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文字处理', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/karthikselva/obsidian-journal-scroll-assistant)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?journal-scroll-assistant)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/karthikselva/obsidian-journal-scroll-assistant/master/README.md)



## 概述

Journal Scroll Assistant 是一款专为 Journal Scroll 插件设计的 AI 伴侣，它通过 Gemini、OpenAI 或 Claude 等模型，为日记提供深度辅助。核心功能包括与 AI 聊天回顾当日、生成标题与高亮、评估生活领域表现，以及撰写月度时间线。所有生成的内容如标题、评分和总结，都会直接保存为 Markdown 笔记存入你的库中，确保数据完全本地化且可编辑，而非仅存在于聊天窗口。

典型使用场景包括每日复盘与长期对比。例如，你可以选择与埃隆·马斯克或史蒂夫·乔布斯进行“平行人生”对比，系统会生成逐小时表格，展示他们若在你日记记录的这一天会如何度过，并基于新闻事实提供建议。另一个场景是月度反思，通过点击“💡”按钮，AI 会读取你所有的月度时间线和每日标题，回答“我是谁”或“我取得了哪些成就”，并将答案保存为独立的总结笔记，方便你随时回顾个人成长轨迹。

相比同类插件，其特色在于深度的结构化分析与数据持久化。它不仅能简单总结，还能对日记进行六维生活领域（如健康、职业、成长等）的自动评分，并在 Journal Scroll 界面直观显示。此外，它支持跨时间维度的对比，如本月与去年同月的差异分析。所有 AI 生成的标题、高亮和评分都会写入笔记的 frontmatter 或正文，这意味着你可以像编辑普通笔记一样修改这些内容，且支持批量补全缺失的元数据，这在纯聊天式插件中较为少见。

使用前需注意，该插件依赖 Journal Scroll 基础插件，且你需要自行配置 API Key 并承担相应的调用费用。数据隐私方面，虽然笔记内容保存在本地，但当你发起聊天或对比时，相关日记内容会发送给你选择的模型提供商；若启用名人对比，系统还会查询 Wikidata 和新闻以确认人物状态。因此，它不适合对隐私极度敏感、不愿将任何日记内容发送给云端 AI 的用户，也不适合不习惯管理 API 密钥或希望完全离线使用的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


