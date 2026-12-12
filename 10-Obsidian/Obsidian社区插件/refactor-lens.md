---
uid: 1796981880813000
title: "Obsidian 插件：Refactor Lens"
tags: ["编辑工具", "文字处理", "自动化与AI", "效率工具", "obsidian插件"]
description: "支持行内对比 Markdown 草稿、恢复已删除的文本、追踪段落移动、保存灵感，并可通过 Codex CLI 或 DeepSeek Harness (dsh) 进行重写。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Refactor Lens

> [!Note] 插件名片
> - 插件名称：Refactor Lens
> - 插件作者：YJ
> - 插件说明：支持行内对比 Markdown 草稿、恢复已删除的文本、追踪段落移动、保存灵感，并可通过 Codex CLI 或 DeepSeek Harness (dsh) 进行重写。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文字处理', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lacemou/RefactorLens)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?refactor-lens)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lacemou/RefactorLens/master/README.md)



## 概述

Refactor Lens 是一款专为 Markdown 草稿设计的版本对比工具，它能在 Obsidian 编辑器内直观展示文本的增删改及段落移动情况。该插件通过视觉覆盖层标记差异，而非在笔记中插入 Diff 语法，从而保持文档整洁。其核心能力包括精准定位被删除的内容、追踪段落重组，以及提供基于 Codex CLI 或 DeepSeek Harness 的本地 AI 改写功能，让写作过程中的修改与优化更加高效。

在撰写长文或整理笔记时，你可以指定某份旧版本作为基准，直接在当前编辑器中查看与最新草稿的差异。若发现误删了某段精彩文字，只需选中红色标记的删除内容，点击“恢复”即可原位还原，或将其存入灵感暂存区以备后用。此外，若需润色特定语句，选中文字后调用 AI 改写功能，输入指令即可生成多个候选版本，支持一键采纳或复制局部文本，无需离开编辑器。

相比传统的外部对比工具，Refactor Lens 的最大特色在于其“无侵入性”与“启发式段落追踪”。它不仅能识别大幅移动或轻微改写的段落，还允许你在新旧位置间快速跳转。所有对比标记均基于 CodeMirror 装饰实现，不会污染原始 Markdown 源文件。同时，插件支持将删除内容独立保存至 Vault 内的暂存文件，解决了写作中“怕丢灵感”的痛点，且所有操作均支持标准的撤销与重做机制。

需要注意的是，该插件目前仅支持 macOS 和 Windows 桌面端，Linux 用户尚未得到官方测试支持。AI 改写功能属于可选模块，需自行在本地配置好 Codex 或 DeepSeek Harness 命令行工具及相应密钥，插件本身不处理凭证。若你仅需要简单的文本查找替换，或依赖云端 API 进行实时协作编辑，此插件可能并非最佳选择。此外，段落移动检测基于启发式算法，建议人工复核后再确认段落归属。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


