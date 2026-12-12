---
uid: 1796981876504006
title: "Obsidian 插件：Page Clipper"
tags: ["第三方工具集成", "自动化与AI", "效率工具", "文字处理", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Page Clipper

> [!Note] 插件名片
> - 插件名称：Page Clipper
> - 插件作者：Leo_Messi07
> - 插件说明：
> - 插件分类：['第三方工具集成', '自动化与AI', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/like6666666666/obsidian-web-clipper)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ob-web-clipper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/like6666666666/obsidian-web-clipper/master/README.md)



## 概述

Page Clipper 致力于解决网页内容杂乱、难以归档的痛点，其核心功能是将文章、博客、知乎、公众号及各类论坛的正文精准抓取，并转换为结构清晰的 Markdown 格式存入 Obsidian 库中。插件内置了针对知乎、微信公众号、CSDN、掘金、V2EX、Discourse 等主流站点的专用规则，能自动提取标题、作者、日期等元数据；对于未覆盖的站点，则自动回退至 Mozilla Readability 通用算法提取正文，确保绝大多数网页都能被有效清洗和结构化。

典型使用场景包括快速积累学习资料与灵感笔记。例如，你在阅读知乎深度回答或微信公众号长文时，无需手动复制粘贴，只需运行“剪藏网址”命令，即可将干净的文章正文、保留层级的标题、列表、表格及代码块一键存入指定目录。此外，若你关注多个技术社区，利用批量剪藏功能，可以将 Reddit或 Hacker News 上的多条链接一次性加入队列处理，大幅提升信息收集效率。

相比同类插件，Page Clipper 的特色在于其精细化的站点适配与灵活的处理策略。它不仅支持将图片自动下载至本地附件目录，避免外链失效，还引入了可选的 Jina 兜底机制，当正文过短或遭遇验证码、登录墙拦截时，能尝试获取完整内容。此外，插件提供了可选的 AI 摘要功能，默认关闭，用户可配置指向本地 Ollama，在剪藏的同时生成内容概要，便于后续快速回顾。

使用前需注意，虽然插件功能强大，但并非万能。若目标网页有极强的反爬机制或动态加载内容，抓取效果可能受限，此时需依赖 Jina 兜底或手动处理。此外，该插件侧重于静态网页正文的结构化提取，不适合用于抓取纯视频流、复杂交互式应用或需要完整保留网页原始布局的场景。对于仅需简单链接收藏而非正文提取的用户，此插件可能显得功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


