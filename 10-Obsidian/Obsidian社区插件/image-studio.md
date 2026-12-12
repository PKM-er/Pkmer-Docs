---
uid: 1796981857169000
title: "Obsidian 插件：Image Studio"
tags: ["图片与PDF", "样式与美化", "编辑工具", "obsidian插件"]
description: "Notion 风格图片：拖拽调整大小，设置等比例尺寸，左对齐、居中或右对齐，文字环绕图片，添加图注，并排显示图片以及查看原图大小。笔记保持纯 Markdown 格式。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Image Studio

> [!Note] 插件名片
> - 插件名称：Image Studio
> - 插件作者：Pu
> - 插件说明：Notion 风格图片：拖拽调整大小，设置等比例尺寸，左对齐、居中或右对齐，文字环绕图片，添加图注，并排显示图片以及查看原图大小。笔记保持纯 Markdown 格式。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '样式与美化', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pupu31415926-ux/obsidian-image-studio)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?image-studio)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pupu31415926-ux/obsidian-image-studio/master/README.md)



## 概述

Image Studio 旨在解决 Obsidian 原生图片处理功能单一的问题，提供类似 Notion 的直观图片编辑体验。核心功能包括拖动边缘调整大小、设置保持比例的精确尺寸、对齐方式（左/中/右）、文字环绕、添加图注、多图并排以及全屏查看。所有设置直接保存在图片链接中，确保笔记保持纯 Markdown 格式，无需依赖复杂的插件数据结构。

典型使用场景包括撰写图文并茂的博客或报告。例如，你可以将两张截图并排显示，分别添加“登录界面”和“设置页面”的图注，并调整宽度以完美填充行宽；或者在介绍产品时，让图片靠左浮动，文字自然环绕在右侧，实现杂志般的排版效果，而无需手动调整 HTML 或 CSS。

相比同类插件，Image Studio 的独特之处在于其内置的图片编辑器，支持裁剪、旋转、翻转以及使用箭头、方框、文字和马赛克进行标注。特别值得注意的是，它支持编辑网络图片：通过本地 PicGo 或 PicList 服务，你可以直接修改在线托管的图片并重新上传，插件不会接触你的密钥。此外，它兼容 Obsidian 的标准尺寸语法，即使禁用插件，图片尺寸依然保留。

使用前需注意，编辑图片会生成新的文件副本而非覆盖原图，频繁编辑可能导致库中文件增多。文字环绕在实时预览模式下可能存在光标定位轻微偏差，但在阅读视图和 PDF 导出中表现完美。该插件不适合需要频繁编辑矢量图（SVG 会被转为 PNG）或动态 GIF（仅保留首帧）的用户，也不适用于依赖其他 Markdown 应用解析对齐和图注信息的场景，因为其他软件会将这些参数视为替代文本显示。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


