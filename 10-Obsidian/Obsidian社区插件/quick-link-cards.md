---
uid: 1796981879996001
title: "Obsidian 插件：Quick Link Cards"
tags: ["模板与链接处理", "界面优化", "效率工具", "obsidian插件"]
description: "将单独成行的链接转换为预览卡片，显示网站图片、标题和描述。你可以从卡片中编辑、打开或复制链接。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Quick Link Cards

> [!Note] 插件名片
> - 插件名称：Quick Link Cards
> - 插件作者：gooozmen
> - 插件说明：将单独成行的链接转换为预览卡片，显示网站图片、标题和描述。你可以从卡片中编辑、打开或复制链接。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/gooozmen/quick-link-cards)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?quick-link-cards)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/gooozmen/quick-link-cards/master/README.md)



## 概述

Quick Link Cards 将笔记中独占一行的链接自动转换为包含网站预览图、标题及描述的富文本卡片。它支持在实时预览、阅读视图及 Canvas 画布中显示，并提供编辑源码、在浏览器打开或复制链接三个快捷操作。该插件旨在解决纯文本链接缺乏视觉上下文的问题，让你无需点击即可快速判断链接内容，同时保持笔记结构的整洁。

想象你正在整理一份包含大量参考资料的笔记，其中有一行是 YouTube 视频链接，另一行是某篇深度文章。启用插件后，这两行链接会立即变为带有缩略图和摘要的卡片。你可以直接通过卡片上的按钮打开视频或复制文章链接，而不必手动选中并复制那串长长的 URL。在 Canvas 中，链接节点也会变成卡片，方便你在白板模式下直观地浏览和整理信息源。

相比同类插件，Quick Link Cards 具备极强的图片抓取能力，能从 Open Graph、JSON-LD 甚至视频海报中提取预览图，并针对 YouTube、Instagram 等平台做了特殊处理。它还能自动清除链接中的追踪参数（如 utm_），并支持多种显示模式。此外，插件对编码格式兼容性好，能正确显示不同语言网站的标题，且支持在光标到达时保持卡片稳定或折叠为文本，避免了阅读时的视觉干扰。

使用前需注意，只有独占一行的链接才会被转换，嵌入在段落、列表或代码块中的链接不受影响。该插件仅请求笔记中当前可见链接的数据，且数据仅保存在内存中，关闭 Obsidian 后即清除，隐私性较好。但它不适合需要离线查看所有链接详情的场景，因为预览图依赖网络请求；若你极度介意任何外部数据交互，可关闭图标并选择极简模式以减少请求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


