---
uid: 1796981877077000
title: "Obsidian 插件：PDF Markup"
tags: ["图片与PDF", "编辑工具", "学术与科研", "obsidian插件"]
description: "在类似预览的查看器中，你可以对 PDF 进行高亮、添加笔记、文字和手绘，这些内容会直接保存在 PDF 文件里。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF Markup

> [!Note] 插件名片
> - 插件名称：PDF Markup
> - 插件作者：elipexx
> - 插件说明：在类似预览的查看器中，你可以对 PDF 进行高亮、添加笔记、文字和手绘，这些内容会直接保存在 PDF 文件里。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/elisaurrejola16/obsidian-pdf-markup)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-markup)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/elisaurrejola16/obsidian-pdf-markup/master/README.md)



## 概述

PDF Markup 是一款专为 Obsidian 打造的 PDF 标注工具，旨在解决在笔记库中直接编辑 PDF 的需求。它提供类似 macOS 预览（Preview）的交互体验，支持高亮、添加文本框、插入便签笔记以及自由绘图。其核心优势在于所有修改均以标准 PDF 注释形式直接写入文件内部，无需依赖外部链接或同步，确保标注数据与 PDF 文件本身紧密绑定，便于长期保存和跨应用共享。

典型使用场景包括文献阅读与资料整理。例如，当你下载一篇学术论文 PDF 到 Obsidian 库中时，可以直接在文中高亮关键结论，并在旁边添加黄色便签记录自己的理解；或者在合同文档中用画笔圈出重要条款并添加文字说明。这些操作完成后，即使关闭 Obsidian，在其他支持 PDF 注释的软件中打开该文件，依然能看到所有标注内容，实现了无缝的知识管理体验。

相比其他仅生成独立笔记链接的 PDF 插件，PDF Markup 的最大特色是“本地化”与“标准性”。它不产生额外的 Markdown 链接文件，而是利用 pdf-lib 和 pdf.js 技术将注释嵌入 PDF 二进制结构中，这意味着你的标注能被 Adobe Acrobat、浏览器等通用工具识别。此外，插件具备自动备份机制，在首次保存前会自动将原始 PDF 副本存入隐藏目录，防止误操作导致原文件损坏，且全程无网络请求，保障隐私安全。

需要注意的是，该插件目前仅支持桌面端使用，且处于早期版本阶段，绘图和评论功能经过测试较少，建议重要文件先保留原档。它不适合需要搜索 PDF 内部文本、查看大纲面板或希望将高亮内容直接同步为 Obsidian 笔记链接的用户。对于加密 PDF，便签功能可能失效，但高亮和绘图仍可正常保存。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


