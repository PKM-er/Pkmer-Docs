---
uid: 1796981896359000
title: "Obsidian 插件：WordPeek"
tags: ["学习与教育", "文字处理", "效率工具", "obsidian插件"]
description: "右键点击选中的单词，即可离线即时查词（内置 ECDICT 词典，有道作为备用），并将该单词连同原句和出处一起收集到 Markdown 词汇文件中。实验性内置浏览器支持。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WordPeek

> [!Note] 插件名片
> - 插件名称：WordPeek
> - 插件作者：masino
> - 插件说明：右键点击选中的单词，即可离线即时查词（内置 ECDICT 词典，有道作为备用），并将该单词连同原句和出处一起收集到 Markdown 词汇文件中。实验性内置浏览器支持。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['学习与教育', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/stellarum-j/obsidian-wordpeek)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wordpeek)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/stellarum-j/obsidian-wordpeek/master/README.md)



## 概述

WordPeek 旨在解决阅读英文资料时查词繁琐且缺乏语境记录的问题。它允许用户通过右键菜单即时查询选中的单词或短语，核心功能在于将查询结果连同原句及来源一起整理为结构化的 Markdown 词汇文件。插件内置了包含5 万余条目的 ECDICT 离线词典，优先在本地解析发音和中文释义，确保查询过程无需联网，既保护隐私又提升响应速度。

典型使用场景包括精读英文文章或浏览网页时积累生词。例如，当你在 Obsidian 内置浏览器阅读一篇技术博客，选中 "trade-off" 一词并右键查询，面板会显示其释义及所在原句。点击“收集句子”后，该词及其上下文、来源链接会自动追加到对应文章的词汇笔记中，无需手动复制粘贴，也不会打断当前的滚动位置。

相比同类插件，WordPeek 的特色在于“原句精准捕获”与“离线优先”。它能准确提取单词在段落中的真实语境，即使单词重复出现或包含缩写也能正确解析，绝不编造例句。此外，它支持规则猜测词形还原（如将 "running" 还原为 "run"）并在面板中透明展示这一过程。所有数据均以纯 Markdown 格式存储，每个来源文章对应一个独立文件，便于后续整理和检索。

使用前需注意，该插件目前仅支持桌面端（Windows, macOS, Linux），移动端虽可读取笔记但无法使用查询功能。内置浏览器集成处于实验阶段，默认关闭，且依赖 Obsidian 内部机制，未来版本更新可能导致菜单项失效。此外，查询范围限于 12 个单词以内的词或短语，不支持整句翻译。若需完全离线使用，建议在设置中关闭有道在线回退功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


