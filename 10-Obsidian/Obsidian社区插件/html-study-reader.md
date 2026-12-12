---
uid: 1796981856564000
title: "Obsidian 插件：HTML Reader and Editor"
tags: ["编辑工具", "文字处理", "效率工具", "obsidian插件"]
description: "读取并编辑本地 HTML，高亮文本，添加笔记，并可选择将段落变更同步到 Markdown。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HTML Reader and Editor

> [!Note] 插件名片
> - 插件名称：HTML Reader and Editor
> - 插件作者：Vop
> - 插件说明：读取并编辑本地 HTML，高亮文本，添加笔记，并可选择将段落变更同步到 Markdown。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '文字处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/632764752j-png/Obsidian-html-study-reader)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?html-study-reader)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/632764752j-png/Obsidian-html-study-reader/master/README.md)



## 概述

HTML Reader and Editor 允许你在 Obsidian 中直接打开并阅读本地 HTML 文件，无需依赖浏览器。它内置了独立的渲染引擎，支持高亮标记、添加个人笔记，并能在编辑纯文本段落时，将修改同步到对应的 Markdown 笔记中。这种“阅读+编辑+同步”的一体化设计，让你无需在浏览器和笔记软件之间频繁切换，即可对网页内容进行深度加工。

典型场景包括阅读长篇技术文档或电子书。例如，你可以打开一个 HTML 格式的教程，用不同颜色高亮关键概念，并在侧边栏记录自己的理解。另一个场景是维护本地生成的报告，你可以直接在 HTML 视图中修改某个段落的文字，确认无误后一键同步到同名的 Markdown 文件，确保两个版本的内容保持一致，避免手动复制粘贴带来的格式错乱。

相比其他仅用于阅读的插件，该插件的核心特色在于“原位编辑”与“双向同步”能力。它允许你在保持 HTML 结构不变的前提下，精准修改特定段落，并可选择是否将这些更改同步至 Markdown。此外，它具备完善的备份与恢复机制，能保存历史快照，防止误操作导致数据丢失。对于从旧版 HTML Study Reader 升级的用户，原有的高亮、笔记及版本历史均能无缝保留，无需重新配置。

使用前需注意，该插件仅支持静态 HTML 内容，JavaScript、表单提交及远程资源会被屏蔽，因此无法运行动态网页应用。同步功能要求 HTML 与 Markdown 文件具有匹配的标题结构，且仅支持简单的纯文本段落，复杂嵌套格式无法同步。此外，插件数据存储在 Vault 内部，若使用云同步服务，请确保备份文件也被同步，以防数据不一致。它不适合需要在线协作或处理复杂交互式网页的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


