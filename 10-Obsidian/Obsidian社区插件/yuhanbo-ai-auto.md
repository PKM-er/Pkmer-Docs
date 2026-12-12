---
uid: 1796981896881000
title: "Obsidian 插件：yuhanbo-ai-auto"
tags: ["自动化与AI", "第三方工具集成", "文字处理", "图片与PDF", "效率工具", "obsidian插件"]
description: "在桌面上生成文本和图片，搜索笔记库，并安排 AI 工作流。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：yuhanbo-ai-auto

> [!Note] 插件名片
> - 插件名称：yuhanbo-ai-auto
> - 插件作者：余汉波
> - 插件说明：在桌面上生成文本和图片，搜索笔记库，并安排 AI 工作流。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '文字处理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yuhanbo758/obsidian-yuhanbo-ai-auto)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?yuhanbo-ai-auto)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yuhanbo758/obsidian-yuhanbo-ai-auto/master/README.md)



## 概述

yuhanbo-ai-auto 旨在解决在 Obsidian 桌面端高效调用 AI 生成文本与图片的需求。它允许用户直接生成内容并插入笔记，支持复用提示词模板，并能检索已建立索引的笔记集合作为上下文。此外，该插件还具备按时间表自动运行 AI 工作流的能力，实现了从手动触发到自动化后台任务的完整覆盖。

典型场景包括：在撰写技术文档时，选中一段代码或文字，通过命令面板调用 AI 进行解释或重构，结果直接替换原文；或者在整理知识库时，利用内置的检索功能，让 AI 基于你库内特定的笔记片段回答问题，而非仅依赖通用模型的知识。

相比同类插件，其特色在于深度的本地集成与自动化授权机制。它不仅支持通过 Codex CLI 或 OpenCode CLI 调用本地模型，还引入了基于激活码的离线验签系统，用于解锁定时任务、SMTP 邮件通知及知识库自动索引等高级功能。这种设计使得手动操作免费可用，而复杂的后台自动化则需单独授权，兼顾了易用性与功能完整性。

使用前需注意，该插件仅支持 Obsidian 桌面版，且涉及数据隐私。选择在线模型时，提示词及选中的笔记内容将发送至供应商服务器，API密钥等敏感信息保存在本地配置文件中，请妥善保管。如果你只需要简单的单次问答，或希望完全离线且不接受任何网络请求（包括本地 CLI 的潜在连接），该插件可能不完全适合，因为部分高级自动化功能依赖激活码，且手动操作也可能产生供应商费用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


