---
uid: 1796981844077003
title: "Obsidian 插件：AI Tag Suggestions"
tags: ["自动化与AI", "效率工具", "数据处理", "obsidian插件"]
description: "根据笔记中的重要术语和命名实体推荐标签。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Tag Suggestions

> [!Note] 插件名片
> - 插件名称：AI Tag Suggestions
> - 插件作者：tstsukahara
> - 插件说明：根据笔记中的重要术语和命名实体推荐标签。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tstsukahara/obsidian-ai-tag-suggestion)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-tag-suggestion)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tstsukahara/obsidian-ai-tag-suggestion/master/README.md)



## 概述

AI Tag Suggestions 旨在解决笔记标签管理繁琐的问题，核心功能是利用 AI 从当前编辑的笔记中自动提取关键术语和专有名词（如人名、组织、产品、地点），生成标签建议。它不仅能识别文本中的核心概念，还会参考你 Vault 中已有的标签作为上下文，确保建议的标签与你现有的分类体系保持一致。最终，选定的标签会被直接写入笔记 YAML 前置信息的 `tags` 字段，且不会覆盖已有标签或修改正文内容。

典型场景包括处理长篇会议记录或研究笔记时，手动提炼标签往往耗时且容易遗漏。例如，当你撰写一篇关于某科技公司发布新产品的文章时，插件可以自动识别出公司名、产品名及相关技术术语，并提示你添加这些标签。另一个场景是整理个人知识库时，插件能根据笔记内容推荐与现有标签体系相似的词汇，帮助你快速统一命名规范，减少因同义词不同导致的检索困难。

相比其他简单的关键词提取工具，该插件的特色在于其“上下文感知”能力，即利用 Vault 内的现有标签来优化建议，使新标签更符合你的个人分类习惯。此外，它提供了高度的可定制性，允许用户编辑系统提示词（System Prompt）以调整 AI 的提取逻辑，并可设置最大建议数量。插件还支持根据 Obsidian 的显示语言自动切换为中文或英文界面，降低了非英语用户的使用门槛，让标签建议更直观易懂。

使用前需注意，该插件需要配置支持 OpenAI 兼容接口的 API 密钥，且每次运行命令时，会将当前笔记的全文及 Vault 中的标签列表发送至你配置的 API 端点。这意味着你的笔记内容会被第三方服务处理，请务必确认该服务的数据隐私政策符合你的要求，并留意可能产生的 API 调用费用。该插件不适合对数据隐私极度敏感、无法接受笔记内容外发，或完全依赖离线环境工作的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


