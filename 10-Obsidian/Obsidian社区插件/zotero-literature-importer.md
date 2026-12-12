---
uid: 1796981897695000
title: "Obsidian 插件：Zotero Literature Importer"
tags: ["zotero", "学术与科研", "图片与PDF", "文件管理", "第三方工具集成", "obsidian插件"]
description: "从本地 Zotero 库导入论文，生成带 PDF 副本和可搜索页码标记文本的文献笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Zotero Literature Importer

> [!Note] 插件名片
> - 插件名称：Zotero Literature Importer
> - 插件作者：Marius Rueve
> - 插件说明：从本地 Zotero 库导入论文，生成带 PDF 副本和可搜索页码标记文本的文献笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['zotero', '学术与科研', '图片与PDF', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/mariusrueve/obsidian-zotero-literature-importer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?zotero-literature-importer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/mariusrueve/obsidian-zotero-literature-importer/master/README.md)



## 概述

Zotero Literature Importer 旨在解决学术文献管理中的重复劳动问题，核心功能是将本地 Zotero 库中的论文一键导入 Obsidian，生成包含完整元数据、PDF 副本及可选全文文本的文献笔记。它通过 Zotero 的本地 API 直接读取数据，确保导入过程仅发生在同一台计算机上，不产生任何外部网络请求，从而在保持数据私密性的同时，实现从文献库到知识库的无缝衔接。

典型使用场景包括快速建立个人文献库或整理特定项目的参考资料。例如，当你阅读一篇新论文时，只需在插件中搜索标题或引用键，即可生成结构化的 Markdown 笔记，其中自动关联了 PDF 文件和提取出的全文文本。另一场景是补充已有笔记，若某篇笔记缺少 PDF 附件，可使用“Add PDF”命令直接从 Zotero 中复制文件并建立链接，无需手动拖拽或复制粘贴。

相比其他文献管理插件，该工具最显著的特色在于对现有内容的极致保护。它采用“预览-确认”机制，在更新元数据前会清晰展示变更前后对比，且绝不覆盖用户已编辑的笔记正文、标签或自定义属性。此外，它支持“收养”机制，允许将已存在的笔记关联到 Zotero 条目，并具备失败自动清理功能，确保导入过程中断不会留下残缺文件。这种设计特别适合重视笔记完整性和长期维护的研究者。

使用前需注意，该插件仅支持桌面端（macOS, Windows, Linux），且依赖 Zotero 桌面版开启本地 API 及 Better BibTeX 插件提供的引用键。它仅支持“我的库”，暂不支持群组库或批量导入。此外，插件不进行 OCR，扫描版 PDF 若无文本层则无法提取全文，且 CJK 字体若未嵌入文本映射可能导致提取失败。因此，它不适合需要跨设备同步、处理大量群组文献或依赖自动 OCR 识别扫描件的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


