---
uid: 1796981866860000
title: "Obsidian 插件：MiCompress"
tags: ["图片与PDF", "多媒体", "第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "用 micompress.com 压缩你仓库里的图片、PDF、音频、视频和 Office 文件。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：MiCompress

> [!Note] 插件名片
> - 插件名称：MiCompress
> - 插件作者：Nguyen Huu Huy
> - 插件说明：用 micompress.com 压缩你仓库里的图片、PDF、音频、视频和 Office 文件。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['图片与PDF', '多媒体', '第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/huuhuybn/obsidian-micompress)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?micompress)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/huuhuybn/obsidian-micompress/master/README.md)



## 概述

MiCompress 旨在解决 Obsidian 仓库因大量附件而体积膨胀、同步缓慢的问题。它支持在本地直接压缩图片、PDF、音频、视频及 Office 文档等多种格式，通常能使文件体积缩小 50% 至 95%。操作极为简便，只需在文件资源管理器中右键点击附件，或针对当前打开的笔记批量执行压缩命令即可，无需离开 Obsidian 界面即可快速瘦身。

典型使用场景包括处理日常积累的大尺寸截图或扫描版 PDF。例如，当你发现仓库同步速度变慢时，可以选中几十张高清图片进行批量压缩；或者在编辑一篇包含大量嵌入图片的笔记时，直接运行“压缩当前笔记附件”命令，一键优化所有媒体文件。这种即时处理能力让仓库维护变得轻松，无需手动导出文件到外部工具处理。

相比其他本地压缩插件，MiCompress 的核心优势在于其强大的格式兼容性与链接自动修复机制。它支持从 JPG、PNG 到 RAW、HEIC 等数十种格式，且压缩后的文件会原位替换，若文件格式与扩展名不符（如 JPEG 存为 .png），插件会自动重命名并更新所有相关笔记中的链接，确保引用不断链。此外，它提供无损、推荐和极致三种压缩级别，并支持保留原始文件生成副本，兼顾了空间节省与数据安全感。

需要注意的是，该插件依赖互联网连接，压缩过程会将文件上传至 micompress.com 服务器处理，因此不适合处理高度敏感或涉密文件。虽然服务商会自动删除上传文件，但仍有隐私泄露风险。此外，匿名使用存在单文件大小限制（如图片 20MB），超大文件需配置 API Key。如果你完全依赖离线环境，或对数据隐私有极致要求，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


