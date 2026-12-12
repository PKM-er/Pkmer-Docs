---
uid: 1796981861841002
title: "Obsidian 插件：Link Rot Checker"
tags: ["模板与链接处理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "找出笔记里那些已经失效的网页链接，看看哪些笔记用到了它们，然后一键把死链替换成 Wayback Machine 的存档版本。- 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Link Rot Checker

> [!Note] 插件名片
> - 插件名称：Link Rot Checker
> - 插件作者：Atlas Creative
> - 插件说明：找出笔记里那些已经失效的网页链接，看看哪些笔记用到了它们，然后一键把死链替换成 Wayback Machine 的存档版本。- 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['模板与链接处理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bzucker4/obsidian-link-rot-checker)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?link-rot-checker)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bzucker4/obsidian-link-rot-checker/master/README.md)



## 概述

Link Rot Checker 专门解决笔记中外部网页链接失效的问题。它能自动扫描库内所有 Markdown 链接、图片、自动链接及 HTML 属性中的 URL，检测哪些页面已返回 404、域名消失或服务器报错。核心功能在于不仅列出失效链接及其所在笔记，还能一键从互联网档案馆（Wayback Machine）获取该链接的存档副本，并直接替换原链接，确保你保存的资料依然可访问。

想象你两年前在读书笔记中保存了一个项目文档链接，如今该网站已关闭。运行检查后，插件会显示该链接失效，并提示存在存档版本。你只需点击“使用存档副本”，所有引用该链接的笔记都会自动更新为 Wayback Machine 的地址。类似地，当你整理旧资料列表时，它能快速筛出那些指向停放域名或超时未响应的死链，让你无需逐个手动打开浏览器验证。

与仅检测内部标题链接的插件不同，它专注于库外网络链接，并具备智能去重能力：同一 URL 在 30 篇笔记中出现也只检查一次，且正常链接默认 7 天内不重复检测，大幅节省时间。此外，它支持精细化的忽略规则，可跳过特定域名、文件夹或单个链接，还能区分“无法验证”（如网站屏蔽自动化访问）与真正失效的情况，避免误报。

需要注意的是，检查过程会向目标网站发送请求，对方可见你的 IP 地址，因此不建议对敏感或私人服务器链接使用此功能。若你主要处理库内内部链接，或完全不需要网页存档替换功能，此插件可能并非必需。另外，它不会自动修改笔记，只有在你明确点击“使用”时才会更改内容，适合希望保留最终决定权的用户。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


