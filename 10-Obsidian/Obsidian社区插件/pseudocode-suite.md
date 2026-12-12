---
uid: 1796981879473006
title: "Obsidian 插件：Pseudocode Suite"
tags: ["编程与脚本", "学术与科研", "样式与美化", "obsidian插件"]
description: "用 CLRS 教材的风格编写算法。把伪代码输入或粘贴到可视化构建器中，即可生成带编号、排版精美的代码块。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pseudocode Suite

> [!Note] 插件名片
> - 插件名称：Pseudocode Suite
> - 插件作者：Joy Shen
> - 插件说明：用 CLRS 教材的风格编写算法。把伪代码输入或粘贴到可视化构建器中，即可生成带编号、排版精美的代码块。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['编程与脚本', '学术与科研', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xiao-la/pseudocode-suite)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pseudocode-suite)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xiao-la/pseudocode-suite/master/README.md)



## 概述

Pseudocode Suite 旨在解决在 Obsidian 中编写算法伪代码时排版繁琐的痛点，其核心功能是提供可视化的构建器，让用户无需手动调整 LaTeX 语法，即可直接生成符合《算法导论》（CLRS）教科书风格的排版块。插件支持渲染带有行号、加粗关键字、小型大写过程名及对齐注释的伪代码，并采用 Computer Modern 字体，确保输出效果专业且美观，彻底摆脱了与复杂 LaTeX 代码“搏斗”的体验。

典型使用场景包括将现有代码快速转化为标准伪代码，或从零开始构建算法逻辑。例如，当你粘贴一段 Python 或 C 语言代码时，插件能自动解析缩进和结构，将其转换为带有 `for`、`if` 等标准结构的伪代码行；或者在撰写算法笔记时，直接输入 `if x > 0` 或中文关键词 `如果 x > 0则`，系统会即时将其识别为对应的逻辑块，右侧预览区会实时显示最终的排版效果，极大提升了写作效率。

相比同类插件，Pseudocode Suite 的最大特色在于其强大的“所见即所得”编辑能力和灵活的转换机制。它不仅支持在笔记、引用块甚至 Canvas 卡片中直接编辑现有代码块，还能智能识别多种输入格式，包括带行号的 CLRS 文本、LaTeX 代码以及中文伪代码。此外，它内置了表达式自动排版功能，能自动将 `<=` 转换为 `≤`，将 `NIL` 渲染为小型大写，并将 `floor(n/2)` 显示为标准的数学符号，无需用户手动添加数学公式标记。

需要注意的是，该插件主要面向需要输出标准 CLRS 风格伪代码的用户，如算法课程学习者或论文作者。如果你只需要简单的代码高亮，或者习惯使用其他非 CLRS 风格的伪代码规范，此插件可能并非最佳选择。此外，虽然它支持从多种语言转换，但对于结构极度混乱、缺乏缩进或结束标记的纯文本（如从 PDF 直接复制的无格式文本），解析后可能需要通过 Tab 键手动调整层级，因此不适合对自动化解析要求极高且无法接受少量手动修正的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


