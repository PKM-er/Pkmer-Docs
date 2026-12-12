---
uid: 1796981878846000
title: "Obsidian 插件：Position Memory"
tags: ["效率工具", "导航与状态栏", "界面优化", "obsidian插件"]
description: "记住每篇笔记的上次阅读位置，再次打开时自动恢复。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Position Memory

> [!Note] 插件名片
> - 插件名称：Position Memory
> - 插件作者：OlderTemplar
> - 插件说明：记住每篇笔记的上次阅读位置，再次打开时自动恢复。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '导航与状态栏', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/oldertemplar/obsidian-position-memory)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?position-memory)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/oldertemplar/obsidian-position-memory/master/README.md)



## 概述

Position Memory 旨在解决 Obsidian 中重新打开笔记时总是从头开始阅读的痛点。它通过记录每篇笔记的“分数源行”位置，而非像素偏移，确保你在源码模式、实时预览或阅读模式下，无论窗口大小、字体或设备如何变化，都能精准回到上次阅读的位置。这种基于文本相对位置的机制，让阅读体验在不同视图间无缝衔接，无需手动滚动寻找进度。

想象你正在阅读一篇长文，中途需要查阅另一篇笔记或处理其他事务。当你再次通过文件浏览器、快速切换器或链接打开原笔记时，Position Memory 会自动将你带回上次停下的地方。即使你关闭了标签页、切换了视图模式，甚至重启了 Obsidian，位置信息依然有效。它还会智能处理多窗格显示同一笔记的情况，以你最后交互的窗格为准，避免未滚动的窗格覆盖有效进度。

相比同类插件，Position Memory 的核心优势在于其鲁棒性。它不仅能抵抗程序性滚动干扰，只记录真实的用户手势，还在笔记发生大量编辑后，通过匹配保存的行文本和最近的标题来修复位置，防止盲目跳转。此外，它尊重显式跳转，如 `[[note#heading]]` 链接、搜索匹配或悬停预览，不会覆盖用户主动发起的定位操作，确保工具辅助而非干扰阅读流程。

需要注意的是，该插件每篇笔记仅保存一个位置，所有窗格共享此记录，最后交互的窗格优先。如果笔记经过重度编辑，锚点修复可能失效并回退到顶部。记录存储在本地 `data.json` 中，除非同步 `.obsidian` 文件夹，否则不会跨设备同步。如果你需要为同一笔记在不同窗格或模式下保存多个独立阅读位置，或者依赖跨设备自动同步阅读进度，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


