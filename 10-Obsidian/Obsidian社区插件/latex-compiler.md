---
uid: 1796981860680003
title: "Obsidian 插件：Latex Compiler"
tags: ["学术与科研", "图片与PDF", "编辑工具", "obsidian插件"]
description: "直接在代码块中编译 LaTeX 为 PDF 或 SVG，并支持包含仓库文件。无需单独安装 LaTeX。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Latex Compiler

> [!Note] 插件名片
> - 插件名称：Latex Compiler
> - 插件作者：moshe kalman weinstock
> - 插件说明：直接在代码块中编译 LaTeX 为 PDF 或 SVG，并支持包含仓库文件。无需单独安装 LaTeX。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['学术与科研', '图片与PDF', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kalmanmoshe/obsidian-latex-compiler)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?latex-compiler)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kalmanmoshe/obsidian-latex-compiler/master/README.md)



## 概述

Latex Compiler 允许直接在 Obsidian 代码块中运行完整的 LaTeX 编译器，无需在系统中单独安装 TeX Live或配置任何外部环境。它内置了 pdfTeX 和 XeTeX 引擎，支持编写包含文档类、宏定义及多页输出的复杂文档，并能将结果渲染为 PDF 或 SVG。插件会自动按需下载并缓存所需的 TeX 包，让数学排版和图形绘制变得像普通笔记编辑一样简单，且对内存占用进行了优化，甚至支持 Android 平台。

想象你正在整理一份包含复杂公式的数学笔记，只需在 Markdown 中插入 `latex` 代码块，即可直接引用 Vault 内的 `.bib` 参考文献库或 `.sty` 样式文件进行编译。或者，当你需要展示一个 TikZ 绘制的几何图形时，可以使用 `latexsvg` 类型将其转换为矢量图嵌入笔记。这种工作流允许你将 LaTeX 代码拆分为多个代码块，通过依赖引用机制复用代码片段，就像管理一个标准的 LaTeX 项目一样灵活。

与仅能渲染单个公式的轻量级插件不同，它支持完整的 LaTeX 项目结构，允许通过相对路径引用 Vault 中的图片、类文件甚至其他代码块作为依赖。其独特的日志系统能将编译错误直接显示在渲染区域，并提供结构化的完整日志视图，极大降低了调试难度。此外，它兼容现有的 `tikz` 代码块格式，无需重写旧笔记，且渲染结果支持保存至 Vault 或进一步处理，实现了从编写到输出的闭环。

需要注意的是，首次使用未缓存的 TeX 包时必须联网下载，之后方可离线使用；iOS 平台目前仅支持查看缓存结果，无法执行编译。如果你只需要简单的行内数学公式渲染，或者希望完全离线且不想依赖第三方镜像服务，这款插件可能显得过于复杂。它更适合需要处理多页文档、复杂引用关系或在移动端进行专业排版的用户，而非追求极简公式显示的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


