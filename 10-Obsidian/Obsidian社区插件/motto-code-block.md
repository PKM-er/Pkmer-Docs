---
uid: 1796981868174000
title: "Obsidian 插件：Motto Code Block"
tags: ["样式与美化", "编程与脚本", "界面优化", "obsidian插件"]
description: "为代码块（codeblocks）和代码片段添加标题、行号及折叠功能。以终端风格布局展示 Shell 命令和 ANSI 输出。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Motto Code Block

> [!Note] 插件名片
> - 插件名称：Motto Code Block
> - 插件作者：bugen
> - 插件说明：为代码块（codeblocks）和代码片段添加标题、行号及折叠功能。以终端风格布局展示 Shell 命令和 ANSI 输出。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '编程与脚本', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bugen/obsidian-motto-code-block)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?motto-code-block)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bugen/obsidian-motto-code-block/master/README.md)



## 概述

Motto Code Block 旨在提升 Obsidian 中代码块与终端记录的视觉体验及交互效率。它通过增强围栏代码块，支持添加包含文件名、语言图标和自定义标题的头部，并自动显示行号。核心功能在于将 Shell 命令与其输出整合为类似真实终端的布局，支持 ANSI 颜色渲染，并允许用户折叠或展开冗长的输出内容，使笔记中的技术记录更加整洁且易于阅读。

典型场景包括记录服务器配置或调试过程。例如，当执行 `ls` 或 `mv` 等命令时，你可以将命令与对应的终端输出粘贴进笔记，插件会自动将其识别为命令块，支持折叠长输出以节省空间。另一个场景是展示带有特定颜色的日志信息，通过 `ansi` 代码块，你可以直接保留终端中的红、绿、蓝等颜色样式，无需额外截图即可在 Markdown 中还原终端视觉效果。

相比同类插件，其特色在于对“命令会话”的管理能力。你可以将多个连续的命令块及其输出组合成一个会话，通过统一菜单一键展开或折叠所有输出，或复制全部命令。此外，它支持多行命令识别，能自动处理 Shell 循环或 Here-doc 结构，并为每条命令提供独立的复制按钮。这种结构化的处理方式让复杂的终端操作记录在笔记中依然保持逻辑清晰，而非杂乱无章的文本堆砌。

需要注意的是，其“终端输出粘贴”功能目前仍标记为实验性，自动检测可能不够精准，粘贴后可能需要手动修正格式。如果你主要记录的是纯静态代码片段，或者不需要保留终端交互细节，该插件的部分高级功能可能显得冗余。此外，由于依赖特定的 Markdown 语法标记（如 `cmd`、`ansi`），在与其他插件或纯文本编辑器协作时，需确保格式兼容，否则可能无法正确渲染终端样式。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


