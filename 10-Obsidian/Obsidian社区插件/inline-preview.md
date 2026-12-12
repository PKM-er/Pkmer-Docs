---
uid: 1796981858041003
title: "Obsidian 插件：Inline Preview"
tags: ["图片与PDF", "文件管理", "界面优化", "obsidian插件"]
description: "在指向仓库外文件的链接下方，直接展示 PDF、图片和视频的折叠预览，支持 HEIC 和 TIFF 格式的照片，还可以选择性地支持 Google Drive 链接。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Inline Preview

> [!Note] 插件名片
> - 插件名称：Inline Preview
> - 插件作者：Manuel Niehues
> - 插件说明：在指向仓库外文件的链接下方，直接展示 PDF、图片和视频的折叠预览，支持 HEIC 和 TIFF 格式的照片，还可以选择性地支持 Google Drive 链接。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/manuelniehues/obsidian-inline-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inline-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/manuelniehues/obsidian-inline-preview/master/README.md)



## 概述

Inline Preview 解决了 Obsidian 无法在笔记内直接预览库外文件链接的痛点。它支持在阅读视图中，通过点击链接后的眼睛图标，快速展开或收起 PDF、图片及视频的预览。该插件专门针对存储在电脑本地或云盘中的大文件，让你无需切换应用即可在笔记旁直接查看内容，保持了阅读和编辑的连贯性。

典型场景如查阅外部报告或整理多媒体素材。例如，当你在笔记中通过 `file://` 链接引用一份位于文档文件夹的大型 PDF 时，点击图标即可逐页滚动阅读，无需打开 PDF 阅读器。又如，在整理 iPhone 拍摄的 HEIC 照片或 TIFF 扫描件时，插件能即时转换格式并显示在列表中，方便你快速核对图片内容，而无需手动导出或转换文件。

相比其他插件，其特色在于对 macOS 系统的深度优化。它能利用系统自带工具自动转换 HEIC 和 TIFF 格式，并支持通过本地数据库解析 Google Drive 链接，全程无需网络请求，保护隐私。此外，预览位置智能适配段落、列表或表格下方，且支持在大窗口中查看高清大图，操作体验流畅自然。

需要注意的是，该插件仅适用于桌面端，且预览功能仅在“阅读视图”下生效，编辑模式下不可用。它不支持 Vault 内部文件的嵌入（Obsidian 原生已支持），也不支持移动端使用。如果你主要在手机端笔记，或需要频繁在编辑模式下预览外部文件，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


