---
uid: 1796981882161001
title: "Obsidian 插件：Riverbed"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "将你保存的 Riverbed 捕获内容同步到仓库中，作为 Markdown 笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Riverbed

> [!Note] 插件名片
> - 插件名称：Riverbed
> - 插件作者：Nick Vogel
> - 插件说明：将你保存的 Riverbed 捕获内容同步到仓库中，作为 Markdown 笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nick-vogel/obsidian-riverbed)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?riverbed)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nick-vogel/obsidian-riverbed/master/README.md)



## 概述

Riverbed 插件充当 Obsidian 与 Riverbed 阅读器之间的桥梁，核心功能是将你在 Riverbed 中保存的网页内容同步为 Markdown 笔记。它通过轮询 Riverbed 的“发件箱”接口，将捕获的内容写入你指定的 Obsidian 文件夹，并向服务端确认接收状态，从而确保每条内容只被同步一次。笔记格式完全遵循你在 Riverbed 中设置的捕获模板，无需额外转换即可融入现有的笔记工作流。

典型场景包括构建个人知识库或管理待读清单。例如，你可以将日常浏览时保存的文章自动同步到 `inbox` 文件夹，稍后在 Obsidian 中整理归档；或者将研究资料同步到 `research/notes` 子目录，配合双链功能进行深度加工。由于内容以 Markdown 形式落地，你可以直接利用 Obsidian 的搜索、标签和图谱功能对这批外部信息进行二次创作和管理。

相比其他仅做单向导入的工具，Riverbed 的特色在于其“确认机制”和模板保真度。它在写入本地笔记后会向 Riverbed 报告成功，避免重复下载；同时，笔记内容严格保持你在 Riverbed 端渲染后的样式，这意味着你在网页阅读器里配置的字体、结构等细节会完整保留。此外，该插件支持自托管实例，且网络通信仅限于你配置的 Base URL，不收集任何遥测数据，隐私性较好。

使用前需注意，该插件依赖 Riverbed 账户及 API Token，且 Token 与特定实例绑定，自托管与官方实例的 Token 不可混用。它不适合需要实时同步的场景，因为同步是基于时间间隔的（默认 15 分钟），存在一定延迟。如果你不打算使用 Riverbed 作为阅读或捕获入口，或者需要插件直接抓取网页而非从 Riverbed 同步，那么此插件并非合适选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


