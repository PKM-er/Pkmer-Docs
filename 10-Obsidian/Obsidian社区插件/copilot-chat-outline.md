---
uid: 1796981848199000
title: "Obsidian 插件：Copilot Chat Outline"
tags: ["界面优化", "导航与状态栏", "效率工具", "obsidian插件"]
description: "在 Copilot 聊天面板中添加一个只读的对话大纲侧边栏。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Copilot Chat Outline

> [!Note] 插件名片
> - 插件名称：Copilot Chat Outline
> - 插件作者：谭俊
> - 插件说明：在 Copilot 聊天面板中添加一个只读的对话大纲侧边栏。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tj-bit58/copilot-chat-outline)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?copilot-chat-outline)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tj-bit58/copilot-chat-outline/master/README.md)



## 概述

Copilot Chat Outline 为 Obsidian 的 Copilot 聊天面板提供了一个只读的对话目录侧栏。它通过右侧边缘把手展开，列出所有用户消息，点击即可平滑跳转至对应位置，并在滚动时自动高亮当前消息。该插件不修改 Copilot 的任何文件或内部 API，仅作为视觉辅助工具存在，旨在帮助用户在长对话中快速定位历史内容，提升阅读效率。

典型使用场景包括回顾长篇技术讨论或复杂项目规划。例如，当 Copilot 生成了数千字的代码重构方案时，你可以直接点击目录中的关键问题条目，瞬间跳转至该段落，而无需手动滚动屏幕。另一个场景是多人协作记录，通过高亮功能，你能清晰知道当前阅读进度位于哪条消息附近，避免在密集的文字流中迷失方向。

相比其他可能侵入性较强的插件，Copilot Chat Outline 的核心特色在于其非侵入性与高度可定制性。它支持多窗口（popout）模式，主窗口和弹出窗口中的聊天都能被自动监控。此外，它提供了精细的视觉控制，包括可调节的面板宽度、可切换的磨砂玻璃背景及其强度，以及默认展开状态等设置，让用户能根据个人喜好调整界面风格，同时保持对 Copilot 核心功能的零干扰。

需要注意的是，该插件依赖 Copilot 4.x 版本的特定 DOM 结构，若 Copilot 大版本更新导致底层结构变化，插件可能需要更新才能正常工作。它仅针对 Copilot 聊天面板设计，不适用于其他笔记插件或原生 Obsidian 视图。如果你只需要简单的消息列表而不需要视觉增强或多窗口支持，或者你使用的 Copilot 版本过旧，则可能无需安装此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


