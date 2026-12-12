---
uid: 1796981885340000
title: "Obsidian 插件：Sharpdown"
tags: ["编辑工具", "文字处理", "样式与美化", "obsidian插件"]
description: "扩展并增强 Obsidian 的 Markdown 语法 - 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sharpdown

> [!Note] 插件名片
> - 插件名称：Sharpdown
> - 插件作者：Saad Zahem
> - 插件说明：扩展并增强 Obsidian 的 Markdown 语法 - 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '文字处理', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/saadzahem/obsidian-sharpdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sharpdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/saadzahem/obsidian-sharpdown/master/README.md)



## 概述

Sharpdown 解决了 Obsidian 原生 Markdown 中 `__文本__` 与 `**文本**` 均被渲染为粗体、无法区分下划线的痛点。该插件通过解析 Markdown 源文件，精准识别由双下划线生成的格式，并在阅读视图和实时预览中将这部分内容渲染为带有下划线的样式，同时保持字体粗细继承自父元素，让文档排版更符合直觉。

典型场景包括撰写需要强调特定术语的笔记，或制作包含混合格式（如粗体、斜体、下划线嵌套）的复杂文档。例如，在整理技术文档时，你可以用 `__关键词__` 标记需要特别关注的下划线文本，而用 `**重点**` 标记粗体内容，两者在视觉上清晰区分，无需依赖额外的 CSS 类或手动插入 HTML 标签。

相比同类仅支持基础格式或依赖复杂配置的插件，Sharpdown 严格遵循 CommonMark 强调规则，能正确跳过代码块、数学公式、Wiki 链接及转义字符，确保格式识别的准确性。它采用源文件匹配机制，若渲染结果与源文件结构不符，插件会保守地跳过该部分以避免错误，这种“宁缺毋滥”的策略保证了日常使用的稳定性，尽管在极端边缘情况下可能存在阅读视图与实时预览的细微差异。

使用前需注意，该插件目前仍处于开发阶段，且没有专门的快捷键插入双下划线。它不适合对表格内下划线、脚注内下划线有严格需求，或依赖其他插件动态生成 `<strong>` 标签的场景，因为这些区域会保持粗体显示。此外，由于 `underline` 类名较为通用，若你的主题或 CSS 片段已定义该样式，可能会产生视觉冲突，建议检查现有样式以避免干扰。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


