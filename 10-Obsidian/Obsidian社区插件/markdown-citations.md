---
uid: 1796981863839004
title: "Obsidian 插件：Markdown Citations"
tags: ["学术与科研", "文字处理", "文件管理", "obsidian插件"]
description: "从 .bib 或 .json（CSL-JSON）文件创建可移植的 Markdown 引用和参考文献，无论这些文件是用什么工具生成的。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Markdown Citations

> [!Note] 插件名片
> - 插件名称：Markdown Citations
> - 插件作者：hkohlhoff
> - 插件说明：从 .bib 或 .json（CSL-JSON）文件创建可移植的 Markdown 引用和参考文献，无论这些文件是用什么工具生成的。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学术与科研', '文字处理', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hkohlhoff/markdown-citations)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?markdown-citations)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hkohlhoff/markdown-citations/master/README.md)



## 概述

Markdown Citations 允许用户直接从 BibTeX 或 CSL-JSON 文件生成标准的 Markdown 格式引用和参考文献列表。其核心优势在于生成的文本是纯 Markdown，即使禁用插件或导出笔记，引用内容依然保持可读且可直接发布，无需依赖专有格式。所有处理均在本地完成，不涉及任何网络请求或遥测数据，确保隐私安全，并支持桌面端与移动端同步使用。

在撰写学术论文或长文时，你可以将 Zotero 导出的 .bib 文件配置为文献源，在笔记中通过命令快速插入括号式或叙述式引用，并附带页码等定位信息。对于长篇文档，若采用多笔记嵌入结构，插件还能将主笔记及其嵌入章节的引用汇总到一份共享的参考文献列表中，甚至能生成一份展开所有嵌入内容、格式统一的最终出版笔记，极大简化了多文件协作的排版工作。

相比其他引用插件，Markdown Citations 提供了高度灵活的本地化支持，内置九种常用学术风格（如 APA、IEEE）和十二种语言环境（含简体中文），且支持在 Vault 内使用自定义 .csl 文件。它允许为单个笔记单独覆盖引用风格，并支持在 Vault 内直接创建和管理本地 CSL-JSON 参考文献库，无需强制绑定 Zotero 等外部软件，适合偏好轻量级工作流的用户。

需要注意的是，该插件目前不支持将多个来源合并为单一的引用簇，每次插入仅对应一个来源。此外，虽然它支持复杂的嵌入式文档工作流，但主要面向个人知识库管理，若你需要团队协作或复杂的数据库同步功能，可能需要配合其他工具。对于仅需简单脚注或不希望处理 BibTeX 格式的用户，其配置和文件管理流程可能略显繁琐。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


