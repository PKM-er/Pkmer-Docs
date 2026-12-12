---
uid: 1796981845700001
title: "Obsidian 插件：BetterHTMLReader"
tags: ["样式与美化", "编程与脚本", "安全与隐私", "界面优化", "obsidian插件"]
description: "在安全的沙盒 iframe 中渲染 .html 文件和 htmlrender 代码块，完整支持 CSS 和 JavaScript。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：BetterHTMLReader

> [!Note] 插件名片
> - 插件名称：BetterHTMLReader
> - 插件作者：Bartłomiej Komendarczuk
> - 插件说明：在安全的沙盒 iframe 中渲染 .html 文件和 htmlrender 代码块，完整支持 CSS 和 JavaScript。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['样式与美化', '编程与脚本', '安全与隐私', '界面优化', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/belluu/BetterHTMLReaderObsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?better-html-reader)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/belluu/BetterHTMLReaderObsidian/master/README.md)



## 概述

BetterHTMLReader 旨在解决 Obsidian 无法原生渲染 HTML 文件及代码块的问题。它允许用户直接在笔记应用中打开 `.html` 或 `.htm` 文件，并在笔记内通过 `htmlrender` 代码块嵌入交互式 HTML 内容。该插件完整支持 CSS 样式与 JavaScript 脚本，使静态网页或动态交互组件能以接近浏览器原生的效果呈现，而非显示为原始代码或空白页面。

典型使用场景包括在知识库中嵌入交互式数据可视化图表或动态表单。例如，你可以在笔记中插入一段包含按钮和点击事件的 HTML 代码，直接测试其交互逻辑；或者将本地保存的网页报告直接作为附件打开，查看其完整的排版与脚本效果。此外，插件支持解析相对于当前文件路径的本地 CSS、JS 和图片资源，使得构建基于本地文件的复杂 HTML 页面成为可能。

相比其他仅支持静态渲染的插件，BetterHTMLReader 的核心特色在于其安全沙箱机制。它利用受限的 iframe 环境运行脚本，确保页面内的 JavaScript 无法访问 Obsidian 的核心 API、你的笔记库或其他隐私数据。同时，插件支持远程资源加载，意味着你可以引用 CDN 库或调用 Web API，实现了离线本地资源与在线远程资源的混合使用，兼顾了灵活性与安全性。

使用前需注意，该插件将 HTML 文件视为只读内容，若需修改代码请在外部编辑器中进行。由于沙箱限制，页面脚本无法使用 `localStorage`、Cookie 或获取本地 Vault 文件，且不支持通过 `![[file.html]]` 方式嵌入，必须使用 `htmlrender` 代码块。此外，虽然插件阻止了本地资源泄露，但远程脚本仍可能加载追踪器或恶意内容，因此请务必仅打开来自可信来源的 HTML 文件，避免潜在的安全风险。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


