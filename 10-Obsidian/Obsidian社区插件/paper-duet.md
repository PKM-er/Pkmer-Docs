---
uid: 1796981876630010
title: "Obsidian 插件：Paper Duet"
tags: ["图片与PDF", "学术与科研", "学习与教育", "文字处理", "obsidian插件"]
description: "在 macOS 上阅读并标注研究类 PDF，还能将英文原文与中文译文并排对照查看。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Paper Duet

> [!Note] 插件名片
> - 插件名称：Paper Duet
> - 插件作者：jejune
> - 插件说明：在 macOS 上阅读并标注研究类 PDF，还能将英文原文与中文译文并排对照查看。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '学术与科研', '学习与教育', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jejunewu/obsidian-paper-duet)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paper-duet)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jejunewu/obsidian-paper-duet/master/README.md)



## 概述

Paper Duet 专为 macOS 用户设计，旨在解决英文论文阅读与中文理解分离的痛点。它允许你在 Obsidian 中直接打开 PDF，实现原文与简体中文译文的双栏对照阅读。核心功能包括同步或独立的滚动模式、灵活的缩放与页码跳转，以及支持荧光笔高亮和文字批注，所有修改均可分别保存至原文和译文文件中，让文献管理更加高效。

典型场景如阅读一篇复杂的计算机科学论文时，你可以开启译文对照，当遇到晦涩的段落时，直接切换至独立滚动模式，仔细比对原文逻辑与中文释义，确保理解无误。或者在撰写文献综述时，利用批注功能在关键论点旁添加中文笔记，并配合 Claudian 插件对选中内容进行智能问答，快速提取核心观点，无需频繁切换外部翻译软件。

相比其他仅支持单栏阅读或纯文本提取的插件，Paper Duet 的最大特色在于其深度的双栏交互体验。它不仅能通过自定义 OpenAI 兼容 API 生成高质量的中文 PDF 译文，还具备强大的批注保留机制，首次保存时自动备份原文件，且支持在原文和译文中独立撤销与恢复草稿。此外，它对复杂版式的支持较好，能尽量保留公式与图表结构，适合对阅读体验有较高要求的用户。

使用前需注意，该插件仅支持 macOS 桌面版，且 PDF 必须包含可提取文字，扫描件无法使用。全文翻译功能依赖本地 Python 环境和 BabelDOC 资源，需预留数百 MB 空间并配置 API 密钥，阅读和批注虽可离线，但翻译过程会产生 API 费用。如果你主要处理扫描件，或不需要中英对照阅读，仅希望简单提取 PDF 文本，那么此插件并非最佳选择，其复杂的翻译环境配置也可能增加初始使用门槛。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


