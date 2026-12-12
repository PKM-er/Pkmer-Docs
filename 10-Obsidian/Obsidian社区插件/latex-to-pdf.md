---
uid: 1796981860821000
title: "Obsidian 插件：LaTeX to PDF"
tags: ["图片与PDF", "学术与科研", "效率工具", "obsidian插件"]
description: "将笔记中的 LaTeX 编译为 PDF，并保存在笔记旁边。优先使用你电脑上的 LaTeX 环境；如果没装，则使用插件内置的 pdfTeX。—— 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LaTeX to PDF

> [!Note] 插件名片
> - 插件名称：LaTeX to PDF
> - 插件作者：somebodil
> - 插件说明：将笔记中的 LaTeX 编译为 PDF，并保存在笔记旁边。优先使用你电脑上的 LaTeX 环境；如果没装，则使用插件内置的 pdfTeX。—— 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图片与PDF', '学术与科研', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/somebodil/latex-to-pdf)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?latex-to-pdf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/somebodil/latex-to-pdf/master/README.md)



## 概述

LaTeX to PDF 允许直接在 Obsidian 笔记中编写 LaTeX 代码，并一键将其编译为 PDF 文件。该插件会读取笔记中标记为 `latex` 或 `tex` 的代码块，调用你电脑上的 LaTeX 环境（如 TeX Live、MacTeX 或 MiKTeX），或者在系统未安装 LaTeX 时，使用内置的 pdfTeX 引擎进行编译。生成的 PDF 默认保存在笔记旁边，也可通过笔记属性自定义存储路径，实现从 Markdown 笔记到专业排版文档的无缝转换。

典型场景包括撰写学术简历或论文初稿。例如，你可以创建一个名为 `Resume.tex.md` 的笔记，在其中直接编写 LaTeX 源码，运行“Build the PDF of this note”命令后，`Resume.pdf` 便会立即生成在相同目录下。对于包含多个章节的长文档，只要文件名以 `.tex.md` 结尾，插件即可识别并支持批量编译所有此类笔记，方便快速预览排版效果。

相比其他插件，其最大特色是内置了基于 WebAssembly 的 pdfTeX 引擎。这意味着即使电脑完全未安装 LaTeX 软件，也能通过该内置引擎完成编译，极大降低了使用门槛。此外，插件支持在文档头部通过注释指定具体的编译器（如 `xelatex` 或 `lualatex`），并能自动处理引用文件（如图片、bib 文件）的查找，确保编译过程的自动化与便捷性。

需要注意的是，内置引擎仅支持 `pdflatex`，不支持 `xelatex` 或 `lualatex`，且其 TeX 版本较旧，可能无法编译依赖新版宏包的文档。首次使用内置引擎编译时，需联网下载所需的 TeX 文件，耗时较长；后续编译则无需联网。此外，该插件仅支持桌面端 Obsidian，不支持手机或平板应用。若你的文档严重依赖最新 LaTeX 特性或必须使用非 pdfTeX 编译器，建议直接安装完整的 LaTeX 环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


