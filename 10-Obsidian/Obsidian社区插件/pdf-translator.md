---
uid: 1796981877071000
title: "Obsidian 插件：PDF Inline Translator"
tags: ["图片与PDF", "文字处理", "效率工具", "obsidian插件"]
description: "在 PDF 中直接翻译选中文本，自动修复断裂的选区，并将结果保存到 Markdown 笔记中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF Inline Translator

> [!Note] 插件名片
> - 插件名称：PDF Inline Translator
> - 插件作者：yulindai
> - 插件说明：在 PDF 中直接翻译选中文本，自动修复断裂的选区，并将结果保存到 Markdown 笔记中。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/daiyonglin/Obsidian-PDF-translator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-translator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/daiyonglin/Obsidian-PDF-translator/master/README.md)



## 概述

PDF Inline Translator 专为解决在 Obsidian 中阅读 PDF 时的翻译痛点而设计。它允许你在 PDF 中直接划选文本进行即时翻译，并支持将译文连同原文、页码及链接一键保存为 Markdown 笔记。核心功能包括流式显示译文、多引擎切换以及术语表管理，旨在让文献阅读与笔记整理无缝衔接，无需在 PDF 阅读器与笔记软件间反复切换。

典型使用场景包括阅读被公式或图表打断的学术论文。例如，当一句话被中间的数学公式截断，无法一次性选中时，你可以先翻译前半段，点击“追加选区”再选中后半段，插件会自动合并并重新翻译完整句子。此外，当你需要整理文献综述时，可以直接将关键段落“记入笔记”，自动生成包含双向链接的引用块，方便后续回溯原文位置。

相比传统翻译工具，该插件的特色在于“选区拼接”能力，有效解决了复杂排版导致的选区断裂问题。同时，它内置术语表功能，可将自定义术语注入提示词，确保专业名词翻译的一致性。隐私方面，插件仅在触发翻译时发送选中文本，不上传任何笔记或 PDF 文件，API密钥也安全存储在 Obsidian 本地，无遥测数据收集。

使用前需注意，该插件仅支持带有文本层的 PDF，扫描版或纯图片 PDF 无法使用。对于三栏、侧栏或公式极度密集的复杂排版，仍可能需要手动多次拼接选区。此外，若未配置 DeepSeek 等 LLM 引擎密钥，插件将回退至 Google 免费翻译，此时在公式处理上的质量可能不如 LLM 引擎，建议有高精度需求时配置专用 API。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


