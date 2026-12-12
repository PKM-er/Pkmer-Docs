---
uid: 1796981860805000
title: "Obsidian 插件：LaTeX Super Converter"
tags: ["编辑工具", "学术与科研", "文字处理", "obsidian插件"]
description: "将 \\( \\) 和 \\[ \\] 这类 LaTeX 分隔符转换为 Obsidian 兼容的 $ 和 $$，并自动识别那些完全没加分隔符的裸 LaTeX 公式。表格、加粗、代码和链接都能完整保留。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LaTeX Super Converter

> [!Note] 插件名片
> - 插件名称：LaTeX Super Converter
> - 插件作者：kimeng
> - 插件说明：将 \( \) 和 \[ \] 这类 LaTeX 分隔符转换为 Obsidian 兼容的 $ 和 $$，并自动识别那些完全没加分隔符的裸 LaTeX 公式。表格、加粗、代码和链接都能完整保留。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '学术与科研', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/fqm1149/latex-super-converter)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?latex-super-converter)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/fqm1149/latex-super-converter/master/README.md)



## 概述

LaTeX Super Converter 专为解决 AI 生成或网络复制的 LaTeX 公式在 Obsidian 中无法渲染的问题。它不仅能将标准的 `\( \)` 和 `\[ \]` 定界符转换为 Obsidian 兼容的 `$` 和 `$$`，更具备核心能力：自动识别没有任何定界符的“裸公式”。通过分词、区间生长与证据校验机制，插件能精准锁定正文中夹杂的数学表达式，将其包裹为合法的数学块，同时确保 Markdown 表格、加粗、代码块及链接等格式完全不受影响。

典型场景包括处理 AI 助手输出的数学推导，或整理从网页、PDF 复制的学术笔记。例如，当笔记中出现 `n_p(G) \equiv 1 \pmod p` 这样无定界符的公式时，插件会自动将其识别并转换为 `$n_p(G) \equiv 1 \pmod p$`。对于包含矩阵或分段函数的多行公式，它也能正确保留内部换行并提升为独立的 `$$` 块，让 MathJax 能够正确渲染复杂的数学结构。

相比同类工具，该插件的最大特色在于极致的安全性与对 Markdown 结构的深度保护。它内置了写回前的完整性校验机制，若检测到转换可能导致定界符落单或内容截断，会自动放弃写入并保留原文，防止笔记损坏。此外，它能智能区分表格竖线与数学绝对值符号，避免误判，且支持调节识别强度，从保守到激进满足不同笔记风格的需求，全程离线运行，无网络请求。

使用前需注意，该插件主要面向包含大量数学内容的笔记，若笔记中几乎无公式，则无需安装。虽然插件提供了强大的自动识别，但对于极其复杂或格式混乱的文本，建议先在副本上测试。插件默认只处理当前笔记，如需批量处理全库，需手动触发相应命令。它不改变笔记的逻辑结构，仅做语法规范化，因此不适合用于需要保留原始 LaTeX 源码不变的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


