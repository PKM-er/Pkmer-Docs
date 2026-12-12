---
uid: 1796981864953000
title: "Obsidian 插件：Math Note IME"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "在 macOS 上，支持通过拼音输入公式，并可在中英文输入源之间切换。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Math Note IME

> [!Note] 插件名片
> - 插件名称：Math Note IME
> - 插件作者：1
> - 插件说明：在 macOS 上，支持通过拼音输入公式，并可在中英文输入源之间切换。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ppppangu/Math-Note-IME)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?math-note-ime)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ppppangu/Math-Note-IME/master/README.md)



## 概述

Math Note IME 专为 macOS 用户设计，旨在解决在 Obsidian 中混合输入中文与数学公式时，输入法频繁手动切换的繁琐问题。它允许你直接在苹果拼音输入法下，通过输入 `mk` 或 `dm` 并回车，快速插入行内或行间数学公式，同时自动将系统输入法切换至英文。当输入中文词汇如“门口”时，系统会保持中文状态；一旦进入公式或注释区域，它会自动切换到英文，实现无缝衔接。

典型的使用场景是撰写包含大量公式的技术笔记或论文。例如，当你写完一段中文描述后，直接输入 `mk` 回车即可开始编写 LaTeX 公式，无需手动点击菜单栏切换输入法。另一个场景是在公式结束后继续输入中文，只需在公式后输入一个空格，插件会自动切回中文输入法；若在英文模式下误触中文，输入双空格即可切回中文并清除多余空格，极大提升了长文档的编辑流畅度。

相比同类插件，Math Note IME 提供了高度灵活的规则引擎。它内置了 11 条常用规则，并允许用户自定义触发词，甚至可以将特定规则限制在指定的文件夹、笔记或标签中生效。此外，它与 LaTeX Suite 插件兼容良好，能智能识别占位符，避免重复展开，同时支持在公式内通过 Tab 键快速跳转括号或退出公式，兼顾了自动化与手动控制的便利性。

需要注意的是，该插件仅支持 macOS 系统，且依赖本地安装的 `macism` 工具来执行输入法切换，因此不适合 Windows 或 Linux 用户。如果你不需要在中文语境下频繁编写数学公式，或者对系统底层工具的安装配置感到困扰，可能不必安装此插件。它完全在本地运行，不上传任何数据，适合注重隐私且追求高效混合输入体验的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


