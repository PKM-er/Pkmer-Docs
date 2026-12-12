---
uid: 1796981844077001
title: "Obsidian 插件：AI Tag Consolidator"
tags: ["自动化与AI", "效率工具", "数据处理", "obsidian插件"]
description: "找出像 #idea 和 #ideas，或者 #to-do 和 #todo 这类几乎重复的标签，逐个检查每组，并在你的仓库中合并它们。可选的 AI 处理，支持撤销。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：AI Tag Consolidator

> [!Note] 插件名片
> - 插件名称：AI Tag Consolidator
> - 插件作者：Atlas Creative
> - 插件说明：找出像 #idea 和 #ideas，或者 #to-do 和 #todo 这类几乎重复的标签，逐个检查每组，并在你的仓库中合并它们。可选的 AI 处理，支持撤销。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['自动化与AI', '效率工具', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-ai-tag-consolidator)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ai-tag-consolidator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-ai-tag-consolidator/master/README.md)



## 概述

AI Tag Consolidator 旨在解决 Obsidian 库中因拼写差异导致的标签碎片化问题。它通过规则自动识别大小写、单复数、连字符及近似拼写等近义标签，将分散的标签归组，并支持在合并前人工审核。核心功能是跨全库统一标签，消除如 `#idea` 与 `#ideas` 这类冗余，确保笔记索引的整洁与一致性。

典型场景包括整理长期积累的笔记库。例如，当你发现 `#to-do`、`#todo` 和 `#To-Do` 混用时，插件会将它们归为一组，你只需确认保留 `#todo` 并执行合并，所有笔记中的旧标签便会自动更新。另一个场景是处理技术标签，如 `#javascript` 与 `#js`，若开启 AI 功能，插件还能识别这种语义上的同义词，进一步简化标签体系。

相比仅靠手动查找替换，该插件提供了可视化的审核界面，显示每组标签的使用频率，允许你自定义保留哪个标签或关闭特定分组。其特色在于支持可选的 AI 辅助，能识别规则无法覆盖的同义词，且兼容 OpenAI、Ollama 等多种端点。此外，它具备完整的撤销机制，合并后若发现误操作，可一键恢复所有受影响的笔记，极大降低了误改风险。

使用前需注意，若不使用 AI 功能，所有处理均在本地完成，无网络请求；若启用 AI，仅发送标签名称至指定端点，不涉及笔记内容。该插件不适合需要频繁动态生成新标签的场景，也不处理代码块内的标签。对于标签体系极其简单或已严格规范化的用户，其价值可能有限。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


