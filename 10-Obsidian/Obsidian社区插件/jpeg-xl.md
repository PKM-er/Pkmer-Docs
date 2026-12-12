---
uid: 1796981858449006
title: "Obsidian 插件：JPEG XL"
tags: ["图片与PDF", "文件管理", "效率工具", "obsidian插件"]
description: "压缩你仓库里的图片。支持将 PNG、JPEG、WebP 和 GIF 转换为 JPEG XL，并能在笔记中直接查看 .jxl 文件。全程离线运行，自动更新链接，除非你另有设置，否则原图会保留。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：JPEG XL

> [!Note] 插件名片
> - 插件名称：JPEG XL
> - 插件作者：Jack Skipworth
> - 插件说明：压缩你仓库里的图片。支持将 PNG、JPEG、WebP 和 GIF 转换为 JPEG XL，并能在笔记中直接查看 .jxl 文件。全程离线运行，自动更新链接，除非你另有设置，否则原图会保留。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jackskip22/rapier-plugins)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?jpeg-xl)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jackskip22/rapier-plugins/master/README.md)



## 概述

JPEG XL 插件旨在解决 Obsidian 库中图片体积过大的问题，核心功能是将 PNG、JPEG、WebP 及 GIF 格式的图片转换为更紧凑的 JPEG XL 格式，并支持直接在笔记中预览 .jxl 文件。该插件完全在本地离线运行，不上传任何数据，且具备智能替换机制：只有当转换后的文件确实比原文件更小时，才会执行替换操作，确保库的存储效率最大化。

典型使用场景包括日常粘贴截图或照片时的自动优化，以及定期清理整个库中的冗余大文件。例如，当你粘贴一张 2200×1520 的笔记截图时，插件可将其从 192 KB 的 PNG 压缩至 36 KB 的 JPEG XL，且保持像素无损；对于 7.63 MB 的手机照片，也能显著减小体积。此外，它还能处理动画 GIF，将 24 帧动画从 77 KB 压缩至 37 KB，既节省空间又保留动态效果。

相比同类插件，其最大特色在于极高的安全性与可逆性。每次转换前都会进行完整性校验，确保新文件无误后才更新链接；默认保留原始文件，除非用户手动开启“删除原件”选项，且删除的文件会进入 Obsidian 回收站而非永久消失。此外，它提供“撤销上次转换”功能，能一键恢复链接指向，让用户在探索新格式时毫无后顾之忧。

需要注意的是，转换后的库若在其他设备上打开，必须安装该插件才能正常显示图片，否则 .jxl 文件可能无法预览。因此，如果你频繁在不同设备间同步笔记且无法保证所有设备都安装此插件，或者你极度依赖原始 PNG/JPEG 格式进行后期编辑而不愿保留额外副本，则需谨慎考虑是否启用“删除原件”功能，或评估该插件是否契合你的工作流。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


