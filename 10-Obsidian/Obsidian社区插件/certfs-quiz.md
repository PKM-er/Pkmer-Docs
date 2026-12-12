---
uid: 1796981846624008
title: "Obsidian 插件：CertFS Quiz"
tags: ["学习与教育", "自动化与AI", "效率工具", "obsidian插件"]
description: "用你的笔记进行 AI 备考：针对任何认证或考试（如 PMP、CSM、AWS、CompTIA、大学课程）生成练习题。答错的题目会被重新加入练习。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：CertFS Quiz

> [!Note] 插件名片
> - 插件名称：CertFS Quiz
> - 插件作者：Karam Guliyev
> - 插件说明：用你的笔记进行 AI 备考：针对任何认证或考试（如 PMP、CSM、AWS、CompTIA、大学课程）生成练习题。答错的题目会被重新加入练习。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/karamguliyev/CertFS)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?certfs-quiz)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/karamguliyev/CertFS/master/README.md)



## 概述

CertFS Quiz 是一款基于 AI 的备考辅助工具，核心功能是将你的 Obsidian 笔记转化为模拟考题。它支持对单篇笔记、选中文本、多篇笔记或整个文件夹进行考试式提问。题目由 OpenRouter 模型生成，涵盖 PMP、CSM、AWS 等多种认证或大学课程。插件内置错题重练机制，针对答错的知识点生成变体题目，直到你完全掌握为止，实现从“被动阅读”到“主动输出”的学习闭环。

典型使用场景包括备考职业认证和日常知识巩固。例如，在准备 PMP 考试时，你可以直接对“项目管理思维”文件夹发起测试，插件会生成符合 PMI 风格的“首先做什么”类情景题；或者在复习 Scrum 指南时，选中特定段落生成多选题。答错后，插件会自动在对应科目的 Errors 文件夹中创建错题笔记，并安排次日重测，确保薄弱点得到针对性强化。

相比同类插件，CertFS Quiz 的特色在于其精细化的错题管理流程。它不仅记录错误，还通过“错误笔记”追踪掌握进度：连续答对三次后，错题会自动归档至 Archive 文件夹，标志着该知识点已掌握。此外，插件支持多种题型（如多选、匹配、简答），并具备本地历史记录功能，能统计最近七天的得分趋势和最弱知识点，避免重复提问，让复习更有数据支撑。

使用前需注意，该插件依赖 OpenRouter 的 API Key，虽然支持免费模型，但仍需自行配置密钥。它不适合需要完全离线运行或希望使用本地大模型的用户。此外，插件通过文件夹路径匹配科目，若笔记结构混乱或未按预设文件夹组织，可能导致错题无法正确归类。对于仅需要简单闪卡记忆，而不需要复杂错题追踪和统计功能的用户，此插件可能略显复杂。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


