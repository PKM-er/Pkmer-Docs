---
uid: 1796981851038000
title: "Obsidian 插件：Duo Optimize"
tags: ["移动端优化", "界面优化", "效率工具", "obsidian插件"]
description: "针对 iPhone Duo 等折叠屏手机上的 Obsidian 移动端进行修复：为侧边栏滑动添加点击保护，防止手机/平板模式混淆的布局守卫，可隐藏标签栏并支持浮动按钮，以及按设备独立设置。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Duo Optimize

> [!Note] 插件名片
> - 插件名称：Duo Optimize
> - 插件作者：GINJILISM
> - 插件说明：针对 iPhone Duo 等折叠屏手机上的 Obsidian 移动端进行修复：为侧边栏滑动添加点击保护，防止手机/平板模式混淆的布局守卫，可隐藏标签栏并支持浮动按钮，以及按设备独立设置。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['移动端优化', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ginjilism/duo-optimize)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?duo-optimize)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ginjilism/duo-optimize/master/README.md)



## 概述

Duo Optimize 专为折叠屏手机上的 Obsidian Mobile 优化，核心功能是解决折叠设备特有的交互与布局痛点。它通过限制侧边栏滑动的触发阈值，防止误触导致界面抖动；同时提供布局守卫，自动修复因开合设备导致的手机/平板模式混淆，确保界面状态正确。此外，它还支持隐藏顶部标签栏并显示悬浮按钮，以及提供独立的 UI 和字体缩放控制，让折叠屏的使用体验更接近桌面端或平板端。

典型使用场景包括在 iPhone Duo 或 Galaxy Fold 上阅读长文时，隐藏顶部标签栏以获得更干净的阅读视野，同时通过悬浮按钮快速切换侧边栏；或者在展开状态下，利用“宽笔记”功能让编辑器利用全屏宽度但保留原有边距，提升阅读舒适度。当从折叠态切换到展开态时，布局守卫会自动检测并修复可能出现的样式错乱，无需用户手动重启应用。

相比其他通用移动端插件，Duo Optimize 的最大特色在于其针对折叠屏物理特性的深度适配。例如，它的显示缩放功能可以独立调整 UI 大小和字体大小，且会在画布类视图（如 Excalidraw）中自动暂停缩放以避免坐标错乱。所有设置均存储在设备本地，不会同步到电脑或其他设备，确保不同设备的个性化配置互不干扰。

需要注意的是，该插件主要基于 iPhone Duo 开发，虽兼容安卓折叠屏，但布局守卫无法重建 Obsidian 启动时的底层结构，极端情况下仍需重启应用。此外，触摸保护仅针对单指手势，多指触控和手写笔输入不受影响。如果你使用的是非折叠屏手机，或不需要精细的 UI 缩放控制，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


