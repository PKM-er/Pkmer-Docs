---
uid: 1796981853747000
title: "Obsidian 插件：Google Blogger Publisher"
tags: ["发布工具", "第三方工具集成", "图片与PDF", "obsidian插件"]
description: "将 Obsidian 笔记发布到 Google Blogger，表格和图片都能正常渲染。 - 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Google Blogger Publisher

> [!Note] 插件名片
> - 插件名称：Google Blogger Publisher
> - 插件作者：Giljae Joo
> - 插件说明：将 Obsidian 笔记发布到 Google Blogger，表格和图片都能正常渲染。 - 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/giljae/obsidian-google-blogger-publisher)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?google-blogger-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/giljae/obsidian-google-blogger-publisher/master/README.md)



## 概述

Google Blogger Publisher 专为解决 Obsidian 笔记发布到 Google Blogger 时的格式错乱问题而设计。它核心处理了 Blogger 主题缺乏表格样式导致的排版崩坏，通过自动注入内联样式确保表格边框、间距和对齐正常显示。同时，插件将本地图片直接转换为 Base64 数据 URI 嵌入，无需依赖外部图床即可在博客中正确展示图片，并支持 MathJax 数学公式渲染，保证复杂内容在发布后依然保持原貌。

典型使用场景包括撰写包含数据对比表格的技术博客，或分享带有本地截图的教程文章。例如，当你写了一篇包含 Markdown 表格和几张本地 PNG 截图的笔记时，直接通过插件发布，读者看到的将是带有清晰边框的表格和正常加载的图片，而不是杂乱无章的文本或失效链接。此外，它支持管理多个 Blogger 账号，你可以轻松在不同博客间切换发布目标，并选择将文章保存为草稿或直接上线。

相比其他发布插件，该工具最大的特色在于对“原生内容”的完整支持。它不依赖第三方服务存储图片，避免了链接失效风险，且自动适配 Blogger 的 API 限制：当笔记体积过大时，插件会逐步降低图片尺寸和质量直至符合发布要求，并在无法发布时明确提示。此外，它支持将发布后的 Post ID 写回笔记 Front Matter，实现再次发布时自动更新而非新建文章，极大地简化了内容迭代流程。

使用前需注意，该插件仅支持桌面端 Obsidian，且需要用户在 Google Cloud Console 中手动创建 OAuth2 客户端凭据并完成授权配置，有一定的初始设置门槛。它不适合需要完全自动化、零配置发布的用户，也不支持移动端同步发布。如果你的博客内容极少涉及表格或本地图片，或者你更倾向于使用支持移动端发布的其他平台，此插件可能并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


