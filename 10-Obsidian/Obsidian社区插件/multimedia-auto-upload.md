---
uid: 1796981869027005
title: "Obsidian 插件：Multimedia Auto Upload"
tags: ["多媒体", "文件管理", "第三方工具集成", "obsidian插件"]
description: "粘贴或拖放文件时，将音频和视频上传到 PicList 并插入云端链接。如果同时启用了 Image Auto Upload，图片会交由该插件处理。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Multimedia Auto Upload

> [!Note] 插件名片
> - 插件名称：Multimedia Auto Upload
> - 插件作者：张振豪
> - 插件说明：粘贴或拖放文件时，将音频和视频上传到 PicList 并插入云端链接。如果同时启用了 Image Auto Upload，图片会交由该插件处理。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gtx300011/Multimedia_Upload)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?multimedia-auto-upload)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gtx300011/Multimedia_Upload/master/README.md)



## 概述

Multimedia Auto Upload 旨在解决 Obsidian 原生无法自动上传音视频文件的问题。它通过拦截粘贴或拖拽操作，将音频和视频文件上传至本地运行的 PicList 服务，并在笔记中自动插入对应的云链接标记。对于图片文件，该插件具备智能识别能力，若同时启用了 Image Auto Upload，则仅处理音视频；若未启用，则也可独立处理图片，确保工作流无缝衔接。

典型场景包括撰写技术文档时嵌入演示视频，或整理播客笔记时插入音频片段。例如，当你将一段 MP4 视频拖入笔记，插件会立即显示“上传中”占位符，上传完成后自动替换为可播放的 `<video>` 标签；同理，粘贴 MP3 音频后会生成 `<audio>` 标签。这种即时反馈机制避免了手动复制粘贴链接的繁琐，让多媒体内容的引用变得直观且高效。

相比单纯的图片上传插件，其核心特色在于对音视频格式的原生支持，以及与大文件传输的优化。插件利用 Electron 网络栈构建 multipart 请求，突破了浏览器 CORS 限制，能稳定处理较大的媒体文件。此外，它采用占位符替换机制，确保在上传过程中移动光标或输入文字不会导致链接错位，且支持多文件顺序保持，体验流畅。

使用前需注意，该插件仅支持桌面端，且必须在本机运行 PicList 服务并配置好图床。它不适用于移动端用户，也不适合依赖纯云端 API 而无需本地服务环境的场景。若你主要处理纯文本或仅上传图片，且已有成熟的图片上传方案，则无需额外安装此插件，除非你有明确的音视频自动上传需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


