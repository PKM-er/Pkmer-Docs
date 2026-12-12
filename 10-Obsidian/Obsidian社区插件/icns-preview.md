---
uid: 1796981856702000
title: "Obsidian 插件：ICNS Preview"
tags: ["图片与PDF", "文件管理", "界面优化", "obsidian插件"]
description: "在标签页、弹窗或笔记内联预览 Apple .icns 图标文件。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ICNS Preview

> [!Note] 插件名片
> - 插件名称：ICNS Preview
> - 插件作者：ChuanfuChen
> - 插件说明：在标签页、弹窗或笔记内联预览 Apple .icns 图标文件。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/chuanfuchen/obsidian-icns-preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?icns-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/chuanfuchen/obsidian-icns-preview/master/README.md)



## 概述

ICNS Preview 解决了 Obsidian 无法直接预览苹果 .icns 图标文件的问题。它能在标签页、弹窗或笔记内嵌显示图标，通过解析文件内部结构，自动提取并渲染最高分辨率的 PNG 图像，让你无需离开 Obsidian 即可清晰查看图标细节。

适合在文档化 macOS 或 iOS 应用时使用，例如在笔记中嵌入应用图标以辅助说明 UI 设计或 App Store 提交流程；也适用于维护图标资产库时，快速对比不同版本或尺寸的图标变体，确保视觉一致性。

相比其他预览插件，它支持在笔记中通过代码块内联渲染图标，并可指定固定宽度；同时具备完整的标签页导航功能，包括前进后退和会话恢复。插件纯 JavaScript 实现，无第三方依赖，且界面语言随 Obsidian 设置自动切换，支持中英文环境。

需注意该插件仅支持桌面端，且只能读取包含 PNG 数据的 .icns 文件，旧版仅含 JPEG 2000 或原始 ARGB 数据的图标无法显示。它不提供图标提取、转换或编辑功能，若需修改图标请使用 macOS 自带工具。此外，超大文件可能因内存加载导致卡顿，建议仅用于常规大小的图标文件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


