---
uid: 1796981843421001
title: "Obsidian 插件：Accessibility Enhancer"
tags: ["界面优化", "快捷键", "效率工具", "obsidian插件"]
description: "在运行时为 Obsidian 界面“打补丁”，使其符合 WCAG 2.1 AA 无障碍标准：支持键盘操作、ARIA 角色/名称/状态、可见焦点、减少动态效果，以及实时区域播报。由社区维护。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Accessibility Enhancer

> [!Note] 插件名片
> - 插件名称：Accessibility Enhancer
> - 插件作者：Joshua Hori
> - 插件说明：在运行时为 Obsidian 界面“打补丁”，使其符合 WCAG 2.1 AA 无障碍标准：支持键盘操作、ARIA 角色/名称/状态、可见焦点、减少动态效果，以及实时区域播报。由社区维护。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '快捷键', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/knobedev/obsidian-a11y)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?accessibility-enhancer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/knobedev/obsidian-a11y/master/README.md)



## 概述

Accessibility Enhancer 旨在解决 Obsidian 界面缺乏无障碍支持的问题，通过运行时动态修补 DOM，为应用界面注入 WCAG 2.1 AA 标准的无障碍特性。它为核心 UI 元素添加 ARIA 角色、名称和状态，恢复被全局样式移除的可见焦点指示器，并支持键盘操作、减少动态效果以及通过实时区域向屏幕阅读器播报通知和光标行号，从而让依赖辅助技术的用户也能顺畅使用。

典型使用场景包括：屏幕阅读器用户希望准确获知侧边栏展开状态、标签页切换及弹窗打开等界面变化，而非仅听到模糊的“按钮”提示；键盘操作者希望在无鼠标环境下，通过方向键和回车键流畅导航文件树、设置选项及命令面板，无需依赖鼠标点击。

相比同类插件，其核心特色在于“运行时动态适配”与“智能退让”。它无需等待官方上游更新，直接在现有界面打补丁；同时具备版本感知能力，当 Obsidian 核心版本（如 1.13.0+）原生支持某些无障碍功能时，插件会自动禁用对应的模拟层，避免双重播报或冲突，确保体验始终最优。

使用前需注意，该插件主要服务于视觉障碍或键盘依赖用户，若你完全依赖鼠标操作且无屏幕阅读器需求，安装后可能感知不到明显变化。此外，由于它深度修改 DOM 结构，若你正在开发依赖特定 DOM 类名或结构的自定义插件，可能会产生兼容性问题，建议先测试再启用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


