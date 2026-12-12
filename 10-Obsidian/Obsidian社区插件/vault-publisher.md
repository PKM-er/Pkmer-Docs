---
uid: 1796981894309001
title: "Obsidian 插件：Vault Publisher"
tags: ["发布工具", "效率工具", "文件管理", "obsidian插件"]
description: "把你的仓库发布成静态网站，由 Obsidian 直接渲染，所以 Dataview、Bases 和 Mermaid 的输出都能完整保留。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vault Publisher

> [!Note] 插件名片
> - 插件名称：Vault Publisher
> - 插件作者：notenerd
> - 插件说明：把你的仓库发布成静态网站，由 Obsidian 直接渲染，所以 Dataview、Bases 和 Mermaid 的输出都能完整保留。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['发布工具', '效率工具', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/notenerdofficial/vault-publisher)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vault-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/notenerdofficial/vault-publisher/master/README.md)



## 概述

Vault Publisher 将你的 Obsidian 库发布为静态网站，其核心优势在于直接调用 Obsidian 自身的渲染引擎。这意味着 Dataview、Bases 和 Mermaid 等插件生成的动态内容能够完整保留，无需在外部重新实现或依赖复杂的静态站点生成器。你只需在桌面端运行 Obsidian，插件即可将笔记序列化为静态 HTML，确保读者看到的正是你在应用内看到的最终效果，避免了传统导出工具中常见的功能缺失或格式错乱问题。

想象一下，你维护着一个包含大量数据视图的个人知识库。使用传统导出工具，Dataview 表格可能变成纯文本或完全消失，但 Vault Publisher 能完整保留这些交互式视图。例如，你可以将包含 Bases 卡片视图的项目管理笔记发布出去，读者不仅能看到完整的卡片布局、封面图片和筛选结果，还能通过侧边栏的“Start here”列表快速定位到你标记为置顶的核心笔记，体验流畅且信息完整。

相比同类插件，Vault Publisher 的最大特色是解决了“动态内容静态化”的难题。它不依赖 GitHub Actions 或服务器端构建，而是通过 Git Data API 直接提交构建好的站点，这使其在受限网络环境中也能正常工作。此外，它对隐私保护尤为重视，内置机制会扫描渲染页面，防止未发布的笔记内容通过 Dataview 查询意外泄露，同时提供多种主题和明暗模式支持，让发布结果既专业又安全。

需要注意的是，该插件仅限桌面版 Obsidian 使用，且要求版本在 1.7.2 以上。由于发布过程依赖于正在运行的 Obsidian 实例，它不适合需要在服务器端自动重建或完全脱离 Obsidian 环境运行的场景。如果你的需求是简单的 Markdown 转 HTML，或者希望在不打开 Obsidian 的情况下通过 CI/CD 流水线自动部署，那么这款插件可能不是最佳选择，因为它的设计初衷是确保复杂插件生态下的内容保真度，而非追求极致的自动化构建速度。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


