---
uid: 1796981856855000
title: "Obsidian 插件：Idraaak Arabic List Fixer"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "预览并将阿拉伯-印度数字列表标记转换为原生 Markdown 格式，且不改动列表项的文本内容。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Idraaak Arabic List Fixer

> [!Note] 插件名片
> - 插件名称：Idraaak Arabic List Fixer
> - 插件作者：Idraaak
> - 插件说明：预览并将阿拉伯-印度数字列表标记转换为原生 Markdown 格式，且不改动列表项的文本内容。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nedal-dev/idraaak-arabic-list-fixer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?idraaak-arabic-list-fixer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nedal-dev/idraaak-arabic-list-fixer/master/README.md)



## 概述

Idraaak Arabic List Fixer 专门解决阿拉伯语或波斯语笔记中数字列表标记不规范的问题。它核心功能是将阿拉伯-印度数字（如 ١、٢）或波斯数字（如 ۱、۲）组成的列表标记，转换为标准的 Markdown 格式（如 1.、2.）。插件仅修改行首的数字标记部分，严格保留列表项的正文内容、链接、代码块及换行符不变，确保文本主体不受任何影响。

典型场景适用于从网页或文档复制阿拉伯语指令后，发现列表未正确渲染的情况。例如，当你复制一段以 `١) افتح الإعدادات` 开头的文本时，插件能将其预览并转换为 `1. افتح الإعدادات`，使其在 Obsidian 中正确显示为有序列表。另一种情况是处理混合了波斯语数字的笔记，插件能统一将其转化为标准格式，方便后续编辑和渲染。

相比其他通用格式化工具，该插件具有极高的保守性和安全性。它不会自动运行，所有修改都必须经过“预览”环节，并由用户明确点击“应用修复”后才生效。插件能智能识别并跳过代码块、YAML 头、数学公式及 HTML 注释，防止误改。此外，它支持阿拉伯语和波斯语界面，且仅处理标记本身，不改变正文中的任何数字，避免了误伤正文数据。

使用前需注意，该插件并非万能格式化工具，对于深层嵌套列表、被段落打断的列表或包含特殊 HTML 的结构，可能需要手动检查。它也不支持多选范围操作，且对超大笔记（超过 100 万字符）或单次修改超过 300 处的情况有限制。如果你需要自动化的全文档批量重排或复杂的 Markdown 结构重构，此插件可能无法满足需求，它更适合针对特定选区的精准标记修正。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


