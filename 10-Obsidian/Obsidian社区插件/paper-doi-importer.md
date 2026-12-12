---
uid: 1796981876630008
title: "Obsidian 插件：Paper DOI"
tags: ["学术与科研", "文件管理", "图片与PDF", "第三方工具集成", "效率工具", "obsidian插件"]
description: "支持引导式进度导入论文元数据，可自定义笔记和 PDF 的存储路径，并可选下载 PDF 文件。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Paper DOI

> [!Note] 插件名片
> - 插件名称：Paper DOI
> - 插件作者：ryan shygun
> - 插件说明：支持引导式进度导入论文元数据，可自定义笔记和 PDF 的存储路径，并可选下载 PDF 文件。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '文件管理', '图片与PDF', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/a-shygun/Paper-DOI)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paper-doi-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/a-shygun/Paper-DOI/master/README.md)



## 概述

Paper DOI 插件旨在简化文献管理流程，通过输入 DOI 即可自动从 Crossref、OpenAlex 或 arXiv 等来源抓取论文元数据，并生成结构化的 Markdown 笔记。其核心功能在于将分散的论文信息整合为统一的 Obsidian 笔记格式，同时支持在检测到可用链接时自动下载 PDF 文件，实现从“查找”到“归档”的一站式操作，大幅减少手动复制粘贴和文件整理的时间成本。

典型使用场景包括快速整理新发现的学术文章。例如，当你读到一篇关于气候变化的最新研究时，只需复制其 DOI 链接，运行插件命令，系统便会自动创建包含标题、作者、摘要及关键词的笔记，并尝试保存 PDF。对于 arXiv 上的预印本，插件还能提取特有的分类和评论信息，确保技术细节完整保留在笔记中，方便后续回顾与引用。

相比其他文献管理工具，Paper DOI 提供了高度可配置的模板系统，允许用户自定义笔记结构，如通过变量替换灵活安排标题、DOI 或 PDF 链接的位置。此外，它具备多源数据回退机制，当主数据源缺失摘要时，会尝试从 Europe PMC 或 Nature 页面获取补充信息，提高了元数据获取的完整性和成功率，尤其适合需要精细控制笔记格式的研究者。

需要注意的是，PDF 下载功能属于“尽力而为”，若出版社要求订阅或屏蔽自动请求，插件将无法保存 PDF，但笔记仍会正常生成。此外，该插件依赖预定义的模板文件，若模板缺失将导致导入失败。因此，它不适合那些完全依赖插件自动排版且对 PDF 获取有强制性要求、或希望插件能自动处理非 DOI 来源（如直接粘贴网页文本）的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


