---
uid: 1796981877069000
title: "Obsidian 插件：PDF Hover Translator"
tags: ["图片与PDF", "文字处理", "学习与教育", "obsidian插件"]
description: "悬停即可翻译 PDF 段落，左右对照查看原文与译文，还能给 PDF 做批注。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF Hover Translator

> [!Note] 插件名片
> - 插件名称：PDF Hover Translator
> - 插件作者：yian
> - 插件说明：悬停即可翻译 PDF 段落，左右对照查看原文与译文，还能给 PDF 做批注。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文字处理', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yian201110/pdf-hover-translator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-hover-translator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yian201110/pdf-hover-translator/master/README.md)



## 概述

PDF Hover Translator 是一款专为 Obsidian 内置 PDF 阅读器设计的翻译与标注工具。其核心功能允许用户在鼠标悬停于 PDF 段落时，即时查看原文与翻译的对照内容。翻译结果支持以悬浮卡片、分屏或独立窗口三种形式展示，用户可根据阅读习惯灵活切换。此外，该插件还集成了 PDF 标注能力，支持高亮、下划线、删除线等样式，并允许在选中文本旁添加笔记，实现阅读与批注的一体化操作。

典型使用场景包括快速查阅外文文献或技术文档。例如，在阅读英文论文时，鼠标悬停在复杂句子上即可在侧边卡片看到中文译文，无需频繁切换窗口或复制文本到外部翻译工具。另一个场景是学习外语时，用户可锁定特定段落，在独立窗口中反复对照原文与译文，利用“置顶”功能保持翻译窗口始终可见，从而提升沉浸式阅读体验。

相比单纯的翻译插件，PDF Hover Translator 的最大特色在于将翻译与 PDF 原生标注深度结合。它不依赖外部浏览器或独立翻译软件，直接在 Obsidian 界面内完成操作，且标注功能独立于翻译存在，即使关闭翻译也能正常批注。值得注意的是，该插件本身不内置翻译引擎，而是通过调用 LLM Translator 插件的接口实现翻译，这意味着用户拥有选择本地模型或远程 API 的灵活性，既可使用 Ollama 进行离线翻译，也可配置云端服务。

使用前需注意，该插件仅支持包含可选文本层的 PDF，纯图片扫描件需先进行 OCR 处理。由于翻译请求会发送至配置的 LLM 服务，使用远程 API 可能产生费用或涉及隐私数据，建议敏感文档使用本地模型。此外，保存标注会直接修改 PDF 文件，若需保留原始文件，建议操作前备份副本。该插件不适合需要离线且无本地模型环境、或仅希望简单复制粘贴翻译的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


