---
uid: 1796981870145000
title: "Obsidian 插件：Newsprint Paragraphs"
tags: ["样式与美化", "界面优化", "文字处理", "obsidian插件"]
description: "用 Camus 的 Newsprint 字体，把紧凑的正文显示成带间距的段落，全程不用改 Markdown 文件。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Newsprint Paragraphs

> [!Note] 插件名片
> - 插件名称：Newsprint Paragraphs
> - 插件作者：camusz11
> - 插件说明：用 Camus 的 Newsprint 字体，把紧凑的正文显示成带间距的段落，全程不用改 Markdown 文件。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '界面优化', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/camusz11/obsidian-newsprint-paragraphs)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?newsprint-paragraphs)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/camusz11/obsidian-newsprint-paragraphs/master/README.md)



## 概述

Newsprint Paragraphs 专为使用 Newsprint by Camus 主题的用户设计，旨在解决紧凑 Markdown 笔记中段落间距缺失的问题。它通过 CSS 标记自动为顶层正文的软换行添加视觉段距，使阅读体验更接近传统排版，且无需手动修改笔记文件或添加空行。典型场景包括撰写长文时习惯使用单换行而非双换行分隔段落，或整理包含独立图片的顶层引用块。例如，在实时预览模式下，二级有序列表会自动显示为小写字母（a. b. c.），三级列表显示为小写罗马数字（i. ii. iii.），与阅读视图保持一致，而编辑行仍保留原始数字，兼顾了美观与编辑效率。

该插件仅改变显示效果，不写入笔记、不修改设置、不发起网络请求，也不收集数据，安全性高。其特色在于对列表层级的精细化处理，以及在不破坏 Obsidian 虚拟渲染器结构的前提下，精准区分顶层正文与引用、代码块等元素的换行语义，确保行内链接和强调格式不受影响。

请注意，此插件必须配合 Newsprint by Camus 主题使用，若切换至其他主题则完全无效。若你的笔记依赖顶层正文中手动硬换行（双空格加回车）与软换行的严格区分，启用后两者均会显示为段落，可能导致格式混淆，建议根据写作习惯谨慎启用。此外，移动端和 Windows 平台虽支持但未进行视觉测试，建议先在桌面端验证效果。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


