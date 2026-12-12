---
uid: 1796981845355000
title: "Obsidian 插件：base64-img-copy-paste"
tags: ["图片与PDF", "编辑工具", "文件管理", "obsidian插件"]
description: "将包含本地图片的笔记复制为 Base64 格式的 Markdown，并把粘贴的 Base64 图片转换为已保存的 PNG 嵌入。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：base64-img-copy-paste

> [!Note] 插件名片
> - 插件名称：base64-img-copy-paste
> - 插件作者：zhixin
> - 插件说明：将包含本地图片的笔记复制为 Base64 格式的 Markdown，并把粘贴的 Base64 图片转换为已保存的 PNG 嵌入。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['图片与PDF', '编辑工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/zzhixin/obsidian-base64-img-copy-paste)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?img-copy-paste)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/zzhixin/obsidian-base64-img-copy-paste/master/README.md)



## 概述

base64-img-copy-paste 旨在解决 Obsidian 笔记中本地图片在跨应用复制时丢失或失效的痛点。其核心功能是将包含本地图片引用的 Markdown 笔记内容，转换为内嵌 Base64 编码数据的纯文本格式。这一过程无需修改原始笔记或在磁盘生成导出文件，而是直接读取当前编辑器中的最新内容，将图片二进制数据编码后复制到剪贴板，确保接收方应用能独立显示图像，不依赖外部文件路径。

典型使用场景包括向不支持本地文件路径的外部应用（如某些在线文档编辑器或即时通讯工具）分享笔记。例如，当你需要将包含架构图的笔记发送给同事，且对方无法访问你的本地文件夹时，使用该插件导出可确保图片随文本一同粘贴成功。另一个场景是处理从网页或邮件中复制的 Base64 图片，插件能自动识别并保存为本地 PNG 文件，避免手动下载和插入的繁琐步骤。

相比同类插件，该工具在保持轻量级的同时，对图片路径的兼容性处理较为细致，支持包含空格、URL 编码及尖括号路径的本地相对路径。此外，它具备智能粘贴功能，不仅处理裸数据 URL，还能识别 Markdown 图片语法，并在粘贴特定引用格式时自动插入 Quote Callout 标记。所有处理均在本地完成，不涉及网络传输或遥测数据，隐私安全性较高。

使用前需注意，导出功能仅支持 PNG、JPG、GIF、WebP、SVG、BMP、AVIF 和 ICO 格式，远程图片链接和 PDF 嵌入不会被展开。粘贴功能会将非 PNG 格式统一转换为 PNG，这可能导致动画或矢量属性丢失。该插件不适合需要保留原始图片元数据或处理复杂 HTML 图片结构的场景，且移动端支持情况尚未经过充分测试，建议桌面端用户优先使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


