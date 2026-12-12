---
uid: 1796981880450000
title: "Obsidian 插件：Readest Template Sync"
tags: ["模板与链接处理", "第三方工具集成", "数据处理", "obsidian插件"]
description: "使用你的 Readest Nunjucks 自定义模板，安全且非破坏性地同步本地 Readest 批注。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Readest Template Sync

> [!Note] 插件名片
> - 插件名称：Readest Template Sync
> - 插件作者：guiaccioli
> - 插件说明：使用你的 Readest Nunjucks 自定义模板，安全且非破坏性地同步本地 Readest 批注。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '第三方工具集成', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/guilherme-silva-accioli/obsidian-readest-template-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?readest-template-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/guilherme-silva-accioli/obsidian-readest-template-sync/master/README.md)



## 概述

Readest Template Sync 解决了 Readest 笔记导出格式固定的痛点，允许用户直接调用 Readest 中自定义的 Nunjucks 模板，将书籍和 PDF 的高亮、笔记同步至 Obsidian。它不再依赖 Readest 内置的固定格式推送，而是读取本地配置文件中的自定义模板，确保导入 Obsidian 的 Markdown 笔记完全符合你预设的排版风格，实现了从阅读软件到知识库的无缝格式迁移。

想象你是一位重度阅读者，习惯用特定的 Callout 样式和日期过滤器整理笔记。以往每次新增高亮，要么手动导出再复制，要么忍受内置格式无法自定义。现在，你可以直接点击同步，插件会自动应用你在 Readest 中精心设计的模板。无论是批量同步所有藏书，还是通过模糊搜索仅同步单本 PDF，笔记都会以你期望的结构生成，无需手动调整格式。

相比其他同步插件，其核心优势在于“非破坏性”更新机制。插件通过 YAML 元数据追踪书籍，仅更新特定标记之间的内容，完美保留你在笔记中手动添加的个人批注和元数据编辑。此外，它支持 Readest 特有的深度链接和多行引用语法，并能可选地同步书籍封面图片到本地库，确保笔记中的封面引用在 Obsidian 属性视图中正常显示，细节处理更为周全。

需要注意的是，该插件仅支持桌面端，且完全离线运行，不发送任何网络请求。它只读取 Readest 本地数据，不会修改源文件。如果你主要使用移动端，或者需要双向同步（即从 Obsidian 修改后回写 Readest），此插件并不适用。它专注于单向的、基于模板的本地数据导入，适合追求笔记格式高度可控且重视数据隐私的桌面用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


