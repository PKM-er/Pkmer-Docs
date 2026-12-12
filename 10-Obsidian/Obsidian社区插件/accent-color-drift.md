---
uid: 1796981843406008
title: "Obsidian 插件：Accent Color Drift"
tags: ["样式与美化", "界面优化", "obsidian插件"]
description: "随时间推移，通过自定义调色板平滑切换你的强调色。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Accent Color Drift

> [!Note] 插件名片
> - 插件名称：Accent Color Drift
> - 插件作者：RznBrn
> - 插件说明：随时间推移，通过自定义调色板平滑切换你的强调色。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nachiketa3299/accent-color-drift)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?accent-color-drift)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nachiketa3299/accent-color-drift/master/README.md)



## 概述

Accent Color Drift 旨在解决 Obsidian 界面中强调色固定不变带来的视觉单调感。它允许你自定义一组颜色序列，让链接、标签、复选框等强调元素在时间推移中平滑过渡，而非生硬跳转。该插件支持桌面端和移动端，通过渐进式混合实现色彩的缓慢流动，并在序列末尾自然衔接回起始颜色，形成无限循环的动态视觉效果。

想象一下，在长时间阅读或写作时，界面中的链接颜色从深蓝缓缓变为紫色，再过渡到青色，这种细微的变化能缓解视觉疲劳，增加界面的生机。或者，你可以设置一组符合当前季节或心情的色调，让笔记软件随着时间流逝呈现出不同的氛围感，使日常使用体验更加个性化和富有仪式感。

与仅能静态更换颜色的常规设置不同，该插件的核心特色在于其基于时钟计算颜色机制。这意味着无论何时打开 Obsidian，颜色都会延续到正确的时间点，且所有同步了相同设置的设备都会显示完全一致的颜色，确保了多端体验的统一。此外，它提供了 OKLCH、HSL 和 RGB 三种色彩空间供选择，其中默认的 OKLCH 模式能保持感知亮度均匀，使过渡过程更加柔和自然，避免了传统混合方式可能出现的亮度突变。

需要注意的是，该插件仅覆盖强调色显示，不会修改你在“设置 → 外观”中原本设定的强调色，禁用插件即可恢复原状。它不适合需要严格固定品牌色或特定无障碍对比度要求的场景，因为动态变化可能干扰对固定视觉标识的依赖。此外，若你偏好完全静止的界面或仅使用单一颜色，该插件的循环漂移功能可能显得多余，此时建议保持默认设置或仅配置单色。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


