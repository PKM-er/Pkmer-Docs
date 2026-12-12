---
uid: 1796981887386001
title: "Obsidian 插件：Take the Floor"
tags: ["效率工具", "学习与教育", "发布工具", "界面优化", "obsidian插件"]
description: "把笔记变成幻灯片，链接自动转为真实引用，演讲者备注只在你自己的屏幕上显示。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Take the Floor

> [!Note] 插件名片
> - 插件名称：Take the Floor
> - 插件作者：Jorrit van der Heide
> - 插件说明：把笔记变成幻灯片，链接自动转为真实引用，演讲者备注只在你自己的屏幕上显示。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['效率工具', '学习与教育', '发布工具', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jorritvanderheide/obsidian-take-the-floor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?take-the-floor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jorritvanderheide/obsidian-take-the-floor/master/README.md)



## 概述

Take the Floor 将 Obsidian 笔记直接转化为演示幻灯片，核心在于保留笔记中的双链引用，将其自动渲染为页面底部的完整文献信息。它利用 Pandoc 引擎处理排版，支持通过 `---` 分隔幻灯片，并将 `%%注释%%` 识别为演讲者备注。这意味着你无需在 PowerPoint 或 Keynote 中重新录入内容，只需在 Vault 中正常写作，即可直接用于正式展示，彻底解决了“写完文稿再手动做 PPT”的重复劳动问题。

典型场景包括学术报告或技术分享。例如，你在笔记中撰写了关于某项研究的论述，并插入了 `[[marsh2024]]` 这样的引用链接。按下“Present”后，外部屏幕显示包含完整参考文献的幻灯片，而你的笔记本屏幕则显示隐藏的演讲备注和下一张幻灯片预览。这种双屏模式让你能专注于观众，同时随时查看提词，非常适合需要严谨引用格式的场合。

相比通用幻灯片软件，其最大特色是“引用即链接”。若配合 Zotero 和 Better BibTeX，文献库更新后，幻灯片中的引用会自动同步，无需手动维护参考文献列表。此外，它支持自定义 CSS 模板，可适配不同场合的视觉风格，且预览模式会标记内容溢出的幻灯片，帮助你在演讲前发现排版问题。这种与笔记库深度集成的能力，是独立演示工具无法比拟的。

使用前需注意，该插件仅支持桌面端，且依赖 Pandoc（若未安装，首次使用时会提示下载内置版本）。若未配置 `.bib` 文献库，链接将仅显示为纯文本，失去引用优势。它不适合需要复杂动画、视频嵌入或团队协作编辑的场景，主要服务于以文本和静态图片为主的个人演讲。若你的演示核心是动态交互或高频视觉特效，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


