---
uid: 1796981846707003
title: "Obsidian 插件：Chat to Markdown"
tags: ["第三方工具集成", "自动化与AI", "编辑工具", "obsidian插件"]
description: "在笔记中运行由“Chat to Markdown”浏览器扩展保存的页面，处理其中的 AI 对话内容（包括交互式回答、生成物、仪表盘），并在编辑时将同步标记显示为低调的标签。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Chat to Markdown

> [!Note] 插件名片
> - 插件名称：Chat to Markdown
> - 插件作者：Artyom Shimanski
> - 插件说明：在笔记中运行由“Chat to Markdown”浏览器扩展保存的页面，处理其中的 AI 对话内容（包括交互式回答、生成物、仪表盘），并在编辑时将同步标记显示为低调的标签。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '自动化与AI', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/artyomshimanski/obsidian-chat-to-markdown)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chat-to-markdown)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/artyomshimanski/obsidian-chat-to-markdown/master/README.md)



## 概述

Chat to Markdown 插件旨在解决 Obsidian 中无法直接运行浏览器扩展保存的交互式网页问题。它能让由 Chat to Markdown 扩展保存的 AI 对话页面（如 ChatGPT 回答、Claude 制品或仪表盘）直接在笔记内渲染并运行，而不是仅显示为一个静态的文件卡片。同时，插件会在编辑时将同步标记转化为安静的小标签，避免干扰阅读体验，且不会修改任何文件内容。

典型场景包括：当你保存了一个包含动态图表的 AI 分析结果时，插件能将其作为交互式页面嵌入笔记，你可以直接在 Obsidian 中操作图表，无需切换浏览器；或者在编辑长文时，原本杂乱的 HTML 注释标记会变成简洁的标签，让你清楚知道哪段内容对应哪个同步块，光标悬停即可查看原文，保持编辑界面的整洁。

相比其他插件，其最大特色在于“沙箱隔离”与“无侵入性”。所有嵌入的 HTML 页面都在受限环境中运行，无法访问你的笔记库、Obsidian 设置或本地存储，确保了安全性。此外，插件没有设置项和命令，启用即生效，关闭即恢复原状。它还能智能处理阅读视图，若页面无法渲染，会自动展开纯文本版本，确保信息不丢失。

使用前需注意，该插件仅能读取笔记中嵌入的 `.html` 文件，不处理库外文件。若页面引用了外部网络资源（如字体或图片），加载时会发起网络请求。它不适合需要完全离线运行复杂网页的场景，也不适合那些希望插件能修改或同步笔记内容的用户，因为它只负责“展示”，绝不“写入”。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


