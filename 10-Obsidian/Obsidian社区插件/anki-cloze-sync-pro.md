---
uid: 1796981844326000
title: "Obsidian 插件：Anki Flashcard Sync Pro"
tags: ["ANKI", "第三方工具集成", "学习与教育", "效率工具", "obsidian插件"]
description: "https://github.com/Xrebirth/obsidian-anki-cloze-sync-pro - 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Anki Flashcard Sync Pro

> [!Note] 插件名片
> - 插件名称：Anki Flashcard Sync Pro
> - 插件作者：Rebirth
> - 插件说明：https://github.com/Xrebirth/obsidian-anki-cloze-sync-pro - 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['ANKI', '第三方工具集成', '学习与教育', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xrebirth/obsidian-anki-cloze-sync-pro)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?anki-cloze-sync-pro)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xrebirth/obsidian-anki-cloze-sync-pro/master/README.md)



## 概述

Anki Flashcard Sync Pro 允许直接在 Obsidian 笔记中编写并同步 Anki 记忆卡片，彻底免去在 Anki 中重复录入的繁琐过程。它支持标准问答、代码练习、选择题、图片遮挡及填空等多种卡片类型，通过识别 Markdown 中的特定标记块，将笔记内容精准转化为 Anki 笔记。插件利用 Anki 笔记 ID 建立双向关联，确保每次编辑后同步的是原有卡片而非重复创建，同时支持 LaTeX 公式、本地媒体文件导入，让你的知识库与记忆库无缝融合。

想象你在复习计算机课程，笔记中既包含知识点讲解，也嵌入了需要记忆的代码片段。你可以直接在笔记里用 `QC` 标记编写代码题，同步后在 Anki 中通过 Tab 键插入空格进行代码补全练习，查看答案时还能对比你的草稿与标准答案。或者在整理英语词汇时，利用填空卡片类型快速生成记忆点，无需切换软件，只需在 Obsidian 中完成写作与同步，即可在 Anki 中享受间隔重复带来的高效记忆体验。

相比同类插件，该工具在安全性与数据完整性上表现突出。它采用块级隔离机制，只有明确包裹在标记内的内容才会被同步，普通笔记绝不会被误操作。在删除保护方面，从笔记中移除卡片默认只会暂停 Anki 中的对应卡片以保留复习历史，彻底删除需二次确认。此外，它具备内容对齐能力，即使卡片在笔记中位置变动，也能通过内容匹配恢复正确的 Anki 关联，避免数据错乱，且不会在 Anki 中写入任何插件特有的追踪标签，保持卡片库的整洁。

使用前需确保 Anki 桌面端保持运行并安装了 AnkiConnect 插件，因为同步过程依赖本地服务通信，若 Anki 关闭则无法同步。该插件仅支持 Obsidian 桌面端，移动端用户无法使用。如果你希望完全脱离 Anki 生态，或不需要在笔记中直接编写卡片，而是倾向于使用 Anki 移动端独立管理卡片，那么这款插件可能并不适合你的工作流。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


