---
uid: 1796981844720000
title: "Obsidian 插件：Attachment Sweeper"
tags: ["文件管理", "效率工具", "obsidian插件"]
description: "找出那些没被任何笔记或画布引用的附件，看看它们占了多少空间，然后把你选中的那些移到回收站或归档文件夹。它还能合并重复文件，并且支持撤销。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Attachment Sweeper

> [!Note] 插件名片
> - 插件名称：Attachment Sweeper
> - 插件作者：Atlas Creative
> - 插件说明：找出那些没被任何笔记或画布引用的附件，看看它们占了多少空间，然后把你选中的那些移到回收站或归档文件夹。它还能合并重复文件，并且支持撤销。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-attachment-sweeper)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?attachment-sweeper)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-attachment-sweeper/master/README.md)



## 概述

Attachment Sweeper 旨在解决 Obsidian 仓库中附件文件“只增不减”导致的存储浪费问题。它通过深度扫描笔记、画布及插件生成的链接，精准识别出不再被任何笔记引用的孤立图片、PDF 或录音，并列出这些文件的详细路径与占用空间。核心功能在于提供可视化的清理界面，让用户在确认无误后，将选中的无用附件移至回收站或归档文件夹，从而释放宝贵的磁盘空间。

典型使用场景包括定期清理仓库冗余数据。例如，当你删除了一篇包含大量截图的旧笔记后，这些图片往往仍残留在附件文件夹中占用空间；或者你曾粘贴过一张临时图片，后来用文字描述替代了它，但原图并未删除。此外，如果你发现同一张图因多次粘贴而存在多个不同文件名的副本，该插件也能识别这些内容完全相同的重复文件，帮助你合并副本并统一所有引用链接，保持仓库整洁。

相比其他清理工具，Attachment Sweeper 的特色在于其极高的链接识别精度与安全性。它不仅识别标准的 Wikilink 和 Markdown 链接，还能解析 HTML 标签、Frontmatter 属性以及 Excalidraw 绘图中的嵌入文件。特别值得一提的是，它支持“干运行”报告，可在不移动任何文件的情况下生成一份未使用附件清单供你审阅。此外，针对重复文件合并功能提供了“撤销”选项，若合并后发现有插件依赖特定文件名导致链接失效，可一键恢复原状，极大降低了误操作风险。

使用前需注意，该插件仅针对附件文件，笔记、画布及 Excalidraw 文件本身不会被列为清理对象。若你依赖某些插件通过文件名动态生成链接，建议保持“保留笔记中提及的文件”选项开启，以免误删仍被隐性引用的文件。该插件不适合那些希望自动、无确认地批量删除所有孤立文件的用户，因为它强制要求用户手动选择并确认每一步操作，以确保数据安全的最高优先级。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


