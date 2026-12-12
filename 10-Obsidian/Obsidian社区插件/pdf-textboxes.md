---
uid: 1796981877122000
title: "Obsidian 插件：PDF Text Boxes"
tags: ["图片与PDF", "文字处理", "编辑工具", "obsidian插件"]
description: "在内置查看器中，你可以直接在 PDF 上输入笔记。这些笔记会以真实、可搜索的文本形式保存在 PDF 中，并且随时可以编辑。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF Text Boxes

> [!Note] 插件名片
> - 插件名称：PDF Text Boxes
> - 插件作者：Consti
> - 插件说明：在内置查看器中，你可以直接在 PDF 上输入笔记。这些笔记会以真实、可搜索的文本形式保存在 PDF 中，并且随时可以编辑。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '文字处理', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/curryonsti/obsidian-pdf-textboxes)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-textboxes)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/curryonsti/obsidian-pdf-textboxes/master/README.md)



## 概述

PDF Text Boxes 允许你在 Obsidian 内置的 PDF 阅读器中直接输入笔记，并将这些内容作为真实、可搜索的文本写入 PDF 文件本身。这意味着任何支持 PDF 阅读的软件或 AI 工具都能识别你的批注，而不仅仅是图像覆盖。你可以在页面上点击放置文本框，自由拖动位置、调整大小，并修改字体颜色、背景色以及上标下标格式，所有操作均支持撤销与重做。

典型场景包括阅读学术论文时，直接在关键段落旁添加理解性注释，或是在法律合同中标记重要条款。例如，你可以用红色高亮显示风险点，并输入上标引用来源；或者在数学教材中插入希腊字母和公式符号。由于笔记是 PDF 的一部分，即使关闭 Obsidian，这些文字依然清晰可见且可被其他工具提取，非常适合需要长期归档或跨平台共享文档的用户。

相比其他仅生成独立注释文件的插件，其核心特色在于“原生融合”与“安全回滚”。它不依赖外部数据库，而是将笔记直接嵌入 PDF，确保文件自包含。同时，插件会自动保留 PDF 的原始未修改副本，若需清理所有批注，可一键恢复至初始状态。此外，它完全离线运行，无网络访问、无遥测数据，隐私安全性极高，且兼容德语等带变音符号的语言及数学符号面板。

使用前需注意，该插件仅限桌面端（macOS、Windows、Linux）使用，移动端无法编辑但可正常查看。它不支持数字签名或加密的 PDF，因为重写会破坏签名或无法解密。另外，由于它基于 Obsidian 未公开的内部接口构建，未来版本更新可能导致插件暂时失效，但你的笔记和原始文件数据始终独立保存，不会丢失。如果你需要在手机上实时编辑批注，或处理受密码保护的机密文件，此插件并不适合。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


