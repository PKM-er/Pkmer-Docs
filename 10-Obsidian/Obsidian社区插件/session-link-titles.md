---
uid: 1796981885140004
title: "Obsidian 插件：Session Link Titles"
tags: ["模板与链接处理", "编辑工具", "效率工具", "obsidian插件"]
description: "把粘贴的 URL 转成带标题的 Markdown 链接，遇到拒绝普通请求的网站时，会自动回退到浏览器会话模式。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Session Link Titles

> [!Note] 插件名片
> - 插件名称：Session Link Titles
> - 插件作者：kevin
> - 插件说明：把粘贴的 URL 转成带标题的 Markdown 链接，遇到拒绝普通请求的网站时，会自动回退到浏览器会话模式。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['模板与链接处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cantbeblank96/Session_Link_Titles)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?session-link-titles)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cantbeblank96/Session_Link_Titles/master/README.md)



## 概述

Session Link Titles 旨在解决 Obsidian 中粘贴链接后无法自动获取标题的痛点。该插件能将粘贴的单个或批量（最多20个）URL自动转换为带标题的 Markdown 链接。当常规 HTTP 请求因反爬虫机制失败时，它会调用 Obsidian 核心 Web 视图，利用现有的浏览器会话加载页面以提取标题，从而确保在知乎、Bilibili 等对普通请求限制严格的站点上也能顺利获取标题。

典型场景包括日常知识管理：当你从浏览器复制一篇知乎文章链接并粘贴到笔记中时，插件会自动将其转换为 `[文章标题](链接)` 格式，无需手动查找标题。若某网站要求登录才能显示标题，你只需在弹出的 Web 视图标签页中完成登录验证，插件即可成功抓取标题并关闭临时标签页，极大提升了整理网络资源时的效率。

与同类插件相比，其核心特色在于“浏览器会话回退”机制。不同于仅依赖静态 HTTP 请求的工具，它能复用已打开的匹配页面，或在必要时开启临时标签页，支持读取 Open Graph 及 HTML 标题，并自动解码 GBK 等旧式编码。此外，它具备五分钟的内存缓存和请求去重功能，避免重复加载。对于 Bilibili 用户，还可选用 Cookie 导入功能，将本地导出的 Cookie 文件注入 Web 视图以辅助通过验证，但需注意该功能仅针对 Bilibili 域名。

使用前请注意，该插件目前处于 Alpha 阶段，且依赖 Obsidian 内部未公开的 Web 视图接口，未来版本更新可能导致兼容性问题。它不适用于移动端或拖拽操作，也不适合需要完全离线或严格隔离隐私的场景，因为回退机制会真实加载网页脚本。若你主要处理纯文本粘贴、已有完整 Markdown 链接，或对浏览器会话安全有极高顾虑，建议谨慎评估。此外，插件不会修改现有 Markdown 链接，仅处理纯 URL，且失败时会还原原始 URL 而非报错。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


