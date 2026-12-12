---
uid: 1796981890408001
title: "Obsidian 插件：Toggle fullscreen"
tags: ["界面优化", "效率工具", "自定义命令", "obsidian插件"]
description: "以全屏专注模式查看单个文档。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Toggle fullscreen

> [!Note] 插件名片
> - 插件名称：Toggle fullscreen
> - 插件作者：Serge Kudashev
> - 插件说明：以全屏专注模式查看单个文档。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '效率工具', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kudashevs/obsidian-toggle-fullscreen)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?toggle-fullscreen)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kudashevs/obsidian-toggle-fullscreen/master/README.md)



## 概述

Toggle fullscreen 插件旨在解决 Obsidian 默认界面中侧边栏、标签页等元素分散注意力的问题，其核心功能是提供一键进入全屏专注模式的能力。通过执行“Toggle fullscreen”命令或绑定快捷键，你可以将当前打开的单篇文档放大至占据整个窗口，从而隐藏所有干扰元素。再次触发该命令即可退出全屏，并自动恢复你之前保存的布局状态，无需手动重新调整窗口大小或重新排列面板，极大地简化了专注阅读与写作后的回归流程。

在实际写作或深度阅读场景中，该插件非常实用。例如，当你撰写长篇论文或进行沉浸式阅读时，可以一键进入全屏模式，让视野完全聚焦于文字本身，减少视觉噪音。另一种常见情况是，在通过快捷键快速切换全屏与非全屏状态之间，你可以随时在“沉浸模式”和“常规编辑模式”间无缝切换，既保证了专注时的纯净视野，又保留了随时查看其他笔记或插件面板的灵活性。

相比其他类似的全屏插件，Toggle fullscreen 在交互细节上做了针对性优化，特别是针对 Vim 用户的使用习惯。它引入了独特的 Esc 键行为：快速按下 Esc 键可以直接将焦点返回编辑器，以兼容内置的 Vim 键位绑定；而长按 Esc 键约 1.5 秒则用于退出全屏模式。这种设计避免了在全屏状态下误触退出，同时也为习惯使用 Vim 键位的用户提供了更流畅的操作体验，减少了切换焦点时的摩擦。

需要注意的是，上述基于 Esc 键的特定交互行为在弹出式窗口（Popup windows）中并不生效，如果你主要依赖弹出窗口进行操作，这一特性可能无法按预期工作。此外，该插件专注于单文档的全屏显示，如果你需要同时全屏显示多个文档、分屏对比或进行复杂的窗口布局管理，它可能无法满足需求。它更适合追求单一文档极致专注体验的用户，而非需要多窗口协同工作的复杂工作流。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


