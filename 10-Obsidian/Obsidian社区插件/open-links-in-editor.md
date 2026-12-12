---
uid: 1796981876002000
title: "Obsidian 插件：Open Links in Editor"
tags: ["模板与链接处理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "让笔记和插件视图中的 file:// 链接、#L 行号跳转、内联代码路径以及网页链接变得可点击，并能在你的代码编辑器或浏览器中打开。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Open Links in Editor

> [!Note] 插件名片
> - 插件名称：Open Links in Editor
> - 插件作者：yueliang
> - 插件说明：让笔记和插件视图中的 file:// 链接、#L 行号跳转、内联代码路径以及网页链接变得可点击，并能在你的代码编辑器或浏览器中打开。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cassieliang6709/obsidian-open-in-editor)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?open-links-in-editor)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cassieliang6709/obsidian-open-in-editor/master/README.md)



## 概述

Open Links in Editor 旨在解决在 Obsidian 中点击本地文件链接失效的问题，核心功能是将笔记及第三方插件视图中的各类链接转化为可点击状态。它支持 `file://` 协议、带行号的片段跳转、内联代码路径以及普通网络链接，点击后可直接在你的代码编辑器或浏览器中打开对应内容，无需手动复制粘贴路径。

典型场景包括使用 AI 编程助手时，直接点击聊天面板中生成的本地文件链接，即可在 VS Code 等编辑器中精准定位到指定行；或者在笔记中引用服务器上的绝对路径文件，点击后不再创建损坏的新笔记，而是直接在系统中打开该文件，提升了跨工具协作的效率。

相比同类插件，它的特色在于通过窗口捕获阶段拦截点击事件，无需修改其他插件代码即可生效，解决了 Obsidian 1.15.1 版本中 `#L` 片段解析错误以及操作系统默认处理器无法识别代码编辑器的问题。此外，它支持 VS Code、Cursor、Zed 等多种主流编辑器，并智能区分内联代码中的有效路径与普通文本，避免误触。

使用前需注意，该插件主要服务于本地文件和网络链接的跳转，若你的需求仅是 Obsidian 内部笔记间的标准双向链接跳转，则无需安装此插件。同时，内联代码路径的点击功能在实时预览模式下需配合 `Cmd/Ctrl` 键使用，且仅当路径在磁盘上真实存在或为有效 URL 时才会激活，普通代码片段会被自动忽略。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


