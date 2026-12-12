---
uid: 1796981895302000
title: "Obsidian 插件：VS Code Workbench"
tags: ["第三方工具集成", "编程与脚本", "编辑工具", "obsidian插件"]
description: "在标签页中打开仓库的代码文件，使用真实的 VS Code 编辑器（code serve-web），底部抽屉里还集成了 VS Code 自带的终端。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：VS Code Workbench

> [!Note] 插件名片
> - 插件名称：VS Code Workbench
> - 插件作者：Dan
> - 插件说明：在标签页中打开仓库的代码文件，使用真实的 VS Code 编辑器（code serve-web），底部抽屉里还集成了 VS Code 自带的终端。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '编程与脚本', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/danrfletcher/obsidian-vscode-workbench)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vscode-workbench)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/danrfletcher/obsidian-vscode-workbench/master/README.md)



## 概述

VS Code Workbench 让 Obsidian 中的代码文件直接在真实的 VS Code 编辑器中打开，而非模拟界面。它通过本地运行 `code serve-web`，将完整的 VS Code 工作台嵌入 Obsidian 标签页，保留你已安装的扩展、设置和快捷键，同时底部抽屉提供 VS Code 原生终端，实现代码编辑与命令行操作的无缝集成。

典型场景如：在 Obsidian 笔记中编写 TypeScript 项目时，直接获得 IntelliSense 智能提示、诊断和格式化功能；或在 Markdown 笔记旁打开终端运行构建命令，无需切换窗口。例如，点击文件资源管理器中的 `Makefile` 或 `.env` 文件，即可在 Code 标签页中编辑，路径显示清晰，且支持从编辑器内链接跳转至新标签页。

相比其他插件，它并非 Monaco 仿制，而是真正调用官方 VS Code 服务，确保扩展和设置与桌面版一致且只读同步；终端抽屉可覆盖笔记、画布甚至 PDF 视图，且 Shell 在抽屉收起时仍保持运行。此外，它自动注册所有文件扩展，无需手动配置，并支持分屏、主题跟随 Obsidian 实时切换，关闭未保存文件时会明确提示保存或丢弃。

注意：仅限桌面端使用，需 Obsidian 1.13.0+ 及已安装 VS Code。它不适合需要频繁修改 VS Code 扩展或设置的用户，因为插件只读同步桌面配置，不会写回更改；也不适用于移动端或希望完全隔离 Obsidian 与 VS Code 环境的场景。首次使用需接受 VS Code 服务器许可，且仅绑定本地回环地址，安全性高但依赖本地 VS Code 实例。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


