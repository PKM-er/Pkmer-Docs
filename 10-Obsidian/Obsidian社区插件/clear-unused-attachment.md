---
uid: 1796981847094001
title: "Obsidian 插件：Clear Unused Attachment"
tags: ["文件管理", "图片与PDF", "效率工具", "obsidian插件"]
description: "清理 Markdown 笔记中不再使用的图片，以节省空间。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Clear Unused Attachment

> [!Note] 插件名片
> - 插件名称：Clear Unused Attachment
> - 插件作者：豌豆射手
> - 插件说明：清理 Markdown 笔记中不再使用的图片，以节省空间。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '图片与PDF', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/superbaseballman/clear-unused-attachment-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?clear-unused-attachment)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/superbaseballman/clear-unused-attachment-obsidian/master/README.md)



## 概述

Clear Unused Attachment 插件旨在解决 Obsidian 库中因笔记迭代而遗留的冗余文件问题。它通过扫描 Markdown 笔记、Canvas 文件及 frontmatter 中的引用，自动识别未被任何文档引用的附件。核心功能包括“清除未使用图片”和“清除未使用附件”两种模式，用户可在删除前通过弹窗逐一审查并勾选确认，确保只移除真正无用的文件，从而有效释放存储空间并维持库的整洁。

典型使用场景包括定期清理长期未引用的素材，或在新建笔记时替换旧图后清理残留文件。例如，当你用新的截图替换了旧图，插件能精准识别出不再被引用的旧图；若你积累了大量 PDF 附件，也可通过自定义扫描类型，清理那些从未在笔记中链接过的文档，避免库中堆积无用文件。

相比同类插件，该工具提供了更灵活的排除机制与诊断能力。支持通过 Glob 模式配置排除路径，并允许对特定文件设置“永久忽略”，避免其反复出现在清理列表中。此外，它具备“检测失效的行内链接”功能，能发现指向不存在文件的本地链接，并支持点击定位到源笔记的具体行列，帮助修复断链。

使用前需注意，删除操作遵循 Obsidian 全局的“删除的文件”设置，可能进入回收站或永久删除，建议提前确认备份。该插件主要面向希望精简库体积的用户，若你的笔记结构复杂且引用关系难以梳理，或需要自动化批量删除而非人工确认，则可能不适合。此外，它仅处理本地文件引用，不涉及云端同步或外部链接的有效性检查。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


