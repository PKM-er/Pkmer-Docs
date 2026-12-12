---
uid: 1796981846936007
title: "Obsidian 插件：Citation Snowball"
tags: ["学术与科研", "第三方工具集成", "效率工具", "obsidian插件"]
description: "通过 DOI、arXiv 或 PubMed ID 导入论文，然后沿着它们的参考文献和引用关系挑选下一篇论文，并将其转化为文献笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Citation Snowball

> [!Note] 插件名片
> - 插件名称：Citation Snowball
> - 插件作者：Dev
> - 插件说明：通过 DOI、arXiv 或 PubMed ID 导入论文，然后沿着它们的参考文献和引用关系挑选下一篇论文，并将其转化为文献笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学术与科研', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hackrlife/Citation-Snowball)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?citation-snowball)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hackrlife/Citation-Snowball/master/README.md)



## 概述

Citation Snowball 专为学术文献管理设计，核心功能是通过 DOI、arXiv、PubMed 或 OpenAlex ID 导入论文，并模拟系统综述的“滚雪球”过程。它不仅能列出目标论文的参考文献（向后追踪），还能展示引用该论文的其他文献（向前追踪），让你从单篇种子文献出发，逐步发现并筛选出相关的后续研究，最终将其转化为结构化的文献笔记。

典型场景如撰写文献综述时，你只需粘贴一篇核心论文的 DOI，插件即可列出其所有引用和被引文献。你可以按标题、作者或引用量筛选，阅读摘要后勾选需要的论文，一键导入。另一场景是整理参考文献列表，直接粘贴整段引用文本，插件会自动识别其中的所有标识符并批量导入，极大提升了从海量文献中筛选精读篇目的效率。

相比同类插件，它的特色在于双向追踪与防重复机制。通过 DOI、arXiv 等多重标识符匹配，已存在于库中的论文会被自动标记并跳过，避免重复劳动。此外，每篇新笔记都保留来源链接，并在属性中记录种子文献和追踪方向，配合图谱视图可清晰展示文献网络的扩展路径。生成的笔记包含 APA 7 格式引用及 Method、Findings 等预设章节，能直接兼容 Literature Matrix 插件，便于后续综合分析。

使用前需注意，该插件依赖互联网连接，向 OpenAlex、Crossref 等服务发送标识符以获取数据，但不上传笔记内容。对于引用列表不完整的预印本或旧文献，可能无法获取完整的参考文献。若你仅需要简单的 PDF 下载或本地全文检索，而不涉及基于引用关系的文献发现与筛选，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


