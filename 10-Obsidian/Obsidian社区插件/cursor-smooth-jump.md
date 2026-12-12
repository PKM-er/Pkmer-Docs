---
uid: 1796981848623000
title: "Obsidian 插件：Cursor Smooth Jump"
tags: ["界面优化", "样式与美化", "编辑工具", "obsidian插件"]
description: "让编辑器的光标在位置间平滑滑动，带来类似 VS Code 的流畅体验。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Cursor Smooth Jump

> [!Note] 插件名片
> - 插件名称：Cursor Smooth Jump
> - 插件作者：Citrussy
> - 插件说明：让编辑器的光标在位置间平滑滑动，带来类似 VS Code 的流畅体验。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['界面优化', '样式与美化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/citrussy/obsidian-cursor-smooth-jump)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cursor-smooth-jump)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/citrussy/obsidian-cursor-smooth-jump/master/README.md)



## 概述

Cursor Smooth Jump 旨在解决 Obsidian 编辑器光标移动时的生硬感，通过隐藏原生光标并绘制自定义光标，实现类似 VS Code 的平滑滑动效果。它不改变编辑器的任何操作逻辑，仅优化光标从旧位置到新位置的视觉过渡，让光标跟随视线自然移动，而非瞬间“瞬移”。

在长文档中通过大纲跳转章节，或在使用方向键进行长距离编辑时，该插件能显著降低视觉跳跃带来的疲劳感。例如，当你从文档开头快速滚动至末尾时，光标会以符合距离的时长平滑滑入视野，避免了传统光标闪烁造成的视觉干扰，使阅读和编辑体验更加连贯。

相比同类插件，其核心优势在于对中文输入法（IME）的深度适配。在拼音候选词弹出期间，插件会自动切换回原生光标，避免双光标冲突或位置错乱；同时，它采用固定宽度光标条，确保中英文混排时光标不会因字符宽度不同而抖动。此外，动画时长会根据移动距离动态调整，短距离快速响应，长距离平滑过渡，且支持多光标独立动画。

需要注意的是，该插件依赖 CSS 过渡实现，若系统开启“减少动态效果”的无障碍选项，动画将自动禁用。它仅适用于追求视觉流畅度的用户，若你习惯使用原生光标的即时反馈，或主要进行极短文本的快速输入，可能感受不到明显差异。插件无外部依赖，关闭开关即可完全恢复原生状态。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


