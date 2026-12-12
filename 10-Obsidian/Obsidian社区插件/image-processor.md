---
uid: 1796981857153000
title: "Obsidian 插件：Image Processor"
tags: ["图片与PDF", "文件管理", "自动化与AI", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Image Processor

> [!Note] 插件名片
> - 插件名称：Image Processor
> - 插件作者：weizwz
> - 插件说明：
> - 插件分类：['图片与PDF', '文件管理', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/weizwz/obsidian-image)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?image-processor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/weizwz/obsidian-image/master/README.md)



## 概述

Image Processor 专为解决 Obsidian 笔记中图片杂乱、体积过大及命名混乱的问题而设计。它能在你粘贴或拖拽图片时自动介入，执行重命名、移动至指定文件夹、格式转换及压缩操作。除了实时处理新图片，它还支持对全库现有图片进行批量整理，确保所有媒体文件遵循统一的存储规范，从而保持笔记库的整洁与高效。

典型场景包括日常记录与大规模整理。例如，当你截图粘贴到笔记时，插件会立即将其压缩为 WebP 格式并按日期命名，避免占用过多空间；若你的库中积累了大量未优化的旧图，可一键触发批量处理，自动将分散在根目录的图片归档到统一文件夹，并同步更新所有笔记中的引用链接，无需手动逐一修改。

该插件的核心优势在于高性能与安全性。它利用硬件加速的 OffscreenCanvas 实现零外部依赖的快速处理，且具备“大小守卫”机制，若压缩后文件反而变大，则自动保留原图。此外，它内置崩溃恢复功能，即使操作中断也能在启动时自动修复未完成的任务，确保数据不丢失。对于 GIF、SVG 等动态或矢量文件，插件会智能跳过重编码，防止损坏。

使用前需注意，插件会自动移动原始文件至回收站，并依赖模板变量配置路径。它不适合需要保留原始图片字节级一致性、或希望完全手动控制每一张图片存储位置的用户。若你更倾向于离线手动管理图片，或笔记中极少包含本地图片，此插件可能并非必需。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


