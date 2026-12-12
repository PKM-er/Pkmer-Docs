---
uid: 1796981876646000
title: "Obsidian 插件：Paper Finder"
tags: ["学术与科研", "搜索与排序", "第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "通过标题关键词、DOI、arXiv ID 或 URL查找研究论文，支持在 OpenAlex、arXiv、INSPIRE-HEP、Crossref 和 Semantic Scholar 中搜索，并将结果保存为源笔记，还可选择附带 PDF。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Paper Finder

> [!Note] 插件名片
> - 插件名称：Paper Finder
> - 插件作者：apratimr7
> - 插件说明：通过标题关键词、DOI、arXiv ID 或 URL查找研究论文，支持在 OpenAlex、arXiv、INSPIRE-HEP、Crossref 和 Semantic Scholar 中搜索，并将结果保存为源笔记，还可选择附带 PDF。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学术与科研', '搜索与排序', '第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/apratimr7/paper-finder)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paper-finder)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/apratimr7/paper-finder/master/README.md)



## 概述

Paper Finder 旨在解决研究人员在 Obsidian 中查找文献时信息碎片化的痛点。它允许用户通过标题关键词、DOI、arXiv ID 或任意 URL 快速检索论文，同时并行搜索 OpenAlex、arXiv、INSPIRE-HEP、Crossref 和 Semantic Scholar 等多个免费学术数据库。插件会自动合并重复结果，展示包含作者、年份、发表刊物及摘要片段的最佳匹配项。选定论文后，它会自动创建符合你模板设置的源笔记，并可选下载 PDF 文件，实现从检索到归档的一站式管理。

典型场景包括：你在讲座中听到一篇论文但只记得部分标题，或在社交媒体上看到半截标题。此时只需输入记忆中的片段，如 "schuller constructive gravity 2020"，插件即可定位目标。另一个场景是处理引用链接，直接粘贴 arXiv 或出版社 URL，插件能解析出 DOI 并补全元数据。对于已在库中的论文，插件会标记“in vault”并直接打开现有笔记，避免重复创建，确保知识库的整洁与一致性。

相比其他文献管理工具，Paper Finder 的核心优势在于无需注册账号或依赖外部引用管理器，所有数据均保留在本地 Obsidian 库中。它特别优化了阅读体验，优先在 Obsidian 内置的 Web Viewer 中打开 arXiv 的 HTML 版本，从而完美渲染数学公式，并在笔记旁分屏显示，便于对照阅读。此外，它支持自定义笔记模板、文件名规则及引用格式，甚至允许调整链接优先级，例如优先使用 arXiv HTML 而非 PDF，提供了高度的个性化配置能力。

需要注意的是，该插件目前处于早期发布阶段，功能仍在迭代中，建议关注后续更新。它仅支持桌面版 Obsidian（Windows、macOS 或 Linux），移动端因文件访问限制不可用。此外，虽然它支持下载 PDF，但主要面向学术文献检索，若你需要管理非学术类文档或进行复杂的参考文献格式化导出，可能需要配合其他插件使用。对于追求轻量级、本地化文献收集的用户而言，这是一个高效的选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


