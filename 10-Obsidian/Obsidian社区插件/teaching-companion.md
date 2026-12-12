---
uid: 1796981887753004
title: "Obsidian 插件：Teaching Companion"
tags: ["学习与教育", "自动化与AI", "数据处理", "obsidian插件"]
description: "用本地模型对照你自己的评分标准，给作业打分：给出建议分数、原文证据、草稿评语，还有成绩册，全都在你本地机器上跑。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Teaching Companion

> [!Note] 插件名片
> - 插件名称：Teaching Companion
> - 插件作者：Tony Peonio
> - 插件说明：用本地模型对照你自己的评分标准，给作业打分：给出建议分数、原文证据、草稿评语，还有成绩册，全都在你本地机器上跑。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学习与教育', '自动化与AI', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tonypeonio/obsidian-teaching-companion)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?teaching-companion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tonypeonio/obsidian-teaching-companion/master/README.md)



## 概述

Teaching Companion 是一款专为使用评分标准（Rubric）批改作业的教学助理和讲师设计的本地化插件。它通过连接 Ollama 在本地运行大语言模型，直接读取 Vault 中的学生提交文件，针对你自定义的评分标准生成建议分数、简短理由及原文证据引用。插件会在笔记中生成一份包含建议分数的草稿，并自动汇总生成成绩册，帮助你快速完成从初评到定稿的流程，确保所有数据处理均在个人设备内完成。

典型使用场景包括处理批量作业或论文批改。例如，当你收到一文件夹的学生 PDF 或文本文件时，只需运行“Grade a folder”命令，插件便会为每份作业生成独立的评分笔记，并显示实时进度；或者在审阅单份作业时，你可以直接查看模型提取的原文证据，核对无误后在表格中填入最终得分，插件随即更新成绩册中的平均分和分数分布统计。

相比依赖云端 API 的同类工具，该插件的核心特色在于“本地优先”与“证据可验证”。它严格遵循机构对 AI 使用的隐私合规要求，学生姓名和内容绝不离开你的机器。此外，插件强制要求证据必须是提交内容中的逐字引用，若模型幻觉导致引用不匹配，会被自动剔除并计数，让你能直观判断模型在该次批改中的可靠性。所有建议分数旁均保留空白供你填写，确保最终成绩由教师决定，而非模型自动定稿。

使用前需确保本地已安装并运行 Ollama，且拥有足够的 GPU 显存（默认模型需 12GB）来运行聊天模型。该插件不适合需要完全自动化、无人工复核直接出分的场景，也不支持扫描版无文本层的 PDF 文件。由于它是“提案”而非“定论”，教师仍需阅读证据并手动确认每一项分数，因此不适合希望完全甩手、追求零人工干预的批量处理需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


