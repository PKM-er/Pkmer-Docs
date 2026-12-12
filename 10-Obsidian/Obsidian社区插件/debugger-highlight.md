---
uid: 1796981849354000
title: "Obsidian 插件：Debugger Output Highlight"
tags: ["样式与美化", "编程与脚本", "效率工具", "obsidian插件"]
description: "为代码块中的 GDB、pwndbg、GEF 和 PEDA 输出提供语法高亮。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Debugger Output Highlight

> [!Note] 插件名片
> - 插件名称：Debugger Output Highlight
> - 插件作者：ott3r07
> - 插件说明：为代码块中的 GDB、pwndbg、GEF 和 PEDA 输出提供语法高亮。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['样式与美化', '编程与脚本', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ott3r07/obsidian-debugger-highlight)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?debugger-highlight)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ott3r07/obsidian-debugger-highlight/master/README.md)



## 概述

Debugger Output Highlight 专为在 Obsidian 中记录逆向工程或调试过程的开发者设计，核心功能是为 GDB、pwndbg、GEF 和 PEDA 的输出提供语法高亮。它将这些工具产生的复杂文本转化为结构清晰的代码块，自动识别寄存器、内存地址、反汇编指令及堆栈信息，让原本枯燥的纯文本日志变得直观易读，极大提升了调试笔记的可读性。

典型场景包括记录 CTF 解题思路或撰写逆向分析文章。例如，当你粘贴 pwndbg 的 `context` 输出时，插件能自动高亮当前指令和寄存器变化，让你快速定位断点命中位置；或者在整理 GDB 调试日志时，它能清晰区分代码段与数据段的地址，帮助读者理解程序执行流程，无需在脑海中手动解析原始文本。

相比通用代码高亮插件，该工具具备极强的领域针对性，能精准识别四种调试器的特定格式，包括旧版与新版的输出差异。它还能容忍复制粘贴带来的格式损伤，如制表符转换或行尾空格，确保高亮效果稳定。此外，地址颜色仅基于文本证据显示，避免错误猜测，且完全兼容 Obsidian 原生主题，支持通过 CSS 变量自定义颜色，适应不同用户的视觉偏好。

需要注意的是，该插件仅适用于上述四种调试器的输出，不支持其他编程语言或通用文本的高亮。如果你主要记录 Python 或 JavaScript 等脚本调试日志，此插件无法提供帮助。此外，它依赖于代码块的语言标识，若未正确指定语言标签，高亮功能将不会生效。对于不需要精细解析调试输出，仅做简单文本归档的用户，其价值相对有限。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


