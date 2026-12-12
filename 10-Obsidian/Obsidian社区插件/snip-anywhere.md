---
uid: 1796981886105005
title: "Obsidian 插件：Snip Anywhere"
tags: ["图片与PDF", "效率工具", "编辑工具", "obsidian插件"]
description: "截取任意标签页（如网页、PDF 或图谱）中的区域，以图片形式插入到你的笔记中，图片会直接存储在笔记内部。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Snip Anywhere

> [!Note] 插件名片
> - 插件名称：Snip Anywhere
> - 插件作者：Mohan Das Adhikari
> - 插件说明：截取任意标签页（如网页、PDF 或图谱）中的区域，以图片形式插入到你的笔记中，图片会直接存储在笔记内部。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '效率工具', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jokeroct/snip-anywhere)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?snip-anywhere)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jokeroct/snip-anywhere/master/README.md)



## 概述

Snip Anywhere 允许用户将 Obsidian 任意标签页中的指定区域直接截取为图片并嵌入笔记。它突破了传统截图工具的限制，支持网页、PDF、关系图谱、画布甚至其他笔记页面。截取后的图片以 Base64 格式直接存储在笔记文件中，无需生成额外的附件文件，确保了笔记的独立性与同步便利性。

典型场景如阅读 PDF 文献时，可直接框选关键段落或图表插入笔记，并自动附带指向该 PDF 具体页码的链接；或在浏览网页资料时，截取重要截图存入当前正在编辑的笔记中。插件会自动识别你最近正在编辑的笔记作为目标，若没有打开笔记则仅复制到剪贴板，方便后续粘贴。

相比 PDF++ 等仅支持 PDF 的插件，Snip Anywhere 实现了全标签页覆盖，并智能生成来源链接（Source Line），方便回溯出处。图片默认以屏幕分辨率存储，保证在高分屏上的清晰度，同时在源码模式下会将冗长的 Base64 数据折叠为小芯片，避免编辑器卡顿，兼顾了美观与性能。

需注意该插件仅限桌面端使用，移动端虽能显示图片但无法进行截取操作。由于图片数据直接写入笔记，频繁截取大区域会导致笔记体积迅速膨胀，影响打开和搜索速度，建议仅截取必要部分。此外，截取内容严格遵循“所见即所得”，需提前调整页面滚动位置和缩放比例，插件不会自动优化画面。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


