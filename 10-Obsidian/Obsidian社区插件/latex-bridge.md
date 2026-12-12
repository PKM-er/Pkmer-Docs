---
uid: 1796981860680000
title: "Obsidian 插件：LaTeX Bridge"
tags: ["编辑工具", "学术与科研", "文字处理", "obsidian插件"]
description: "清理粘贴的 LaTeX，实时预览编辑公式，编写易读的伪代码。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LaTeX Bridge

> [!Note] 插件名片
> - 插件名称：LaTeX Bridge
> - 插件作者：tokarievnikitas
> - 插件说明：清理粘贴的 LaTeX，实时预览编辑公式，编写易读的伪代码。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '学术与科研', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tokarievnikitas/latex-bridge)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?latex-bridge)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tokarievnikitas/latex-bridge/master/README.md)



## 概述

LaTeX Bridge 旨在解决从网页或 PDF 复制数学公式到 Obsidian 时格式混乱的问题。它核心功能是将粘贴的 LaTeX 代码自动转换为 Obsidian 原生支持的 Markdown 数学格式，能够智能补全缺失的定界符，清理复制过程中产生的冗余字符，并移除源文本中重复显示的渲染结果。此外，它还提供了公式工作室，允许用户通过实时预览编辑或创建公式，以及编写伪代码块，让数学内容的输入和整理更加直观高效。

典型场景包括从在线教程或论文中粘贴复杂的推导过程。例如，当你粘贴多行等式时，插件能将其识别为对齐环境，自动将等号对齐成列，生成整洁的展示公式。另一个场景是处理包含嵌套括号的行内表达式，插件能准确识别并转换，同时保护代码块和 Mermaid 图表不被误改。如果浏览器剪贴板包含富文本 TeX 源，插件也能优先使用原始代码，确保转换精度。

相比仅做简单文本替换的同类工具，LaTeX Bridge 的特色在于其智能识别与本地化处理。它能区分普通代码与数学围栏，避免误伤非数学内容。所有转换、预览和格式化均在本地运行，无需联网或账号，隐私安全性高。插件还支持对选中文本进行局部转换，而非强制处理整个笔记，这种精细控制让用户在批量处理前可以先小范围测试，降低风险。

使用前需注意，虽然默认仅开启粘贴清理，但用户可手动开启启动时扫描或自动清理功能。这些功能会直接重写笔记内容，建议在首次进行全库批量转换前备份数据，并先在选区中测试效果。该插件不适合需要实时同步云端数学库或依赖外部 API 渲染的场景，因为它完全依赖本地 Obsidian 环境，且主要服务于 LaTeX 到 Markdown 的静态转换，而非动态数学计算。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


