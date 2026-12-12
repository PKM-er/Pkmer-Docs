---
uid: 1796981851717000
title: "Obsidian 插件：Exam Companion"
tags: ["学习与教育", "自动化与AI", "日历与时间", "效率工具", "obsidian插件"]
description: "把课程文件夹和考试日期变成一份逐日学习计划，用本地模型基于你自己的笔记生成每日小测验，还有闪卡。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Exam Companion

> [!Note] 插件名片
> - 插件名称：Exam Companion
> - 插件作者：Tony Peonio
> - 插件说明：把课程文件夹和考试日期变成一份逐日学习计划，用本地模型基于你自己的笔记生成每日小测验，还有闪卡。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '日历与时间', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tonypeonio/obsidian-exam-companion)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?exam-companion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tonypeonio/obsidian-exam-companion/master/README.md)



## 概述

Exam Companion 将课程笔记文件夹与考试日期转化为个性化的每日复习计划。它自动识别笔记中的二级标题作为复习主题，依据内容篇幅分配首次学习时间与三至五天后的回顾时段，并生成可编辑的清单笔记。同时，插件利用本地模型基于当日笔记内容生成每日测验，并将题目转化为支持间隔重复的闪卡，所有数据均保留在本地，无需联网或注册账号。

典型场景如期末备考：当你拥有一学期积累的讲座笔记时，只需指定文件夹和考试日期，插件即刻生成按天拆解的复习表。若某天测验中答错关于“热力学定律”的题目，系统会自动标记该主题薄弱，并在剩余复习日中增加针对该部分的额外回顾，确保精力集中在难点上。

相比通用模板，其核心特色在于“基于笔记内容的动态调整”。计划并非固定模板，而是严格依据你实际写入的笔记权重生成；测验题目直接源自笔记原文，禁止模型编造不存在的内容，且每题附带来源链接以便核对。此外，它与 Lecture Companion 等插件深度兼容，能直接解析特定的讲座笔记结构，实现从记录到复习的无缝衔接。

使用前需确保本地已安装并运行 Ollama及合适的聊天模型（如 qwen3.5:9b），否则无法生成每日测验，但基础计划功能仍可正常使用。该插件不适合需要云端同步、多人协作或依赖外部 API 的用户，也不适用于笔记结构混乱、缺乏清晰二级标题的课程，因为这将导致主题识别失效或复习计划失衡。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


