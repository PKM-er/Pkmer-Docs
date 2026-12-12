---
uid: 1796981858160000
title: "Obsidian 插件：Interactive Code Notes"
tags: ["编程与脚本", "模板与链接处理", "编辑工具", "obsidian插件"]
description: "读取源文件，在 Markdown 中标注行，并追踪代码与笔记之间的链接。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Interactive Code Notes

> [!Note] 插件名片
> - 插件名称：Interactive Code Notes
> - 插件作者：Colin
> - 插件说明：读取源文件，在 Markdown 中标注行，并追踪代码与笔记之间的链接。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编程与脚本', '模板与链接处理', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/colinleeo/interactive-code-notes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?interactive-code-notes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/colinleeo/interactive-code-notes/master/README.md)



## 概述

Interactive Code Notes 允许你在 Obsidian 中直接阅读源代码，并在 Markdown 笔记中对特定代码行进行标注。它建立了代码与笔记之间的双向链接，让你既能从代码跳转到解释它的笔记，也能从笔记中的链接跳回具体的代码片段。这种机制将静态的文档与动态的实现紧密关联，帮助你在阅读代码时随时查阅上下文，或在撰写文档时快速定位对应的实现逻辑。

典型场景包括阅读复杂的开源项目或维护大型代码库。例如，当你在 `Reader.java` 的第 20 到 24 行看到一段关于“页面选择”的逻辑时，可以选中这些行添加标注，并链接到 `Design/Page selection.md` 笔记。在笔记中，你可以使用 `[[engine/Reader.java#L20-L24|page selection]]` 这样的语法引用代码。点击笔记中的链接即可打开对应代码行，而在代码阅读器中点击“显示关联笔记”也能跳回该解释。此外，插件还提供了一个配套的 AI 技能，可引导助手自动生成带有双向链接的代码讲解文档。

相比其他代码阅读插件，Interactive Code Notes 的核心特色在于其稳健的链接机制。它支持 Java、C/C++、JavaScript、TypeScript 和 Python 等主流语言，并能在代码编辑后通过存储的代码片段和上下文重新定位标注位置。如果代码发生变动导致匹配模糊，插件会标记出来供你审查。此外，它允许在源码注释中直接引用笔记标题，实现了从代码注释到文档的无缝跳转，且所有索引均在本地内存中完成，无需上传数据。

使用前需注意，行引用基于固定行号，文件移动或重命名后需手动更新链接，否则可能导致跳转失败。该插件主要面向需要深入理解代码逻辑并建立文档关联的用户，不适合仅需快速浏览代码或进行简单语法高亮的场景。如果你使用的是旧版 Code Study 原型，需先禁用旧插件再启用此插件，并重新选择源文件夹，但现有的标注和链接依然保持可读。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


