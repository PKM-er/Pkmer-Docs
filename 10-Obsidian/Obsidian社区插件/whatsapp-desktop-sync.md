---
uid: 1796981896121006
title: "Obsidian 插件：WhatsApp Desktop (macOS)"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "同步 WhatsApp桌面版的聊天记录到你的仓库。仅支持 macOS。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WhatsApp Desktop (macOS)

> [!Note] 插件名片
> - 插件名称：WhatsApp Desktop (macOS)
> - 插件作者：Guilherme Vinicius Schroder
> - 插件说明：同步 WhatsApp桌面版的聊天记录到你的仓库。仅支持 macOS。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gvschroder/obsidian-whatsapp-desktop-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?whatsapp-desktop-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gvschroder/obsidian-whatsapp-desktop-notes/master/README.md)



## 概述

WhatsApp Desktop (macOS) 插件将 macOS 版 WhatsApp 桌面端的聊天记录自动同步为 Obsidian 笔记，核心功能是读取本地数据库并生成结构化的 Markdown 文件。它按对话创建文件夹，并根据你设定的时间粒度（年、月、周、日或单篇）生成笔记，同时自动更新包含参与者、时间范围等元数据的前置属性。整个过程仅在本地进行，插件以只读方式访问数据，不联网，确保隐私安全。

典型使用场景包括个人沟通归档与项目协作记录。例如，你可以将与客户 Alice 的长期对话按月整理，方便回溯特定月份的沟通细节；或者将“项目 Falcon”群组的讨论按周同步，快速查找某一周内关于进度或文件的讨论。这种结构化的笔记形式让你能利用 Obsidian 的双向链接和搜索功能，将聊天内容无缝融入个人知识管理体系。

相比其他同步工具，该插件的特色在于高度灵活的笔记分割策略和媒体识别能力。你可以随时调整时间粒度，插件会智能重组现有笔记而不丢失数据。此外，它能识别照片、视频、音频、文档等媒体类型，并在笔记中保留文件名、时长或说明，虽然不直接嵌入文件，但提供了清晰的引用索引。消息以纯文本形式写入，有效防止了外部链接或代码注入 Vault 的风险，且支持增量同步，避免重复内容。

使用前需注意，该插件仅支持 macOS 系统，且要求安装官方 WhatsApp Desktop 应用并授予 Obsidian“完全磁盘访问权限”，这在企业环境中可能涉及合规审查。它不适合需要直接嵌入媒体文件到笔记、或在 Windows/Linux 系统上使用的用户。此外，重建笔记操作会覆盖手动编辑的内容，因此在笔记中做大量手动修改时需谨慎使用“重建”功能。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


