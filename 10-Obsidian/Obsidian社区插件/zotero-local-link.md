---
uid: 1796981897700000
title: "Obsidian 插件：Zotero Local Link"
tags: ["zotero", "第三方工具集成", "搜索与排序", "学术与科研", "obsidian插件"]
description: "搜索你本地的 Zotero 库，并插入文献链接。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Zotero Local Link

> [!Note] 插件名片
> - 插件名称：Zotero Local Link
> - 插件作者：Jeff Parks
> - 插件说明：搜索你本地的 Zotero 库，并插入文献链接。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['zotero', '第三方工具集成', '搜索与排序', '学术与科研', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jeffreyparks/zotero-local-link)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?zotero-local-link)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jeffreyparks/zotero-local-link/master/README.md)



## 概述

Zotero Local Link 旨在解决写作时频繁切换窗口查找文献的痛点，允许用户直接在 Obsidian 笔记中搜索本地 Zotero 文献库并插入可点击的链接。它利用 Zotero 7 及以上版本自带的本地 API，无需配置账号、API 密钥或安装 Better BibTeX 等第三方插件。所有数据交互仅发生在本地，搜索结果实时反映当前库内状态，确保引用的准确性与便捷性。

典型场景如撰写综述时，输入命令后键入“作者 年份 关键词”即可快速定位文献。选中条目后，插件会在光标处生成标准 Markdown 链接；若事先选中了部分文字，该文字将作为链接显示文本，方便在句中直接嵌入引用。点击链接即可在 Zotero 中打开对应条目，实现从笔记到文献管理器的无缝跳转。

相比其他功能繁复的 Zotero 插件，本插件主打轻量与隐私。它不收集任何数据，不向外部服务发送请求，彻底杜绝隐私泄露风险。其核心优势在于极简依赖，仅依赖 Zotero 本地 API，避免了复杂配置带来的兼容性问题。此外，插件支持自定义链接模板，用户可灵活调整引用格式，满足不同的排版需求。

使用前需确保 Zotero 7 或更高版本正在运行，并在 Zotero 设置中开启“允许其他应用程序通信”选项。该插件仅支持 Obsidian 桌面端，移动端因无法访问本地 API 而无法使用。目前仅支持搜索个人图书馆，暂不支持群组库。若追求自动导入笔记、生成文献笔记或复杂引用管理，此插件可能无法满足需求，建议搭配其他专业插件使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


