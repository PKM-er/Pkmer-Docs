---
uid: 1796981885621009
title: "Obsidian 插件：Simple Color Swatch"
tags: ["样式与美化", "界面优化", "效率工具", "obsidian插件"]
description: "在 CSS 颜色代码旁边显示色块，就像 VS Code 那样。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Simple Color Swatch

> [!Note] 插件名片
> - 插件名称：Simple Color Swatch
> - 插件作者：Renan Santos
> - 插件说明：在 CSS 颜色代码旁边显示色块，就像 VS Code 那样。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/renansantos7/obsidian-simple-color-swatch)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?simple-color-swatch)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/renansantos7/obsidian-simple-color-swatch/master/README.md)



## 概述

Simple Color Swatch 旨在解决在 Obsidian 中查看 CSS 颜色代码时缺乏直观视觉反馈的问题。它借鉴了 VS Code 的配色装饰功能，在编辑器内为识别到的颜色值自动添加一个小色块。该插件支持广泛的颜色格式，包括各种长度的十六进制代码（如 `#RGB` 至 `#RRGGBBAA`）以及多种 CSS 颜色函数（如 `rgb()`、`hsl()`、`oklch()` 等）。它不会修改你的笔记文件，仅在界面层进行渲染，确保数据安全。

典型使用场景包括前端开发或 UI 设计笔记整理。例如，当你在代码块中编写 `color: #ff0000` 时，旁边会立即出现红色小方块，无需手动复制代码去浏览器测试即可确认颜色效果。另一个场景是在纯文本中引用颜色，只要使用反斜杠转义（如 `\#ff0000`）或直接在代码块中书写，插件都能准确识别并显示色样，极大提升了阅读和编写样式代码时的效率。

相比其他同类插件，Simple Color Swatch 的核心特色在于其精细的上下文识别能力。它严格区分 Live Preview 和 Reading Mode，并允许用户通过设置面板独立控制这两种模式下的开关，以及分别启用十六进制颜色和 CSS 函数的显示。此外，插件利用浏览器原生 CSS 解析器验证颜色有效性，无效值会被自动忽略，避免了误判。这种基于 DOM 装饰而非文件修改的实现方式，保证了插件的轻量与无副作用。

需要注意的是，该插件不识别命名颜色（如 `red`），仅支持代码格式。在 Live Preview 模式下，未转义的十六进制值若可能被识别为 Obsidian 标签，则不会显示色块，这是为了防止与标签功能冲突。因此，如果你主要依赖命名颜色，或者需要插件自动修改笔记内容以嵌入图片色块，此插件并不适合你的需求。它仅适用于需要快速视觉确认颜色代码的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


