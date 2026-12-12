---
uid: 1796981860333000
title: "Obsidian 插件：LAN Share"
tags: ["社交与社区", "发布工具", "图表与可视化", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LAN Share

> [!Note] 插件名片
> - 插件名称：LAN Share
> - 插件作者：uuyisen
> - 插件说明：
> - 插件分类：['社交与社区', '发布工具', '图表与可视化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/uuyisen/obsidian-lan-share)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lan-share)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/uuyisen/obsidian-lan-share/master/README.md)



## 概述

LAN Share 旨在解决 Obsidian 笔记在局域网内快速分享的需求。它允许用户通过浏览器链接让朋友以只读模式预览笔记，无需对方安装任何客户端。插件完整支持 Obsidian 核心渲染能力，包括标准 Markdown、双链、嵌入图片、Mermaid 图表及 Callout 等元素，确保接收方看到的排版与本地一致。

典型场景适用于团队内部知识同步或家庭共享。例如，你可以将一份包含复杂流程图的项目文档分享给同事，对方打开链接即可在浏览器中查看完整的 Mermaid 图表和双链跳转；或者分享一个包含多个子文件夹的目录，让家人浏览整个知识库结构，而无需传输原始文件。

相比其他分享工具，LAN Share 强调“零安装”与“强安全”。它采用三栏浏览布局（目录树、正文、大纲），移动端体验友好。安全方面，服务仅监听局域网，链接携带随机访问令牌，重置令牌可立即使所有旧链接失效。此外，服务器仅允许读取操作，无法下载源文件或修改笔记，且未明确分享的库内其他内容会返回 404，不暴露存在性。

使用前需注意，该插件仅限局域网环境，无法通过公网访问。服务默认不随 Obsidian 启动，需在设置中手动开启或配置自动启动。它不适合需要公网发布、协作编辑或离线访问的场景。若你的需求是向互联网公开博客或进行多人实时协同编辑，LAN Share 并非合适选择，因为它仅提供单向的、基于令牌控制的只读预览服务。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


