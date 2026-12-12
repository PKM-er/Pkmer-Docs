---
uid: 1796981879202000
title: "Obsidian 插件：Prompt Assembly"
tags: ["模板与链接处理", "自动化与AI", "效率工具", "obsidian插件"]
description: "展开可复用的笔记片段，并预览结构化提示词。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Prompt Assembly

> [!Note] 插件名片
> - 插件名称：Prompt Assembly
> - 插件作者：JavaMiner
> - 插件说明：展开可复用的笔记片段，并预览结构化提示词。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/javaminer/prompt-assembly)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?code-embed)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/javaminer/prompt-assembly/master/README.md)



## 概述

Prompt Assembly 致力于解决复杂提示词在 Obsidian 中难以复用和管理的痛点。它允许你将指令片段存储在独立笔记中，并通过特定的嵌入语法引用到主提示词里。核心功能包括支持整篇笔记、指定行号、章节标题或 XML 标签等多种粒度的引用，以及强大的变量替换机制。你可以定义包含占位符的模板片段，在调用时传入不同参数，实现一套模板生成多种变体，从而大幅减少重复劳动。

典型场景如构建多语言客服提示词。你可以创建一个 `Templates` 笔记，其中包含 `<VARIABLE>Reply in $1. Tone: ${2:direct}.</VARIABLE>` 这样的定义。在另一个笔记中，只需写入 `![Templates<<VARIABLE>>(English)]`，点击复制即可得到 “Reply in English. Tone: direct.”。另一个场景是维护全局风格指南，将“保持简洁”等通用指令存入 `Ton.md`，在所有需要该风格的提示词中嵌入 `![Ton]`，修改源文件后，所有引用处更新后的文本即可同步生效。

相比仅支持简单文本替换的插件，Prompt Assembly 的特色在于其结构化的数据提取能力。它不仅支持 Markdown 和 XML，还能解析 YAML、JSON 等格式，甚至可以直接从笔记的属性（Frontmatter）或代码块中读取特定字段值。例如，你可以直接引用另一笔记 YAML 属性中的 `host.port` 值，或者从指定的 Markdown 代码块中提取内容。此外，它引入了“包”的概念，通过标记文件夹来限定引用范围，确保短名称引用的唯一性，并支持将整套提示词打包导出为 ZIP 或兼容其他工具的格式。

使用前需注意，该插件依赖严格的文件夹结构和标记文件（如 `.code-embed-root`）来定义引用边界，若未正确设置包根目录，引用可能失效。它主要服务于提示词工程（Prompt Engineering）场景，不适合用于普通的笔记互链或知识图谱构建。如果你不需要复杂的变量注入、结构化数据提取或跨笔记的模板复用，仅希望进行简单的文本拼接，那么该插件的功能可能过于繁重，且其开发版本状态意味着可能存在未完全稳定的边缘情况。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


