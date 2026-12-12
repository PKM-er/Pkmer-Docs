---
uid: 1796981845684006
title: "Obsidian 插件：Better Windows Links"
tags: ["模板与链接处理", "文件管理", "效率工具", "obsidian插件"]
description: "直接从笔记中自动检测并打开本地 Windows 路径和 UNC 网络路径。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Better Windows Links

> [!Note] 插件名片
> - 插件名称：Better Windows Links
> - 插件作者：kenanbacak
> - 插件说明：直接从笔记中自动检测并打开本地 Windows 路径和 UNC 网络路径。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kenanbacak/obsidian-better-windows-links)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?better-windows-links)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kenanbacak/obsidian-better-windows-links/master/README.md)



## 概述

Better Windows Links 旨在解决 Obsidian 中无法直接打开本地 Windows 路径和 UNC 网络路径的问题。它会自动识别笔记中的 `C:\...` 本地路径及 `\\server\share\...` 网络路径，无需转换为 `file:///` 链接即可直接交互。核心功能是让路径在笔记中“活”起来，支持通过左键点击直接调用默认程序打开文件，或在资源管理器中定位文件夹，极大地简化了从笔记跳转到系统文件的流程。

想象一下，你在整理项目文档时，笔记里记录着服务器上的报表路径 `\\fileserver\shared\Q1-Report.pdf` 或本地配置脚本 `"C:\Program Files\App\config.ini"`。以往你需要手动复制路径并粘贴到资源管理器中，现在只需左键点击即可直接打开。即使路径包含空格或特殊字符，只要符合 Windows 资源管理器的“复制为路径”格式（如带引号或尖括号），插件都能准确识别并处理，让查找和调用文件变得像点击普通网页链接一样简单。

相比其他链接插件，它特别注重对 Windows 原生路径格式的兼容性，不仅支持纯文本路径，还能解析 Markdown 链接、尖括号包裹的路径以及带引号的含空格路径。在 Live Preview 和阅读视图中均能无缝工作，甚至能自动修复 CommonMark 渲染时丢失的 UNC 前导反斜杠。此外，它提供了丰富的右键菜单选项，如“在资源管理器中显示”和“复制路径”，并允许用户自定义是否隐藏路径外的引号和括号，提升阅读体验。

需要注意的是，该插件仅针对 Windows 桌面环境开发和测试，macOS 和 Linux 用户无法使用。如果你主要处理跨平台路径，或者笔记中大量包含内联代码块中的路径（这些会被刻意忽略），它可能不是最佳选择。此外，出于安全考虑，打开可执行文件或访问 UNC 网络共享时默认会弹出确认对话框，若你追求极致的无感操作，需手动调整设置以关闭这些安全提示。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


