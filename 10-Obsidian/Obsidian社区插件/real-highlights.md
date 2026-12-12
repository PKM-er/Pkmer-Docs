---
uid: 1796981880611000
title: "Obsidian 插件：Real Highlights"
tags: ["样式与美化", "界面优化", "文字处理", "obsidian插件"]
description: "将 ==高亮== 渲染成逼真的荧光笔笔触，边缘自然有机，笔尖带斜角，并带有墨水纹理。支持自定义高亮颜色。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Real Highlights

> [!Note] 插件名片
> - 插件名称：Real Highlights
> - 插件作者：danielgottbehuet
> - 插件说明：将 ==高亮== 渲染成逼真的荧光笔笔触，边缘自然有机，笔尖带斜角，并带有墨水纹理。支持自定义高亮颜色。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/danielgottbehuet/obsidian-real-highlights)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?real-highlights)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/danielgottbehuet/obsidian-real-highlights/master/README.md)



## 概述

Real Highlights 旨在解决 Obsidian 原生高亮过于生硬、缺乏视觉层次感的问题。它通过程序化生成技术，将普通的 `==高亮==` 文本转化为具有真实感的荧光笔笔触。这些笔触拥有不规则的有机边缘、斜切的笔尖效果以及细腻的墨水纹理，甚至在落笔处会有自然的墨水堆积感，让笔记看起来更像是经过手工标记，而非简单的背景色块。

在典型的使用场景中，如果你正在整理读书笔记或制作知识卡片，Real Highlights 能显著提升重点内容的视觉吸引力。例如，当你在阅读模式下浏览长篇文档时，原本平淡的黄色高亮会变成带有笔锋变化的彩色标记，既醒目又不刺眼；或者在 Live Preview 模式下编辑时，你可以看到高亮随着文字换行自动适配每一行，即使调整窗口大小，笔触也会实时重绘以保持美观。

相比其他仅改变背景色的插件，Real Highlights 的核心特色在于其“确定性随机”机制。每一处高亮都根据文本内容生成独一无二的笔触，但再次打开笔记时，同一处高亮的外观始终保持一致，无需存储额外图片。此外，它完美支持 Obsidian 原生的彩色高亮语法（如 `==🔵text==`），并提供了经典、淡彩、干性马克笔等五种预设风格，允许用户精细调节透明度、笔触高度和边缘粗糙度，以匹配个人审美。

需要注意的是，该插件主要优化阅读视图和 Live Preview 的显示效果，源代码模式下的显示不会改变。它依赖于 Obsidian 编辑器内部的高亮标记机制，若未来 Obsidian 更新导致机制变更，插件可能需要等待更新才能正常工作。此外，移动端尚未进行测试，且行内代码块在彩色高亮下会保留自身背景，可能影响视觉统一性。如果你追求极致的极简主义或仅需要快速标记而不关心视觉效果，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


