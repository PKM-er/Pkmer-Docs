---
uid: 1796981854086000
title: "Obsidian 插件：GutenPress"
tags: ["发布工具", "第三方工具集成", "编程与脚本", "obsidian插件"]
description: "通过一个透明对话框使用 pandoc 导出笔记，对话框会展示所有参数、确切命令以及实时日志；Wiki 链接、嵌入和注释由可编辑的 Lua 过滤器处理。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GutenPress

> [!Note] 插件名片
> - 插件名称：GutenPress
> - 插件作者：Jan
> - 插件说明：通过一个透明对话框使用 pandoc 导出笔记，对话框会展示所有参数、确切命令以及实时日志；Wiki 链接、嵌入和注释由可编辑的 Lua 过滤器处理。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '编程与脚本', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/sirlaughalot90/obsidian-gutenpress)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gutenpress)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/sirlaughalot90/obsidian-gutenpress/master/README.md)



## 概述

GutenPress 是一款基于 Pandoc 的笔记导出工具，核心解决 Obsidian 笔记转换为 PDF、Word 或 LaTeX 等格式时的“黑盒”问题。它通过透明对话框展示所有参数来源、精确的 Pandoc 命令及实时日志，让用户完全掌控导出过程。内置的可编辑 Lua 过滤器能自动处理双链、嵌入文件和注释等 Obsidian 特有语法，确保最终文档格式正确且易于调试。

典型场景包括学术写作与日常归档。例如，撰写论文时，你可以直接在对话框中配置参考文献样式（CSL）和章节编号，并通过“保存到笔记”功能将设置写入 frontmatter，确保后续导出格式一致；或者在导出前检查缺失的引用文件或 PDF 引擎，避免生成失败。若需调整特定图片宽度或移除注释，也可在日志中查看过滤器的具体修改记录，方便排查问题。

相比其他导出插件，GutenPress 的最大特色是“可见性”与“可编辑性”。命令预览框不仅实时更新，还允许手动粘贴或修改 Pandoc 命令行，甚至支持保存自定义命令到笔记中。此外，它对 Obsidian 语法的处理非常细致，如将高亮转换为标准标记、解析图片路径等，且 Lua 过滤器文件保存在插件目录中，用户可直接阅读和修改规则，无需重新编译插件。

使用前需注意，该插件仅支持桌面端（macOS, Windows, Linux），移动端不可用。你需要自行安装 Pandoc 3.1+ 及 PDF 引擎（如 TeX Live）。它不适合需要完全自动化、无交互批量导出的场景，因为每次导出都需经过对话框确认。此外，虽然插件本身不联网，但外部工具如 Tectonic 首次使用可能会下载 LaTeX 包，请留意网络环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


