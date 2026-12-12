---
uid: 1796981861107000
title: "Obsidian 插件：Lecteur de conversations JSON"
tags: ["搜索与排序", "文件管理", "数据处理", "obsidian插件"]
description: "在带有搜索和大纲功能的阅读器中打开 ChatGPT 对话导出文件和 .chatlog 文件。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Lecteur de conversations JSON

> [!Note] 插件名片
> - 插件名称：Lecteur de conversations JSON
> - 插件作者：densencore
> - 插件说明：在带有搜索和大纲功能的阅读器中打开 ChatGPT 对话导出文件和 .chatlog 文件。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['搜索与排序', '文件管理', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/densencore2/lecture-conversations-json)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?lecture-conversations-json)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/densencore2/lecture-conversations-json/master/README.md)



## 概述

Lecteur de conversations JSON 将 ChatGPT 导出的 JSON 文件转化为 Obsidian 原生可读的 `.chatlog` 格式，解决大段对话记录难以在笔记软件中直接浏览的问题。核心功能是在阅读视图中完整还原对话内容，支持搜索、大纲导航及单条消息复制，让用户无需离开 Obsidian 即可查阅历史对话。

典型场景如整理长期项目中的 AI 辅助记录：将某次复杂代码调试的完整对话导出后，重命名为 `.chatlog` 文件放入仓库，即可在侧边栏直接打开，通过大纲快速定位特定代码片段或解释，利用搜索功能查找特定报错信息，并一键复制所需代码块到笔记中。

相比其他仅能预览文本的插件，它深度解析了 ChatGPT Exporter v6.18.0 格式，完整保留 Markdown、表格、代码块及数学公式，并支持多对话历史选择及图谱分支展开。所有操作均离线完成，不依赖网络或账户，确保数据隐私，且能智能处理 ZIP 压缩包及远程图片引用，显示为图注或附件提示。

使用前需确保导出文件来自 ChatGPT Exporter 工具，若为 ZIP 格式需先解压。该插件不适合需要编辑对话内容或同步至云端的需求，仅作为只读阅读器使用。对于非 ChatGPT 导出的其他 JSON 格式对话记录，可能无法正确解析显示。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


