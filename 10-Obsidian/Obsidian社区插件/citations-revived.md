---
uid: 1796981846936010
title: "Obsidian 插件：Citations Revived"
tags: ["学术与科研", "zotero", "第三方工具集成", "效率工具", "obsidian插件"]
description: "搜索你的 Zotero / BibLaTeX / CSL-JSON 参考文献库，插入引用和链接，并创建文献笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Citations Revived

> [!Note] 插件名片
> - 插件名称：Citations Revived
> - 插件作者：Tamas Kovacs
> - 插件说明：搜索你的 Zotero / BibLaTeX / CSL-JSON 参考文献库，插入引用和链接，并创建文献笔记。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学术与科研', 'zotero', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kreeedit/obsidian-citation-plugin)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?citations-revived)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kreeedit/obsidian-citation-plugin/master/README.md)



## 概述

Citations Revived 将 Zotero 等学术参考文献管理器与 Obsidian 无缝连接，让你直接在笔记软件中搜索文献库。它支持插入格式化的引用、创建或打开对应的文献笔记，并自动同步参考文献库的变更，解决了在写作过程中频繁切换软件查找引用信息的痛点。

想象你正在撰写一篇综述，需要引用某篇论文。通过命令面板搜索文献标题，你可以直接插入 Pandoc 风格的引用，或一键生成包含标题、作者和摘要的文献笔记。如果笔记中缺少详细信息，还可以将完整的参考文献内容直接插入当前面板，确保笔记与最新文献数据保持一致，无需手动复制粘贴。

作为原 Citations 插件的维护分支，它修复了旧版与现代 Obsidian 兼容性问题，并升级了 BibLaTeX 解析器。这意味着它能正确处理 Better BibTeX 导出的复杂格式，即使面对数千条文献的大型库，也能在后台快速加载而不卡顿，且文件变更时会自动重新加载数据库，无需手动刷新。

使用前请确保你的参考文献管理器（如 Zotero）已导出为 BibLaTeX 或 CSL-JSON 格式文件，并在插件设置中正确配置文件路径。该插件不注册默认快捷键，需自行绑定；若你依赖自动生成的默认热键，可能需要调整习惯。此外，它主要服务于已有成熟文献管理流程的用户，若你仅使用简单的手动引用，可能觉得其配置步骤略显繁琐。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


