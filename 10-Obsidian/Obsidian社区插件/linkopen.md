---
uid: 1796981861980001
title: "Obsidian 插件：LinkOpen"
tags: ["模板与链接处理", "效率工具", "第三方工具集成", "obsidian插件"]
description: "复制链接：打开指向当前笔记、标题或块内容的链接。该链接为 HTTPS 格式，因此在 Notion、Slack、GitHub 和 Gmail 中均可正常点击。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：LinkOpen

> [!Note] 插件名片
> - 插件名称：LinkOpen
> - 插件作者：Vladyslav Hrytsenko
> - 插件说明：复制链接：打开指向当前笔记、标题或块内容的链接。该链接为 HTTPS 格式，因此在 Notion、Slack、GitHub 和 Gmail 中均可正常点击。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '效率工具', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/inlife/obsidian-linkopen)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?linkopen)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/inlife/obsidian-linkopen/master/README.md)



## 概述

LinkOpen 旨在解决 Obsidian 原生 `obsidian://` 链接在外部平台失效的痛点。它通过调用 LinkOpen 服务，将本地笔记、标题或特定代码块链接转换为标准的 HTTPS 链接。这种链接格式通用性强，能够直接粘贴至 Notion、Slack、GitHub 或 Gmail 等环境并保持可点击状态，点击后会引导浏览器唤起本地的 Obsidian 应用并定位到指定位置。

典型场景包括跨平台协作与内容分享。例如，你在 GitHub Issue 中讨论某个笔记章节时，可以直接复制该标题的 LinkOpen 链接，协作者点击即可在本地 Obsidian 中打开对应段落；或者在 Slack 中分享笔记片段时，接收者无需安装 Obsidian 也能看到链接标题，安装后则能直接跳转至具体位置，极大提升了沟通效率。

相比仅生成本地 URI 的插件，LinkOpen 的核心优势在于其生成的链接具备互联网通用性，解决了原生链接在网页端“死链”的问题。此外，插件本身不发起任何网络请求，仅在复制时写入剪贴板，且支持配置链接打开模式（直接唤起或显示确认页）及复制格式（纯链接或 Markdown 格式），兼顾了隐私与使用习惯。

使用前需注意，链接中包含库名、笔记路径及 ID 信息，虽经编码但未加密，任何持有链接者均可读取，故不宜分享敏感笔记。此外，链接生效的前提是接收者拥有同名库且笔记路径一致，若对方未同步该库或路径不同，链接将无法打开。因此，它不适合用于向完全无 Obsidian 环境或库结构不同的用户分享内容，仅适用于已同步库的协作场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


