---
uid: 1796981846059009
title: "Obsidian 插件：Broken Heading Links"
tags: ["模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "找出那些指向已不存在标题或块内容的链接（例如 [[Note#旧标题]]），并一键修复。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Broken Heading Links

> [!Note] 插件名片
> - 插件名称：Broken Heading Links
> - 插件作者：Atlas Creative
> - 插件说明：找出那些指向已不存在标题或块内容的链接（例如 [[Note#旧标题]]），并一键修复。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-broken-heading-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?broken-heading-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-broken-heading-links/master/README.md)



## 概述

Broken Heading Links 专门解决 Obsidian 中指向已失效标题或代码块的链接问题。当笔记内的标题被重命名或删除后，原有的 `[[Note#Heading]]` 或 `[[Note#^abc123]]` 链接会失效，但 Obsidian 原生功能仅提示笔记缺失，无法识别此类内部结构错误。该插件通过扫描整个库或当前笔记，精准定位这些无法解析的标题与代码块链接，并提供一键修复功能，帮助用户快速恢复笔记间的逻辑连接，避免知识网络出现断裂。

典型场景包括日常维护大型知识库时，批量重命名章节标题导致大量内部引用失效。例如，将“项目计划”中的“时间线”标题改为“日程表”后，其他笔记中指向旧标题的链接全部失效。此时运行插件检查，它会列出所有受影响的位置，并建议最接近的现有标题“日程表”。用户只需点击“修复”，插件便会自动更新链接，同时保留原有的笔记路径、别名及嵌入标记，无需手动逐个查找和修改。

相比其他仅报告错误位置的插件，其核心特色在于智能建议与自动化修复能力。它能计算目标笔记中现有标题与失效链接的相似度，从而准确推荐最可能的正确标题，有效捕捉拼写错误或微小改动。此外，插件具备严格的安全机制，若某行文本在扫描后发生变动，它绝不会自动编辑该行，而是要求重新运行检查以获取最新状态，确保修复过程不会意外覆盖用户的新编辑内容。

需要注意的是，该插件仅处理标题和代码块链接，对于指向缺失笔记、图片或 PDF 的链接，由于 Obsidian 已原生支持提示，插件会自动跳过这些情况。因此，它不适合用于解决笔记文件本身丢失的问题。此外，所有操作均在本地完成，不产生任何网络请求，适合注重隐私的用户。若你的工作流主要依赖外部链接或媒体文件管理，此插件的效用可能有限，建议专注于内部结构维护的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


