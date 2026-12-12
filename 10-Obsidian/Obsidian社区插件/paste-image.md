---
uid: 1796981876844002
title: "Obsidian 插件：Paste Image"
tags: ["图片与PDF", "编辑工具", "效率工具", "obsidian插件"]
description: "支持从混合剪贴板格式或图片 URL 中粘贴实际图片。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Paste Image

> [!Note] 插件名片
> - 插件名称：Paste Image
> - 插件作者：Spencer
> - 插件说明：支持从混合剪贴板格式或图片 URL 中粘贴实际图片。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/spencermountain/obsidian-paste-image)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?paste-image)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/spencermountain/obsidian-paste-image/master/README.md)



## 概述

Paste Image 旨在解决 Obsidian 中粘贴图片时经常只插入链接而非实际图片文件的痛点。该插件通过解析剪贴板中的多种格式，优先提取图片二进制数据；若未直接找到，则尝试从富文本 HTML 或纯文本中提取图片 URL，验证其内容类型后下载并转换为本地图片。这一机制确保了无论源应用如何存储剪贴板数据，你都能将真正的图片文件粘贴进笔记，而非一个可能失效或指向外部的链接。

典型使用场景包括从网页或浏览器中复制图片时，确保粘贴进 Obsidian 的是本地文件而非远程 URL；或者当你直接复制了一个图片的网址字符串时，该插件能自动识别并下载该图片。例如，在浏览技术文档时复制一张架构图，粘贴到 Obsidian 笔记中，插件会自动将其保存为本地附件，避免笔记依赖外部网络资源，保证离线可读性。

相比其他同类插件，Paste Image 的特色在于其对剪贴板复杂性的深度处理。它不依赖 Electron 原生剪贴板模块，而是通过拦截粘贴事件并解析多种数据格式（如 `text/uri-list`、`text/plain` 及 HTML 中的图片 URL）来工作，从而在移动端和桌面端都能保持一致的行为。此外，它提供了可选的“源链接”功能，允许在插入图片的同时保留原始 URL 作为 Markdown 链接，方便追溯图片来源。

使用前需注意，若启用“拦截所有粘贴事件”功能，可能会干扰其他同样监听粘贴事件的插件，导致冲突。该插件主要解决“粘贴图片得到链接”的问题，如果你需要的是图片压缩、自动重命名或复杂的图片管理功能，它可能无法满足需求。此外，由于剪贴板格式在不同操作系统和浏览器间存在差异，极少数情况下可能无法正确识别图片，建议保持插件更新以获得最佳兼容性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


