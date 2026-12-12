---
uid: 1796981851843008
title: "Obsidian 插件：Export as Markdown"
tags: ["文件管理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "使用 obsidian-export 命令行工具，将笔记导出为纯 Markdown 格式。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Export as Markdown

> [!Note] 插件名片
> - 插件名称：Export as Markdown
> - 插件作者：Frank Chen
> - 插件说明：使用 obsidian-export 命令行工具，将笔记导出为纯 Markdown 格式。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文件管理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/frankcrc/obsidian-export-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?export-as-markdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/frankcrc/obsidian-export-plugin/master/README.md)



## 概述

Export as Markdown 插件旨在解决 Obsidian 笔记因引用样式语法导致直接分享 Markdown 源文件时格式混乱的问题。它通过调用本地安装的 obsidian-export 命令行工具，将笔记转换为标准纯 Markdown 文件。该插件本身不包含转换引擎，而是作为图形化界面封装，让用户无需记忆复杂的 CLI 参数，即可在 Obsidian 内部一键完成从笔记到通用 Markdown 的导出流程。

典型场景包括将带有复杂引用和嵌入链接的笔记分享给不使用 Obsidian 的同事，或为博客文章准备干净的 Markdown 源码。例如，你可以仅导出当前正在编辑的单篇笔记，保留其内部链接结构；或者选择导出整个文件夹，将多个相关笔记扁平化到指定目录，方便批量处理或同步到其他写作平台。

相比其他导出插件，该工具的核心特色在于对 obsidian-export 的完整功能映射。它支持在导出前预览即将执行的命令和实时日志，允许随时取消操作。此外，它具备智能覆盖确认机制，当目标目录非空时，会列出预期被覆盖的文件供用户确认，避免误删重要数据。插件还支持自定义 Git 忽略规则、Frontmatter 策略及换行符转换等高级选项，满足精细化导出需求。

使用前必须手动安装 obsidian-export 可执行文件并配置路径，插件不会自动下载依赖。它是纯桌面端插件，不支持移动端。请注意，导出目标目录不能设为库根目录，否则 Obsidian 会索引导出文件，导致后续全库导出时产生循环引用。若你仅需简单的 PDF 打印或不需要处理引用语法，此插件可能显得冗余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


