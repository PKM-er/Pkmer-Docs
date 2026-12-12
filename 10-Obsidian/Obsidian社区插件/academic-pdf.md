---
uid: 1796981843406004
title: "Obsidian 插件：Academic PDF"
tags: ["图片与PDF", "学术与科研", "样式与美化", "发布工具", "obsidian插件"]
description: "将笔记导出为 LaTeX 级别的 PDF：支持学术排版、定理与算法块、Booktabs 表格、目录，以及实时分页预览。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Academic PDF

> [!Note] 插件名片
> - 插件名称：Academic PDF
> - 插件作者：Giacomo Berti
> - 插件说明：将笔记导出为 LaTeX 级别的 PDF：支持学术排版、定理与算法块、Booktabs 表格、目录，以及实时分页预览。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['图片与PDF', '学术与科研', '样式与美化', '发布工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bertigiacomo/academic-pdf-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?academic-pdf)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bertigiacomo/academic-pdf-obsidian/master/README.md)



## 概述

Academic PDF 将 Markdown 笔记转化为具备 LaTeX 排版质量的 PDF文档，无需安装复杂的 LaTeX 环境。它提供 Computer Modern 字体、自动断行与连字处理，并原生支持定理、引理、算法等学术块及 Booktabs 表格。笔记内容保持纯 Markdown 格式，学术结构通过普通围栏代码块定义，确保在没有插件时依然可读，同时在 Obsidian 实时预览与最终导出的 PDF 中呈现完全一致的视觉效果。

该插件适用于撰写课程讲义、研究论文或技术报告等需要严谨排版的场景。例如，你可以直接编写带有标签的定理块，并在正文中通过 `\ref` 命令实现自动交叉引用，生成如“定理 2”这样的动态编号；或者使用算法块记录伪代码，系统会自动添加行号、关键字高亮及注释。此外，通过 Frontmatter 配置标题、作者和摘要，插件能自动生成包含罗马数字页码的目录和标准标题页，极大简化了长文档的整理工作。

相比同类导出插件，Academic PDF 的核心优势在于其“所见即所得”的实时分页预览。侧边栏会随输入即时更新，并仅重新布局发生变化的页面，即使处理上百页的长文档也能保持流畅。它精准还原了 LaTeX 的排版细节，如公式与标点间的间距、章节编号逻辑以及跨页表格的表头重复功能。这种高保真的预览体验让用户能在导出前直观检查版式，避免了传统导出工具中常见的格式错乱问题，真正实现了从笔记到出版级文档的无缝衔接。

需要注意的是，该插件仅支持桌面版 Obsidian，因为 PDF 生成依赖 Electron 打印引擎，移动端用户无法使用。此外，虽然插件本身不发起网络请求且隐私安全，但它基于 GPL v3 协议，若用于商业闭源项目需留意合规性。如果你只需要简单的文本导出，或主要依赖移动端进行笔记管理，此插件并非最佳选择；它更适合对排版细节有极高要求、且主要在电脑上处理学术或技术文档的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


