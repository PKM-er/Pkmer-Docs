---
uid: 1796981847374009
title: "Obsidian 插件：Code Studio"
tags: ["编辑工具", "编程与脚本", "数据处理", "obsidian插件"]
description: "在真正的 CodeMirror 编辑器里改代码文件——支持语法高亮、HTML/JSON/CSV 实时预览、大纲视图、运行输出——还能读取保存的网页（.webarchive/.mhtml/.mht/.enex），包括笔记里嵌入的网页。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Code Studio

> [!Note] 插件名片
> - 插件名称：Code Studio
> - 插件作者：ChuanfuChen
> - 插件说明：在真正的 CodeMirror 编辑器里改代码文件——支持语法高亮、HTML/JSON/CSV 实时预览、大纲视图、运行输出——还能读取保存的网页（.webarchive/.mhtml/.mht/.enex），包括笔记里嵌入的网页。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['编辑工具', '编程与脚本', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chuanfuchen/obsidian-code-studio)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?code-studio)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chuanfuchen/obsidian-code-studio/master/README.md)



## 概述

Code Studio 将 Obsidian 中的代码文件从“未知附件”转变为可交互的一等公民。它内置真实的 CodeMirror 编辑器，支持 30 多种语言的语法高亮、代码折叠及自动保存。除了编辑，它还能在侧边栏实时预览 HTML、JSON和 CSV 内容，并允许你在应用内直接运行脚本，查看标准输出与错误信息，无需切换到外部 IDE。

想象你正在整理一份 Python 实验脚本，只需点击文件即可在 Obsidian 内查看高亮代码，修改后按快捷键运行，直接在输出面板看到结果。或者，当你需要回顾几年前保存的网页时，插件能完美解析 .webarchive 或 .mhtml 文件，将图片、样式和字体完整还原，让你离线也能看到当年的页面原貌。

相比其他代码查看插件，Code Studio 的最大特色是“闭环体验”与“原生融合”。它利用 Obsidian 的主题变量，确保代码颜色随你的明暗主题自动适配，无需额外配置。此外，它支持在笔记中通过嵌入语法直接展示代码片段，既保留了笔记的编辑焦点，又提供了带行号和复制功能的只读视图，解决了嵌套编辑器带来的焦点冲突问题。

需要注意的是，运行脚本功能仅限桌面端，且执行前需确认命令，不支持管道符等 Shell 高级语法。该插件完全离线运行，无网络请求，适合注重隐私的用户。但它不适合需要复杂调试、多文件项目管理或依赖特定虚拟环境自动检测的重度开发场景，这些需求仍建议交由专业 IDE 处理。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


