---
uid: 1796981879727000
title: "Obsidian 插件：Python-Editor-Viewer"
tags: ["编程与脚本", "编辑工具", "文字处理", "obsidian插件"]
description: "查看和编辑 Python 文件（.py），支持语法高亮。不会执行代码。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Python-Editor-Viewer

> [!Note] 插件名片
> - 插件名称：Python-Editor-Viewer
> - 插件作者：valerian-arch
> - 插件说明：查看和编辑 Python 文件（.py），支持语法高亮。不会执行代码。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编程与脚本', '编辑工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/valerian-arch/Obsidian-Python-Editor-Viewer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?python-editor-viewer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/valerian-arch/Obsidian-Python-Editor-Viewer/master/README.md)



## 概述

Python-Editor-Viewer 专为解决 Obsidian 无法直接编辑 Python 文件而设计，核心功能是提供具备语法高亮、行号显示及括号匹配的专用编辑器。它允许你在笔记库中直接打开和修改 `.py` 文件，所有更改会自动保存回原文件。该插件严格遵循“只读不执行”原则，仅处理文本内容，绝不会运行任何 Python 代码，确保你的代码环境安全且隔离。

典型使用场景包括在 Obsidian 中直接维护小型脚本或配置代码，无需切换至外部 IDE。例如，你可以从命令面板快速新建一个 `Untitled.py` 文件，利用 Tab 键进行标准缩进，并通过 `Ctrl/Cmd+F` 进行查找替换。此外，如果你需要查看类型提示，可以在设置中启用 `.pyi` 文件支持，直接在库内浏览接口定义，实现文档与代码的无缝衔接。

相比其他仅能查看代码的插件，其特色在于完全融入 Obsidian 的视觉体系，语法颜色自动跟随当前主题，与笔记中的代码块保持一致。它基于 CodeMirror 6 构建，支持撤销重做和长行换行设置，且所有操作均在本地完成，无任何网络请求，隐私安全性极高。对于追求轻量级代码编辑体验的用户，这种无需依赖重型开发工具的集成方式非常友好。

需要注意的是，该插件目前处于早期发布阶段（0.2.0），仅在桌面端经过测试，移动端尚未验证，因此不适合依赖手机编辑代码的用户。此外，它不具备代码执行、调试或智能补全等高级功能，如果你需要完整的开发工作流，仍建议使用专业 IDE。此插件更适合将 Obsidian 作为个人知识库兼轻量代码管理工具的用户，而非作为主要编程环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


