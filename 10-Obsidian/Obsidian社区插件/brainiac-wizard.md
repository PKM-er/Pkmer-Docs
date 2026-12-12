---
uid: 1796981846028000
title: "Obsidian 插件：Brainiac Wizard"
tags: ["自动化与AI", "搜索与排序", "图片与PDF", "第三方工具集成", "obsidian插件"]
description: "用你的 ChatGPT 套餐跟 Obsidian 仓库聊天。可以搜索笔记和 PDF，添加上下文笔记，附上图片，还能选搜网页。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Brainiac Wizard

> [!Note] 插件名片
> - 插件名称：Brainiac Wizard
> - 插件作者：João Alves
> - 插件说明：用你的 ChatGPT 套餐跟 Obsidian 仓库聊天。可以搜索笔记和 PDF，添加上下文笔记，附上图片，还能选搜网页。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '搜索与排序', '图片与PDF', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/alvesxvii/brainiac-wizard)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?brainiac-wizard)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/alvesxvii/brainiac-wizard/master/README.md)



## 概述

Brainiac Wizard 让你直接使用现有的 ChatGPT 订阅计划与 Obsidian 库进行对话，无需额外购买 API 额度。它不仅能通过文本、标题、标签或文件夹搜索笔记，还能深入阅读笔记内容并自动追踪链接与反向链接。此外，该插件支持读取库中的 PDF 文件，无论是纯文本还是扫描件，都能通过本地提取或视觉分析获取信息，并将批准的修改直接写回笔记，实现从检索到编辑的闭环。

想象一下，你正在整理项目文档，可以直接询问“总结所有关于预算的笔记”，插件会检索相关内容并给出摘要；或者当你需要理解一份复杂的扫描版 PDF 报告时，可以将其作为上下文，让 AI 解释其中的图表或关键数据。你还可以将特定的几篇笔记设为持久化上下文，确保在后续对话中 AI 始终基于这些核心材料回答，而无需每次重复粘贴背景信息。

相比同类插件，Brainiac Wizard 的特色在于其对 PDF 的深度支持，包括对扫描页和截图的视觉分析能力，以及允许用户附加最多四张图片作为对话上下文。它基于 Vault Scout 开发，保留了原有优势并增加了移动端支持。隐私方面，插件明确声明不收集任何分析或遥测数据，且 OAuth 凭证仅存储在本地，不会同步，确保账户安全。

需要注意的是，该插件依赖有效的 ChatGPT 订阅计划，且每次对话都会将笔记内容、PDF 文本及图片数据发送至 OpenAI 服务器，因此不适合处理极度敏感或绝密信息。此外，虽然插件支持将对话保存为 Markdown 笔记，但删除聊天记录时仅移除对话文件，不会删除原始笔记或 PDF，用户需自行管理数据生命周期。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


