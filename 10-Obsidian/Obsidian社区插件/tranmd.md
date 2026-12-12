---
uid: 1796981891376000
title: "Obsidian 插件：TranMD"
tags: ["文字处理", "效率工具", "模板与链接处理", "obsidian插件"]
description: "将笔记或选中的内容复制为干净、可移植的 Markdown 格式，自动去除双链、嵌入、提示框、Frontmatter、注释、标签、高亮和脚注。可直接用于 MarginNote 4 或任何 Markdown 应用。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：TranMD

> [!Note] 插件名片
> - 插件名称：TranMD
> - 插件作者：wjy2335
> - 插件说明：将笔记或选中的内容复制为干净、可移植的 Markdown 格式，自动去除双链、嵌入、提示框、Frontmatter、注释、标签、高亮和脚注。可直接用于 MarginNote 4 或任何 Markdown 应用。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '效率工具', '模板与链接处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/wjy2335/tranmd)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tranmd)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/wjy2335/tranmd/master/README.md)



## 概述

TranMD 旨在解决 Obsidian 笔记导出到其他应用时格式混乱的问题。它通过一键转换，将包含双链、嵌入、YAML 头、高亮及脚注等 Obsidian 特有语法的笔记，清洗为符合标准 Markdown 规范的纯文本。处理后的内容会直接复制到剪贴板，确保粘贴到 MarginNote 4 或任意 Markdown 编辑器时，原本隐藏或无法渲染的语法元素不会泄露，从而获得干净、可移植的文档体验。

典型场景包括将 Obsidian 中精心整理的研究笔记导入 MarginNote 4 进行卡片化阅读，或向外部协作工具发送不含内部链接的文档片段。例如，当你选中一段包含 `[[双链]]` 和 `#标签` 的文本并执行复制命令后，粘贴出的内容会自动变为纯文本别名和普通单词，无需手动删除这些在外部应用中显示为乱码或无效链接的符号。

相比其他导出插件，TranMD 对代码块和块级数学公式提供了保护机制，防止转换规则误伤这些内容。它支持桌面端与移动端（iOS/iPadOS），并允许用户仅复制选中的部分文本而非整篇笔记。此外，它保留了引用块的缩进结构，并将脚注定义转换为列表形式，这种细致的处理使得输出内容在保持简洁的同时，最大程度地还原了原文的逻辑层次。

需要注意的是，行内数学公式中的特殊符号可能无法被完全保护，且本地文件的标准 Markdown 链接在 MarginNote 中不可点击。因此，如果你需要保留笔记内部的导航链接，或者主要需求是双向同步而非单向导出，此插件可能不适合你。它最适合那些希望将 Obsidian 作为知识库，并定期将干净内容同步至其他阅读或管理工具的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


