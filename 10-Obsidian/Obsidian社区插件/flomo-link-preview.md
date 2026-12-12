---
uid: 1796981852526001
title: "Obsidian 插件：flomo Link Preview"
tags: ["第三方工具集成", "模板与链接处理", "效率工具", "obsidian插件"]
description: "预览私有 flomo 笔记链接，无需修改你的笔记。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：flomo Link Preview

> [!Note] 插件名片
> - 插件名称：flomo Link Preview
> - 插件作者：qiujv
> - 插件说明：预览私有 flomo 笔记链接，无需修改你的笔记。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/qiujv/obsidian_flomo_preview)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?flomo-link-preview)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/qiujv/obsidian_flomo_preview/master/README.md)



## 概述

flomo Link Preview 解决了在 Obsidian 中无法直接查看私有 flomo 笔记的问题。它允许你在阅读视图和实时预览中直接预览 flomo MEMO 链接的内容，而无需修改原始 Markdown 文本或创建额外的笔记文件。插件通过官方 MCP 服务获取数据，将远程笔记以卡片形式嵌入当前文档，让你在不离开 Obsidian 的情况下快速回顾 flomo 中的灵感片段。

典型场景包括在整理周记或项目复盘时，引用之前记录的 flomo 碎片。例如，你在写工作周报时，粘贴一条关于“用户反馈”的 flomo 链接，插件会立即在光标处展示该条目的正文和标签，方便你直接参考内容，而无需切换浏览器窗口。另一个场景是离线回顾，如果之前已缓存过某条笔记，即使断网也能查看其纯文本内容，确保关键信息随时可查。

相比其他同步类插件，该插件的核心特色是“只读预览”与“零侵入”。它不将 flomo 笔记同步为本地文件，避免了文件冲突和版本管理混乱，适合只想快速查阅而不想维护大量本地副本的用户。此外，它利用 Obsidian 的 Secret Storage 管理 Token，安全性较高，且仅调用读取接口，不执行远程 HTML，保障了本地环境的安全。

使用本插件前需注意，它强制要求 flomo PRO 或 MAX 会员，免费用户无法使用官方 MCP 服务。界面目前仅支持中文。缓存数据以明文形式存储在插件数据文件中，若你极度介意隐私，需定期手动清除缓存或注意备份策略。此外，插件不支持附件预览，且源码模式下不显示卡片，因此不适合需要深度编辑 flomo 内容或依赖附件展示的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


