---
uid: 1796981860236000
title: "Obsidian 插件：Koreader + Readest Sync"
tags: ["第三方工具集成", "数据处理", "效率工具", "obsidian插件"]
description: "将选中的 Readest 书籍和高亮内容同步到 Obsidian，并附带来自 Readest 和 Crosspoint 的阅读统计数据。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Koreader + Readest Sync

> [!Note] 插件名片
> - 插件名称：Koreader + Readest Sync
> - 插件作者：Ronirolling
> - 插件说明：将选中的 Readest 书籍和高亮内容同步到 Obsidian，并附带来自 Readest 和 Crosspoint 的阅读统计数据。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ronirolling/koreader-readest-sync)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?koreader-readest-sync)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ronirolling/koreader-readest-sync/master/README.md)



## 概述

Koreader + Readest Sync 专为解决多平台阅读数据分散的问题，核心功能是将 Readest 和 Crosspoint 中的指定书籍及高亮笔记同步至 Obsidian。它允许用户从完整的网络书库中精准筛选书籍，将每本书的笔记独立写入配置好的文件夹和 Markdown 文件。此外，插件还集成了阅读统计视图，提供周、月、年柱状图、年度热力图以及带封面的阅读日历，帮助用户直观回顾阅读历程。

典型使用场景包括整理碎片化阅读记录。例如，你在通勤时用 Readest 阅读电子书并标记重点，回家后通过插件将这些高亮同步到 Obsidian，形成结构化的个人知识库。另一个场景是追踪长期阅读习惯，通过统计视图查看每本书的具体阅读时长和每日分布，从而分析自己的阅读节奏，发现哪些时段最适合深度阅读。

相比同类插件，其特色在于支持三种笔记来源（Readest、KOReader via Crosspoint 或去重后的合并结果）和三种统计来源的灵活组合。笔记模板采用类似微信读书的风格，支持自定义高亮颜色、柔和背景色、时间戳及评论渲染，视觉体验更佳。同时，插件完全兼容桌面端和移动端（包括 iOS），采用 Web 兼容的网络请求和 MD5 算法，无需依赖 Node.js 或 Electron API，确保了跨平台的一致性。

使用前需注意，完整功能需要拥有 Readest 账号，若使用 Crosspoint 统计则需额外配置该服务。插件仅连接指定的远程服务以获取数据，不会上传你的笔记或库内容。它不适合那些希望完全离线同步、或不使用 Readest/Crosspoint 生态的用户。此外，由于涉及网络请求，弱网环境下同步速度可能受影响，且 `data.json` 包含本地设置，请勿将其提交到公共仓库。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


