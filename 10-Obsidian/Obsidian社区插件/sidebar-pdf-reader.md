---
uid: 1796981885511003
title: "Obsidian 插件：Sidebar PDF Reader"
tags: ["图片与PDF", "界面优化", "效率工具", "obsidian插件"]
description: "在右侧边栏阅读 PDF 文件，支持缩放、页面导航和连续滚动。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Sidebar PDF Reader

> [!Note] 插件名片
> - 插件名称：Sidebar PDF Reader
> - 插件作者：because
> - 插件说明：在右侧边栏阅读 PDF 文件，支持缩放、页面导航和连续滚动。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['图片与PDF', '界面优化', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/because66666/sidebar-pdf-reader)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?sidebar-pdf-reader)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/because66666/sidebar-pdf-reader/master/README.md)



## 概述

Sidebar PDF Reader 将 PDF 阅读功能集成到 Obsidian 右侧边栏，核心提供连续滚动翻页、50% 至 400% 的灵活缩放以及页码快速跳转。它支持通过系统选择器、库内搜索、拖拽或右键菜单等多种方式打开文档，并能在高分屏下保持文字清晰，让笔记与参考资料能在同一视窗内并行处理。

典型场景如撰写论文时，左侧编辑文献综述，右侧边栏同步查阅参考文献 PDF，无需切换窗口即可对照引用；或整理资料时，将扫描版文档拖入侧边栏，通过滚动快速浏览关键页码并调整缩放以看清细节。

相比其他插件，该工具利用 Obsidian 内置引擎实现轻量化，构建后仅约 30 KB。其特色在于“页面虚拟化”技术，仅渲染视口附近页面以节省内存，适合阅读长文档。此外，它具备强大的状态恢复能力，重启 Obsidian 后能按绝对路径自动找回上次打开的库内或库外 PDF，并精确恢复页码与缩放比例，极大提升了工作流的连贯性。

需注意，该插件目前仅支持页面绘制，无法选中、复制文字或搜索内容，也不支持加密 PDF 的密码输入。如果你需要深度提取 PDF 文本进行双向链接或全文检索，此插件并不适合。此外，移动端功能尚未完全验证，建议主要在桌面端使用，且单个侧边栏仅能同时维护一个 PDF 文档。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


