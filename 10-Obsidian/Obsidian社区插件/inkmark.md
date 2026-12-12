---
uid: 1796981857919000
title: "Obsidian 插件：InkMark"
tags: ["样式与美化", "文字处理", "自动化与AI", "obsidian插件"]
description: "在笔记旁边添加下划线批注，并可选启用本地 API 以支持 AI 功能。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：InkMark

> [!Note] 插件名片
> - 插件名称：InkMark
> - 插件作者：lichuanshi
> - 插件说明：在笔记旁边添加下划线批注，并可选启用本地 API 以支持 AI 功能。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '文字处理', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/lee-coderr/inkmark)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?inkmark)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/lee-coderr/inkmark/master/README.md)



## 概述

InkMark 专为解决 Obsidian 中批注与正文混杂的痛点，提供独立的下划线批注功能。它允许用户在笔记旁添加彩色高亮和文字评论，所有数据均存储在插件数据文件夹中，完全不会修改或重写原始笔记文件。这种“旁路存储”机制确保了笔记内容的纯净性，同时支持通过本地 API 接口让 AI 读取批注并标记完成状态，实现了人机协作的新模式。

想象一下，当你阅读长篇文献或进行代码审查时，只需选中文字即可快速添加不同颜色的标记和详细备注，无需担心污染正文。例如，在整理会议记录时，你可以用红色下划线标记待办事项，用蓝色标记关键结论，并通过侧边栏面板统一筛选、回复或跳转回原文位置。这种工作流让重点一目了然，且随时可以清理批注而不影响笔记本身。

与常见的行内注释插件不同，InkMark 的核心特色在于其“非侵入性”和“AI 就绪”能力。它不依赖 Markdown 语法，避免了格式冲突，且内置的本地 HTTP 服务（仅监听 127.0.0.1）允许 AI 代理安全地访问批注数据。此外，插件默认提供英文界面，但可在设置中轻松切换为简体中文，降低了语言门槛，适合习惯中文操作的用户。

需要注意的是，InkMark 仅支持桌面版 Obsidian，移动端无法使用。如果你的需求是直接在笔记正文中插入可编辑的注释块，或者需要多人实时协同编辑批注，该插件可能不适合你。此外，使用本地 API 功能时，请务必妥善保管设置中生成的 Token，切勿将其提交至 Git 仓库或分享给他人，以确保数据安全。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


