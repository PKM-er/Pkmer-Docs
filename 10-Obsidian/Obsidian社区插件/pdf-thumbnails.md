---
uid: 1796981877124000
title: "Obsidian 插件：PDF Thumbnails"
tags: ["图片与PDF", "界面优化", "效率工具", "obsidian插件"]
description: "将 ![[file.pdf]] 嵌入渲染为懒加载的页面缩略图网格，并支持在笔记内使用灯箱查看。基于 pdf.js 实现。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：PDF Thumbnails

> [!Note] 插件名片
> - 插件名称：PDF Thumbnails
> - 插件作者：Genglin Zheng
> - 插件说明：将 ![[file.pdf]] 嵌入渲染为懒加载的页面缩略图网格，并支持在笔记内使用灯箱查看。基于 pdf.js 实现。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kbmjj123/obsidian-pdf-thumbnails)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pdf-thumbnails)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kbmjj123/obsidian-pdf-thumbnails/master/README.md)



## 概述

PDF Thumbnails 将笔记中的 PDF 嵌入转换为分页缩略图网格，并支持在笔记内直接打开灯箱查看。它解决了传统 PDF 嵌入只能整页加载或需跳转外部查看器的痛点，核心功能是基于 pdf.js 的本地渲染，让阅读视图下的 PDF 内容以图片网格形式呈现，点击任意页面即可在笔记内放大浏览，无需切换窗口。

典型场景包括快速预览长篇报告或教材。例如，当你嵌入一份 100 页的 PDF 时，插件仅加载当前可视区域的页面缩略图，滚动时懒加载其余部分，保持界面流畅。若需查看某页细节，直接点击缩略图进入灯箱，通过左右箭头或键盘方向键翻页，按 Esc 即可关闭，全程无需打开独立的 PDF 阅读器。

相比同类插件，其特色在于完全本地化处理，无遥测、无账号、无云同步，保障隐私安全。同时提供四个可调设置：是否覆盖原生嵌入、网格列数、缩略图宽度及初始加载页数，允许用户根据屏幕大小和阅读习惯自定义布局。界面支持中英文自动切换，与 Obsidian 界面语言保持一致。

使用前需注意，首次渲染需联网从 jsDelivr 加载 pdf.js 解码组件，之后完全离线运行。该插件仅适用于阅读视图，编辑视图仍显示原始代码；若需频繁编辑 PDF 内容或依赖原生 PDF 查看器的特定功能（如表单填写），则不适合使用此插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


