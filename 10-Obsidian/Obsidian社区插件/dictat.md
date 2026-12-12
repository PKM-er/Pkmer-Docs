---
uid: 1796981850404000
title: "Obsidian 插件：dictat"
tags: ["第三方工具集成", "学习与教育", "多媒体", "界面优化", "obsidian插件"]
description: "在安静、可自定义的阅读视图中查询 Wiktionary 词条：你可以自由设置配色、字体和布局，查看词源时间线、CJK 字符框，收听纯音频发音，还能快速跳转至 Naver 或 Forvo。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：dictat

> [!Note] 插件名片
> - 插件名称：dictat
> - 插件作者：gmleuning
> - 插件说明：在安静、可自定义的阅读视图中查询 Wiktionary 词条：你可以自由设置配色、字体和布局，查看词源时间线、CJK 字符框，收听纯音频发音，还能快速跳转至 Naver 或 Forvo。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '学习与教育', '多媒体', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gmleuning/dictat.o)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dictat)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gmleuning/dictat.o/master/README.md)



## 概述

dictat 将 Wiktionary 词典内容转化为 Obsidian 内的静默阅读面板，旨在解决传统浏览器查词时界面杂乱、干扰专注的问题。它并非简单嵌入网页，而是通过自定义解析引擎，将词条重构为符合个人审美的单列阅读视图。用户可深度定制颜色、字体、语言顺序及章节显示，支持词源时间线可视化、CJK 汉字方框展示，以及仅播放音频的发音功能，同时保留 Naver 和 Forvo 的快捷入口，让查词过程既高效又具备视觉舒适度。

典型场景如写作时遇到生僻词，选中文字后右键选择“在 Wiktionary 上查找”，词条便在当前面板打开，无需切换浏览器标签页，保持心流不断。另一场景是学习韩语时，输入 Hangul 字符，插件不仅展示标准释义，若开启相关设置，还会自动链接至 Naver 以获取更多本土语境信息。这种无缝集成使得查词成为写作流程中自然的一环，而非打断性的外部操作。

相比同类插件，dictat 的核心优势在于其源自成熟 Chrome 扩展的深度定制能力，而非仅做简单的 API 调用展示。它引入了“Obsidian 主题”背景模式，能自动跟随你的明暗主题和字体设置，实现视觉上的完全统一。此外，插件重新构建了 Wiktionary 的交互逻辑，提供了独立的展开/收起控件和紧凑的引文样式，避免了原始网页脚本在 Obsidian 中失效的问题，确保了在笔记应用内也能获得流畅、可控的阅读体验。

使用前需注意，该插件依赖网络实时获取 Wiktionary 数据，离线环境下无法使用。若你追求完全离线、本地化的词典体验，或对 Wiktionary 的词条结构不感兴趣，此插件可能不适合。另外，虽然支持 Google Fonts 加载，但建议关闭该选项以使用系统字体，从而减少外部资源依赖，提升加载速度。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


