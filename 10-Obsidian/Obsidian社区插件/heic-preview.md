---
uid: 1796981854331000
title: "Obsidian 插件：HEIC Preview"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "直接在仓库中预览 HEIC 和 HEIF 图片，支持缩放、平移、笔记嵌入，还能一键转换为 PNG。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HEIC Preview

> [!Note] 插件名片
> - 插件名称：HEIC Preview
> - 插件作者：ChuanfuChen
> - 插件说明：直接在仓库中预览 HEIC 和 HEIF 图片，支持缩放、平移、笔记嵌入，还能一键转换为 PNG。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chuanfuchen/obsidian-heic-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?heic-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chuanfuchen/obsidian-heic-preview/master/README.md)



## 概述

HEIC Preview 解决了 Obsidian 因底层 Chromium 引擎缺乏 HEVC 解码器而无法直接显示 HEIC 和 HEIF 图片的痛点。它通过内置 WebAssembly 版本的 libheif 解码器，让用户能像查看普通 PNG 图片一样，直接在库中打开、缩放、平移 HEIC 文件，并支持在笔记中以标准 Markdown 语法嵌入这些图片。此外，插件提供了一键将 HEIC 转换为无损 PNG 的功能，方便后续处理或分享。

典型使用场景包括整理 iPhone 拍摄的照片笔记。当你将手机备份的 HEIC 格式照片放入 Obsidian 库时，以往点击文件只会显示空白标签页，嵌入后则显示为死链文件卡片。安装该插件后，你可以直接双击文件查看高清大图，或在写作时通过 `![[photo.heic]]` 语法将照片直接嵌入笔记中，无需预先转换格式。另一个场景是批量管理图片，你可以右键点击文件快速将其转为 PNG，以便与其他工具兼容。

相比依赖系统命令或外部软件的同类方案，HEIC Preview 的最大特色是完全离线运行。它不发起任何网络请求，不上传数据，也不依赖 macOS 的 sips、ImageMagick 或 QuickLook 等外部二进制文件，所有解码逻辑均封装在单个插件文件中。这种设计不仅保证了隐私安全，还避免了因系统环境差异导致的兼容性问题。插件还具备高效的内存与磁盘双重缓存机制，首次解码后再次打开几乎瞬间完成，且支持在 Obsidian 的弹出窗口中正常工作。

需要注意的是，该插件目前仅支持桌面端，移动端无法使用。由于解码过程会将 HDR 或宽色域图像映射为 8-bit sRGB，因此不适合对色彩精度有极高要求的专业修图场景，仅适合日常阅读和笔记展示。此外，对于包含动画序列的 HEIC 文件，插件仅解码并显示主图像，不支持动画播放。如果你主要处理的是标准静态照片，且希望避免繁琐的格式转换步骤，这是一个轻量且高效的解决方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


