---
uid: 1796981895408000
title: "Obsidian 插件：WebBat"
tags: ["第三方工具集成", "效率工具", "文字处理", "obsidian插件"]
description: "在笔记旁边开一个真正的 Chromium 浏览器：标签页、历史记录、书签、下载、页内查找、缩放，还能把网页剪藏成 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WebBat

> [!Note] 插件名片
> - 插件名称：WebBat
> - 插件作者：Isaac Friedenson
> - 插件说明：在笔记旁边开一个真正的 Chromium 浏览器：标签页、历史记录、书签、下载、页内查找、缩放，还能把网页剪藏成 Markdown 笔记。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '效率工具', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/ifriedenson/webbat)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?webbat)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/ifriedenson/webbat/master/README.md)



## 概述

WebBat 在 Obsidian 侧边栏中嵌入一个完整的 Chromium 浏览器，让你无需切换应用即可在笔记旁浏览网页。它提供标准浏览器功能，包括多标签页管理、历史记录、书签、下载中心、页内搜索、缩放控制，以及将网页内容直接剪贴为 Markdown 笔记的核心能力。

典型场景如：在撰写文献综述时，左侧打开论文 PDF 或网页原文，右侧直接阅读并高亮关键段落，随后一键将选中内容转为 Markdown 格式插入笔记；或在进行竞品分析时，同时打开多个产品官网标签页，利用书签栏快速切换，并将关键数据截图或文本直接存入 Vault。

相比同类插件，WebBat 使用独立的 WebContentsView 而非 iframe，因此能正常加载那些禁止嵌入的网站，并支持真正的浏览器会话历史导航。它具备强大的隐私与站点控制能力，如单站点强制夜间模式、屏蔽脚本或 Cookie，以及一次性隐私标签页。此外，它支持将页面文本转换为 Markdown 或保存为 PNG 图片，方便直接归档。

需注意该插件仅限桌面端使用，移动端不可用。其登录功能默认关闭，若开启则密码以明文形式存储在 Vault 中，无主密码保护，仅建议用于非敏感 Vault。另外，阅读模式依赖网页 HTML 结构提取，对于排版混乱的页面可能会丢失部分标题或说明文字，且搜索建议功能默认关闭，开启后会将输入内容发送至 DuckDuckGo。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


