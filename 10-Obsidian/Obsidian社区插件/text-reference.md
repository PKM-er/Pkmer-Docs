---
uid: 1796981888058003
title: "Obsidian 插件：Text Reference"
tags: ["模板与链接处理", "文字处理", "效率工具", "obsidian插件"]
description: "在行内直接引用选中的文本，支持原生反向链接、上下文预览以及源文变更审查，且无需添加块 ID。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Text Reference

> [!Note] 插件名片
> - 插件名称：Text Reference
> - 插件作者：CH
> - 插件说明：在行内直接引用选中的文本，支持原生反向链接、上下文预览以及源文变更审查，且无需添加块 ID。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['模板与链接处理', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cimuyang/text-reference)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?text-reference)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cimuyang/text-reference/master/README.md)



## 概述

Text Reference 解决了 Obsidian 原生链接难以精确引用段落中特定句子的痛点。它允许你选中任意文字生成行内引用，无需在源文件添加块 ID 或隐藏标记，从而保持原文整洁。核心功能是将选中的文字转化为可点击的链接，实现从日志到专题笔记的精准关联，同时保留完整的上下文预览能力。

典型场景如将日记中的灵感句子直接链接到项目笔记，或引用某篇文章的关键段落。你只需在源笔记选中文字，按快捷键复制引用，粘贴到目标笔记即可。点击引文可跳转原文，按住 Ctrl 悬停则能预览上下文，无需手动查找出处，让知识连接更直观。

相比其他引用插件，Text Reference 的特色在于“原文零改动”和“数据自主”。它不依赖复杂的块 ID 维护，且引文与来源融为一体，接入原生反向链接图谱。若原文发生变动，插件会提示核对，由用户确认是否更新，避免自动覆盖导致的错误。此外，即使卸载插件，笔记中的引文和普通链接依然可读，数据完全掌握在你手中。

使用前需注意，该插件依赖 `data.json` 文件维护精确引用关联，跨设备同步时务必保留此文件。它不适合需要自动化批量引用或复杂双向同步的场景，也不支持移动端深度验证。若你追求极简的笔记结构，希望引用不破坏原文纯净度，且愿意手动确认原文变更，这款插件值得尝试。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


