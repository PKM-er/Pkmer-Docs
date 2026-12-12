---
uid: 1796981886355008
title: "Obsidian 插件：SRT and VTT Cleaner + IRaMuTeQ (FR)"
tags: ["文字处理", "数据处理", "学术与科研", "obsidian插件"]
description: "提供干净的法语 SRT 和 WebVTT 字幕，合并说话人轮次，应用法语不间断空格，并在本地导出带星标的 IRaMuTeQ 访谈语料库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SRT and VTT Cleaner + IRaMuTeQ (FR)

> [!Note] 插件名片
> - 插件名称：SRT and VTT Cleaner + IRaMuTeQ (FR)
> - 插件作者：lescribeaudio
> - 插件说明：提供干净的法语 SRT 和 WebVTT 字幕，合并说话人轮次，应用法语不间断空格，并在本地导出带星标的 IRaMuTeQ 访谈语料库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '数据处理', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lescribeaudio/obsidian-srt-iramuteq-fr)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?srt-vtt-cleaner-iramuteq-fr)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lescribeaudio/obsidian-srt-iramuteq-fr/master/README.md)



## 概述

SRT and VTT Cleaner + IRaMuTeQ 专为处理法语字幕文件而设计，核心功能是将 Teams、Zoom 或 Whisper 生成的原始 SRT/VTT 文件清洗为可读的 Markdown 访谈记录。它能自动合并同一说话人的连续语句，并保留初始时间戳，同时应用法语排版规范，如在标点前插入窄不换行空格，在引号和欧元符号周围使用不换行空格，确保文本符合法语学术出版标准。

典型场景适用于使用 Zotero 管理文献的社会科学研究者。例如，当你完成一次 Zoom 访谈并导出字幕后，可直接在 Obsidian 中运行插件，将杂乱的字幕转化为带有时间码的整洁笔记，并通过 YAML前置元数据关联 Zotero 文献条目。另一场景是准备 IRaMuTeQ 分析，插件能一键生成带星号标记的语料库格式，自动清理文本中禁止出现的星号，直接导出为 TXM 文件供后续文本分析使用。

相比通用字幕转换工具，该插件的独特之处在于深度集成法语学术工作流。它不仅处理格式清洗，还专门针对 IRaMuTeQ 等定性分析软件优化输出格式，确保导出数据可直接导入。此外，它完全离线运行，零网络调用，保护研究数据隐私，且支持 Zotero 文献笔记工作流，实现了从录音转录到文献关联再到文本分析的全链路本地化操作。

使用前需注意，该插件仅支持法语排版规范，不适合处理其他语言的字幕清洗。它主要面向定性社会科学研究、记者及委员会秘书，若仅需简单字幕格式转换而不涉及 IRaMuTeQ 导出或法语标点规范化，则无需安装。插件未通过 Obsidian 官方人工审核，但基于 MIT 开源协议，代码透明且无外部依赖，适合对数据隐私有严格要求的研究环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


