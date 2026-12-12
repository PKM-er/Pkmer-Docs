---
uid: 1796981895044000
title: "Obsidian 插件：Video Cards"
tags: ["多媒体", "第三方工具集成", "样式与美化", "obsidian插件"]
description: "在 Markdown 和 Canvas 中，将视频链接变成封面卡片；直接在 Obsidian 里播放视频；从卡片角落调用 yt-dlp 解析视频；粘贴链接后自动生成封面。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Video Cards

> [!Note] 插件名片
> - 插件名称：Video Cards
> - 插件作者：Leo_Messi07
> - 插件说明：在 Markdown 和 Canvas 中，将视频链接变成封面卡片；直接在 Obsidian 里播放视频；从卡片角落调用 yt-dlp 解析视频；粘贴链接后自动生成封面。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '第三方工具集成', '样式与美化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/like6666666666/video-cards)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?video-cards)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/like6666666666/video-cards/master/README.md)



## 概述

Video Cards 将视频链接转化为可视化的封面卡片，支持在 Markdown 笔记与 Canvas 画布中直接嵌入。它能在 Obsidian 内部播放 B站和 YouTube 视频，对于其他平台，若通过 yt-dlp 解析出直链则直接播放，否则提供浏览器跳转选项。此外，插件支持“空白卡片”模式，粘贴链接即可自动生成封面，无需手动填写元数据。

典型场景包括整理学习资料或灵感收集。例如，在笔记中收藏 B站教程时，卡片能直观展示标题与封面，点击即可在应用内观看，无需频繁切换浏览器；在 Canvas 画布中规划视频项目时，可通过右键菜单快速插入卡片节点，将分散的视频资源以可视化方式组织在画布上，便于后期回顾与关联。

该插件的核心特色在于深度集成 yt-dlp 解析能力，卡片右下角的“解析”按钮可自动抓取标题、时长及 UP 主信息，并支持本地缓存以加速加载。它内置了 B站、抖音、X 等主流平台的连通性检测，能实时反馈解析状态。与仅支持简单嵌入的插件不同，它通过调用本地 yt-dlp 子进程，解决了大量长尾视频平台无法直接嵌入的问题，实现了更广泛的视频源兼容。

使用前需注意，该插件仅限桌面端（macOS, Windows, Linux）使用，且解析功能依赖本机安装的 yt-dlp 二进制文件，若未安装可能需手动配置路径。部分平台如 X、Instagram 或抖音可能需要配置代理或浏览器 Cookies 才能成功解析。它不适合需要移动端同步查看视频，或依赖 DRM 保护付费内容的用户，也不支持私密直播流的解析与播放。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


