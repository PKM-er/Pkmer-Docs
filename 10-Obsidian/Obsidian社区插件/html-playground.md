---
uid: 1796981856527000
title: "Obsidian 插件：HTML Playground"
tags: ["编程与脚本", "效率工具", "自定义命令", "obsidian插件"]
description: "在沙盒环境中，直接从你的仓库里运行实时的 HTML、CSS 和 JavaScript 应用，并通过经过验证的桥接机制与你的笔记进行交互。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：HTML Playground

> [!Note] 插件名片
> - 插件名称：HTML Playground
> - 插件作者：Anthirayas
> - 插件说明：在沙盒环境中，直接从你的仓库里运行实时的 HTML、CSS 和 JavaScript 应用，并通过经过验证的桥接机制与你的笔记进行交互。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['编程与脚本', '效率工具', '自定义命令', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jrayas/obsidian-html-playground)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?html-playground)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jrayas/obsidian-html-playground/master/README.md)



## 概述

HTML Playground 允许你在 Obsidian 库中直接运行由 HTML、CSS 和 JavaScript 编写的小型应用。与仅展示静态网页不同，它通过一个经过严格验证的桥接层，让应用能够安全地读取笔记、列出文件、编辑 Front Matter 甚至响应笔记变更。所有应用都在无网络访问的沙箱中运行，确保你的数据不会意外泄露或受到外部干扰。

想象一下，你可以创建一个自定义的“任务仪表盘”应用，嵌入在每日笔记中，自动汇总待办事项并允许你通过点击直接标记完成；或者构建一个“文献管理助手”，在侧边栏实时显示当前打开笔记的元数据，并允许你快速更新标签。这些应用既可以独立在标签页中打开，也可以像代码块一样嵌入到任何笔记中，实现笔记与交互工具的无缝融合。

相比同类插件，其核心优势在于精细的权限控制与可追溯性。你可以通过 `manifest.json` 精确指定应用可访问的文件夹和操作类型，未声明的权限会被直接拒绝。此外，插件会自动保存应用修改前的快照，并提供完整的写入日志，让你随时查看应用做了什么、尝试了什么，甚至一键回滚错误操作，彻底解决了“黑盒修改”带来的不安全感。

使用前需注意，若应用涉及移动或重命名笔记，必须开启 Obsidian 的“自动更新内部链接”设置，否则相关操作会被拒绝以防止链接断裂。该插件不适合需要实时联网获取外部数据（如天气 API）的场景，因为默认禁止所有网络请求，除非你手动配置域名白名单。它专为本地化、离线且注重隐私的笔记自动化场景设计，而非用于开发复杂的 Web 服务。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


