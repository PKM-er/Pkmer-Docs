---
uid: 1796981864971000
title: "Obsidian 插件：MathJax Complete"
tags: ["编辑工具", "学术与科研", "效率工具", "obsidian插件"]
description: "在数学公式中提供 LaTeX 命令的自动补全和预览功能。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MathJax Complete

> [!Note] 插件名片
> - 插件名称：MathJax Complete
> - 插件作者：Tomas Gutierrez
> - 插件说明：在数学公式中提供 LaTeX 命令的自动补全和预览功能。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编辑工具', '学术与科研', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/t0masgutierrez/mathjax-complete)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?mathjax-complete)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/t0masgutierrez/mathjax-complete/master/README.md)



## 概述

MathJax Complete 专为解决 Obsidian 中编写 LaTeX 公式时命令拼写繁琐、易出错的问题而设计。其核心功能是在数学模式内提供智能补全建议：当你在 `$...$` 或 `$$...$$` 中键入反斜杠 `\` 时，插件会立即列出所有可用的 LaTeX 命令。你只需继续输入字母即可快速筛选，通过方向键选择后按 Tab 键插入，极大提升了公式编辑的效率与准确性。

假设你需要插入一个分式，传统方式需手动回忆并键入完整的 `\frac{}{}` 结构。使用本插件后，你只需键入 `\fr`，建议列表会即时显示 `\frac`，选中并插入后，光标会自动定位到第一个空括号内，让你能直接开始输入分子，无需反复调整光标位置。这种“所见即所得”的补全机制同样适用于矩阵、求和等复杂环境，显著减少了因语法错误导致的渲染失败。

相比其他仅显示纯文本命令的补全插件，MathJax Complete 的最大特色是在每个建议项右侧实时渲染数学预览，让你能直观确认命令效果，避免混淆相似符号。此外，它直接读取 Obsidian 内置的 MathJax 系统，确保命令列表与当前环境完全同步，且所有匹配与渲染均在本地离线运行，无需依赖网络，既保护隐私又保证响应速度。

需要注意的是，该插件目前仅在 macOS 上经过测试，移动端体验尚未验证，若你主要在手机端使用 Obsidian，建议谨慎安装。此外，它专注于命令补全与预览，并不提供公式模板库或高级排版辅助功能。如果你需要的是复杂的公式库管理或跨平台一致的移动端体验，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


