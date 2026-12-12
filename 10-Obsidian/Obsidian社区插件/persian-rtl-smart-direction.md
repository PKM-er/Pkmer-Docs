---
uid: 1796981877254000
title: "Obsidian 插件：Persian RTL Smart Direction"
tags: ["文字处理", "编辑工具", "样式与美化", "obsidian插件"]
description: "只要文本里包含波斯语单词，就一律使用从右到左（RTL）的排版；而拉丁字母、符号以及代码（包括波斯语注释、属性、标题和文件名）则保持从左到右（LTR）的排版。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Persian RTL Smart Direction

> [!Note] 插件名片
> - 插件名称：Persian RTL Smart Direction
> - 插件作者：Fazel Majidfar
> - 插件说明：只要文本里包含波斯语单词，就一律使用从右到左（RTL）的排版；而拉丁字母、符号以及代码（包括波斯语注释、属性、标题和文件名）则保持从左到右（LTR）的排版。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文字处理', '编辑工具', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/creativearcana/Obsidian-Persian-RTL-Smart-Direction)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?persian-rtl-smart-direction)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/creativearcana/Obsidian-Persian-RTL-Smart-Direction/master/README.md)



## 概述

Persian RTL Smart Direction 专为解决波斯语或阿拉伯语与拉丁字母混合排版时的方向混乱问题。它通过智能检测文本中的波斯/阿拉伯字符，自动将段落、标题、属性及列表项调整为从右向左（RTL）显示，同时严格保留代码、URL、特定符号及连续英文短语的从左向右（LTR）顺序。该插件在编辑和阅读视图中均有效，确保混合语言文档呈现专业且清晰的视觉效果，且无需手动插入隐藏字符。

典型场景包括在技术文档中混合使用波斯语说明与代码片段，例如在波斯语句子中嵌入 Git 命令或 Unity 术语时，插件能确保英文单词保持正常阅读顺序，而波斯语部分正确右对齐。另一个场景是编写包含波斯语注释的代码块，插件能识别注释中的 RTL 内容并正确布局，同时保持代码语法结构不变，避免标点符号或列表编号错位。

相比同类插件，其核心优势在于“非破坏性”处理与细粒度上下文感知。它不修改底层 Markdown 文件或元数据，仅调整显示层方向，确保数据纯净。此外，它能独立识别表格单元格中的语言方向，并正确处理纯文本代码块内的波斯语内容，无需外部依赖或网络连接，运行轻量高效。

使用前需注意，该插件主要面向波斯语/阿拉伯语用户，若笔记中完全不包含这两种语言，则不会触发任何效果。它不适合需要手动强制全局 RTL 或 LTR 且希望覆盖所有文本（包括纯英文段落）的场景，因为其逻辑严格基于字符检测。若发现方向未即时更新，可通过命令面板执行“Refresh Persian text direction”强制刷新，但日常使用中通常无需干预。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


