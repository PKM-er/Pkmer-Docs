---
uid: 1796981875005000
title: "Obsidian 插件：Notifly"
tags: ["效率工具", "多媒体", "文件管理", "obsidian插件"]
description: "把想法、文件和语音笔记统统存进 Markdown 笔记里，哪怕 Obsidian 没开着也行。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Notifly

> [!Note] 插件名片
> - 插件名称：Notifly
> - 插件作者：Subhradeep Sarkar
> - 插件说明：把想法、文件和语音笔记统统存进 Markdown 笔记里，哪怕 Obsidian 没开着也行。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['效率工具', '多媒体', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/phantom-con-artist/Notifly)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?notifly)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/phantom-con-artist/Notifly/master/README.md)



## 概述

Notifly 旨在解决灵感稍纵即逝且 Obsidian 未打开时无法记录的痛点，核心功能是通过 Alt+C 快捷键在任意位置唤起捕获窗口。它允许你快速输入文字、粘贴 PDF、图片或录制语音，内容会以标准 Markdown 格式保存为笔记，并统一汇入 Notifly 收件箱。即使 Obsidian 完全关闭，该插件也能通过独立后台程序捕获数据，确保任何时刻的想法都不会丢失。

典型场景包括阅读网页或文档时的即时摘录，以及通勤路上的语音备忘。例如，你在浏览 Wikipedia 时按 Alt+C，输入几个问题并附加当前页面截图，按 Ctrl+Enter 后，这条包含文本和图片的笔记便自动归档。或者在会议间隙，直接点击麦克风录制一段语音笔记，稍后在收件箱中通过播放器回顾，无需手动整理文件。

相比同类插件，Notifly 的最大特色是“离线捕获”能力与独特的 Bento 网格收件箱。它不依赖网络连接，无遥测数据，完全本地运行。收件箱界面并非简单的列表，而是根据内容类型（文本、图片、PDF 首页、视频帧）动态调整卡片大小的网格视图，让你在不打开笔记的情况下即可预览内容。此外，它支持自定义分类标签，并允许通过 `cat:Lab` 或 `type:pdf` 等指令进行精准搜索，兼顾了快速捕获与高效检索。

使用前需注意，Notifly 仅支持 Windows、macOS 和 Linux 桌面端，Intel 芯片的 Mac 暂不支持。启用“快速捕获”功能时，你需要手动从发布页下载并保存对应的后台程序，插件不会自动下载。Linux 用户需确保系统装有 WebKitGTK 4.1 和 GTK 3，语音录制依赖 PipeWire 或 PulseAudio。如果你主要在手机端使用 Obsidian，或希望插件能自动同步云端数据，Notifly 可能不适合你，因为它完全离线且仅限桌面环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


