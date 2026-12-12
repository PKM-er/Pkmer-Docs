---
uid: 1796981844502000
title: "Obsidian 插件：ARC Hover Sidebar"
tags: ["界面优化", "导航与状态栏", "效率工具", "obsidian插件"]
description: "类似 ARC 浏览器的侧边栏：把鼠标移到窗口左边缘，侧边栏就会滑出来；滑过它的右边缘，它又会缩回去。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ARC Hover Sidebar

> [!Note] 插件名片
> - 插件名称：ARC Hover Sidebar
> - 插件作者：suoyuanxi
> - 插件说明：类似 ARC 浏览器的侧边栏：把鼠标移到窗口左边缘，侧边栏就会滑出来；滑过它的右边缘，它又会缩回去。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['界面优化', '导航与状态栏', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/goodends/arc-hover-sidebar)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?arc-hover-sidebar)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/goodends/arc-hover-sidebar/master/README.md)



## 概述

ARC Hover Sidebar 为 Obsidian 带来了类似 ARC 浏览器的侧边栏交互体验。其核心功能是让侧边栏响应鼠标位置自动滑出或收回：当鼠标扫过窗口左边缘时，侧边栏平滑展开；当鼠标划出侧边栏右边缘时，它自动隐藏。这种设计旨在减少点击操作，通过纯粹的几何位置触发，无需速度检测，让导航过程更加流畅且符合直觉。

典型的使用场景包括快速查阅笔记列表或切换工作区。例如，当你正在撰写长文，需要临时查看某个标签页或文件树时，只需将鼠标向左轻扫至窗口边缘，侧边栏即刻出现，无需寻找按钮；查阅完毕后，将鼠标向右划出侧边栏区域，它便自动收起，视线立刻回到正文。这种“扫入扫出”的操作极大地提升了多任务处理时的效率。

相比其他侧边栏插件，该插件直接调用 Obsidian 原生的展开与折叠 API，而非通过 CSS 伪造视觉效果。这意味着侧边栏的宽度、颜色和内容布局与你手动打开时完全一致，完美适配当前主题。此外，它还能同步控制左侧图标栏（Ribbon）的显隐，保持界面整洁。由于不修改主题文件，仅通过覆盖单个 CSS 变量实现图标栏联动，因此对现有主题样式零侵入，兼容性更好。

使用前需注意，该插件仅支持桌面端（Windows/macOS/Linux），移动端不可用。触发机制基于鼠标位置，若你经常需要在窗口最左侧点击图标，可能会误触侧边栏，此时建议在设置中减小触发区域宽度。此外，如果你习惯通过键盘快捷键固定侧边栏并长期保持开启状态，该插件的自动隐藏逻辑可能会造成干扰，因此更适合偏好动态、轻量交互的用户，而非需要静态固定侧边栏的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


