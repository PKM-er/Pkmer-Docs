---
uid: 1796981871049003
title: "Obsidian 插件：Note Classifier"
tags: ["数据处理", "自动化与AI", "效率工具", "obsidian插件"]
description: "利用决策模型，将 Markdown 笔记自动归类到预设的 frontmatter 标签中。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Classifier

> [!Note] 插件名片
> - 插件名称：Note Classifier
> - 插件作者：Niko
> - 插件说明：利用决策模型，将 Markdown 笔记自动归类到预设的 frontmatter 标签中。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['数据处理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/niko32/obsidian-note-classifier)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-classifier)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/niko32/obsidian-note-classifier/master/README.md)



## 概述

Note Classifier 利用本地或云端决策模型，自动为 Markdown 笔记生成预定义的 frontmatter 标签。它通过 Ollama 在本地运行高效的决策模型，或调用 TypeSafe API 处理大规模分类任务。该插件的核心价值在于快速、准确地将笔记归类到用户自定义的标签体系中，且仅修改 frontmatter 中的 `tags` 字段，不会干扰笔记中已有的其他标签，确保元数据的整洁与一致性。

典型场景包括批量整理新导入的文献或会议记录。例如，你可以设定“技术”、“生活”、“工作”三个标签，并配置“零或多个”策略。当运行“分类所有文件”命令时，插件会扫描所有尚未包含这些标签的笔记，根据标题、frontmatter 或正文内容，自动为每篇笔记打上合适的标签。对于已打开的当前文件，也可单独执行分类，适合在写作过程中实时调整分类。

相比传统基于关键词匹配的分类工具，Note Classifier 采用决策模型，能理解笔记语义而非仅匹配字面词，分类更精准。其特色在于支持本地 Ollama 后端，保障数据隐私且无额外 API 费用；同时提供灵活的标签组合策略（如“恰好一个”或“零或多个”），允许用户根据需求定制分类逻辑。此外，用户可为每个标签添加描述，明确适用边界，提升模型判断的准确性。

使用前需注意：本地模式需安装 Ollama 并拉取特定模型，且仅兼容特定决策模型，普通聊天模型不可用；云端模式需配置 API 密钥，且密钥在本地未加密存储，需妥善保管。该插件仅处理 Markdown 文件，批量分类前建议备份笔记。若需实时自动触发或依赖复杂规则引擎，此插件可能不适用，它更适合手动触发或批量后处理场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


