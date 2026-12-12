---
uid: 1796981886293001
title: "Obsidian 插件：Spellbook"
tags: ["文字处理", "编辑工具", "效率工具", "obsidian插件"]
description: "让你的拼写检查词典与仓库里的笔记保持同步。你可以从编辑器中添加单词，清理未使用的词汇，并实现自动同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Spellbook

> [!Note] 插件名片
> - 插件名称：Spellbook
> - 插件作者：G Modulus
> - 插件说明：让你的拼写检查词典与仓库里的笔记保持同步。你可以从编辑器中添加单词，清理未使用的词汇，并实现自动同步。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['文字处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gmodulus/obsidian-plugin-spellbook)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?spellbook)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gmodulus/obsidian-plugin-spellbook/master/README.md)



## 概述

Spellbook 旨在解决 Obsidian 自定义拼写词典无法随库同步的问题。由于新版 Obsidian 将词典存储在应用数据目录而非库内，导致跨设备同步失效。该插件通过官方 API 在运行中实时读写词典，将库内的 Markdown 笔记作为词库，实现自定义词汇与本地词典的双向同步，确保你的专业术语、人名等词汇能像普通笔记一样随库迁移。

典型场景包括维护专业术语库或人名列表。例如，你可以创建 `medical-terms.md` 存放医学术语，或 `names.md` 存放特定人名。在编辑器中右键点击未收录的单词，即可一键将其加入词典并自动追加到 `random.md` 中。此外，支持设置自动同步间隔，或在打开库时自动执行同步，无需手动干预。

相比早期依赖外部脚本修改文件的方式，Spellbook 无需关闭 Obsidian 即可安全操作，避免了文件覆盖风险。其特色在于支持双向合并或仅添加模式，并能生成审计报告，识别库中未使用的词典单词。清理功能可安全移除冗余词汇，且操作记录会保留在审计笔记中以便撤销，同时严格保护你手动整理的词库文件不被插件改写。

需注意该插件仅支持桌面端，移动端因缺乏对应 API 无法使用。它要求 Obsidian 版本不低于 1.13.0。如果你不需要跨设备同步自定义词典，或者主要使用移动端，则无需安装此插件。此外，词典覆盖操作具有破坏性，建议谨慎使用，并定期备份你的词库文件夹。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


