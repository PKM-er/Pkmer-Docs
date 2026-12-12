---
uid: 1796981878692001
title: "Obsidian 插件：Podwise"
tags: ["第三方工具集成", "思维导图", "多媒体", "学习与教育", "obsidian插件"]
description: "将 Podwise 中的播客摘要、文字稿、思维导图和片段同步到你的仓库中。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Podwise

> [!Note] 插件名片
> - 插件名称：Podwise
> - 插件作者：HardHackerLabs
> - 插件说明：将 Podwise 中的播客摘要、文字稿、思维导图和片段同步到你的仓库中。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['第三方工具集成', '思维导图', '多媒体', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hardhackerlabs/obsidian-podwise-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?podwise)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hardhackerlabs/obsidian-podwise-plugin/master/README.md)



## 概述

Podwise 插件旨在解决播客内容难以沉淀到个人知识库的痛点，核心功能是将 Podwise 平台生成的播客摘要、大纲、思维导图、完整转录文本及精彩片段（Clips）自动同步至 Obsidian 仓库。它通过 AI 处理后的标准化 Markdown 文件，实现从音频到结构化笔记的无缝转化，支持桌面端与移动端的全平台覆盖。

典型使用场景包括：在通勤路上通过 Podwise 移动端将正在听的播客加入处理队列，待 AI 处理完成后，笔记会自动出现在 Obsidian 指定文件夹中，无需手动复制粘贴；或者在听到精彩片段时，直接在 Podwise 应用内一键导出该片段至 Obsidian，方便后续回顾与引用。这种“处理即同步”的模式极大地降低了知识管理的摩擦成本。

相比同类插件，Podwise 的最大特色在于其独特的去重机制，通过 `podwise_id` 标识确保更新或重新导出时，能精准定位并更新对应的笔记，即使笔记被移动或重命名也不会产生重复文件。此外，它采用原生 Vault API 写入标准 Markdown，完美兼容 Obsidian Sync、iCloud、Git 等任意同步方案，且不依赖系统分享面板，实现了更流畅的跨设备体验。

需要注意的是，使用此插件必须拥有付费的 Podwise 账户，这是连接和同步的前提条件。它主要服务于已经使用 Podwise 进行播客管理的用户，若你偏好完全离线处理音频，或希望使用其他播客转录服务，此插件可能并不适合。此外，它仅同步你在 Podwise 中明确排队的任务，不会自动抓取所有播客，需用户主动发起处理请求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


