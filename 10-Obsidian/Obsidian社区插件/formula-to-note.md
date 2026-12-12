---
uid: 1796981852826005
title: "Obsidian 插件：Formula to Note"
tags: ["文字处理", "学术与科研", "自动化与AI", "obsidian插件"]
description: "把粘贴的 ChatGPT 解释一键转成笔记，公式、符号表和代码块都能原样保留。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Formula to Note

> [!Note] 插件名片
> - 插件名称：Formula to Note
> - 插件作者：zhibird
> - 插件说明：把粘贴的 ChatGPT 解释一键转成笔记，公式、符号表和代码块都能原样保留。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '学术与科研', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zhibird/gptchat-to-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?formula-to-note)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zhibird/gptchat-to-obsidian/master/README.md)



## 概述

Formula to Note 专为解决从 ChatGPT 等 AI 助手复制数学内容到 Obsidian 时格式错乱的问题而设计。其核心功能是在粘贴瞬间自动识别并转换裸露的 LaTeX 代码，将其包裹为标准的 Obsidian 公式语法，同时完整保留符号表、代码块及图片引用，确保笔记内容的结构化与可读性。

典型场景包括整理数学推导或机器学习笔记。例如，当你从对话中复制包含 $\tau_t$ 或 $y_t=m_{t+H}-m_t$ 的段落时，插件会自动添加定界符并重建被网页复制打乱的“符号-含义”对照表。此外，对于偏好数据（如 Prompt与 Response 对比），它能自动转换为 Obsidian 的 Callout 格式，使笔记结构更清晰。

相比同类插件，Formula to Note 的特色在于对无定界符 TeX 的精准识别以及对中国语境下符号表的修复能力。它不仅能处理行内公式，还能在表格单元格内正确保留条件概率等复杂表达式，且支持通过侧边栏 Σ 按钮对已存在的笔记内容进行二次格式化，灵活性高于仅支持粘贴转换的工具。

需要注意的是，该插件主要依赖本地解析，无法处理需要外部权限验证的图片，导出笔记中的图片链接仍依赖原主机可用性。它不适合用于纯文本笔记管理或不需要公式渲染的场景，若你仅处理简单文本且无数学公式需求，安装此插件可能并无必要。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


