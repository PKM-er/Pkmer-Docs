---
uid: 1796981886465008
title: "Obsidian 插件：Stenographer"
tags: ["多媒体", "文字处理", "搜索与排序", "第三方工具集成", "obsidian插件"]
description: "把视频、播客和会议变成可搜索的文字稿，还能直接在笔记里播放。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Stenographer

> [!Note] 插件名片
> - 插件名称：Stenographer
> - 插件作者：The Lossless Group
> - 插件说明：把视频、播客和会议变成可搜索的文字稿，还能直接在笔记里播放。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['多媒体', '文字处理', '搜索与排序', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lossless-group/stenographer)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?stenographer)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lossless-group/stenographer/master/README.md)



## 概述

Stenographer 将视频、播客及会议录音转化为可搜索的文字笔记，核心功能是把媒体内容转写为带时间戳和说话人标记的转录稿。它自动提取标题、频道、发布日期等元数据存入 YAML 前置字段，并将正文保存为标准的 Markdown 格式。这让你能像处理普通文本一样，对口语内容进行全文检索、双向链接和引用，彻底解决“只存链接却从不回看”的痛点。

典型场景包括整理长播客或会议记录。例如，粘贴一个 YouTube 链接，插件会生成包含完整对话的笔记，你可以通过搜索关键词直接定位到具体时间点；或者将 Zoom 或 Granola 导出的会议文件导入，插件会自动在对应的会议笔记旁创建转录稿，并建立双向链接，方便日后回顾讨论细节。

相比其他工具，Stenographer 的最大特色是数据完全本地化。转录稿直接保存在你的 Obsidian 库中，遵循你现有的文件夹结构和命名习惯，而非存储在第三方 SaaS 平台。这意味着你可以立即使用 Dataview、标签或其他插件对这些笔记进行管理。此外，它支持在笔记中嵌入 YouTube、Spotify 等平台的媒体播放器，并智能处理字幕碎片，将其重组为通顺的段落。

使用前需注意，该插件依赖 Supadata 或 AssemblyAI 的 API 密钥，部分功能（如 YouTube 直接解析）需付费引擎支持。它不适合需要完全离线运行、或希望免费无限制转写的用户。另外，目前点击时间戳跳转播放的功能尚在规划中，尚未实现。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


