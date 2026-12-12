---
uid: 1796981885089008
title: "Obsidian 插件：Send to E-ink Reader"
tags: ["第三方工具集成", "文件管理", "图片与PDF", "obsidian插件"]
description: "将 Markdown 文件和针对设备优化的图片发送到 WebDAV 收件箱，方便电子墨水屏阅读器使用。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Send to E-ink Reader

> [!Note] 插件名片
> - 插件名称：Send to E-ink Reader
> - 插件作者：ifrecycable
> - 插件说明：将 Markdown 文件和针对设备优化的图片发送到 WebDAV 收件箱，方便电子墨水屏阅读器使用。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yiifanrecyclable/Send-to-E-ink-Reader)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sent-to-e-ink-reader)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yiifanrecyclable/Send-to-E-ink-Reader/master/README.md)



## 概述

Send to E-ink Reader 旨在解决 Obsidian 笔记无法直接同步至电子墨水屏阅读器的痛点。它通过 WebDAV 协议，将当前 Markdown 笔记一键推送到坚果云等指定文件夹，供阅读器下载。插件支持保留标题、列表等格式，并可将本地 PNG、JPG 及静态 WebP 图片转换为适合墨水屏阅读的灰度格式，确保图文内容在低刷新率屏幕上清晰可读。

典型场景如通勤路上阅读长文：你在办公室修改完一篇技术文档，点击发送，随后在地铁上通过 Pico 等阅读器刷新文件夹即可离线阅读。若笔记包含大量截图，开启图片发送功能后，插件会自动优化图片尺寸与灰阶，避免墨水屏显示模糊或闪烁，实现从写作到阅读的无缝衔接。

相比其他同步工具，该插件专注于“发送”而非双向同步，不修改源笔记，且支持自定义设备分辨率与灰阶数（默认适配 Pico）。它具备智能图片处理机制，能识别 WebP 透明背景并合成白底，同时兼容扩展名与实际格式不符的图片。此外，插件提供纯本地导出功能，无需依赖云端即可生成适配阅读器的文件包，适合对隐私敏感或无网络环境的用户。

使用前需注意，发送是单向覆盖操作，同名文件会被新内容替换，且阅读器需手动刷新下载。插件不自动同步编辑，也不支持动画 WebP。若你的阅读器固件不支持 Markdown 插图，请保持纯文本模式。该插件不适合需要实时双向同步、自动备份或复杂版本管理的场景，仅作为笔记到特定阅读设备的单向传输工具。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


