---
uid: 1796981845517001
title: "Obsidian 插件：Bear Blog Publisher"
tags: ["第三方工具集成", "发布工具", "效率工具", "obsidian插件"]
description: "通过 Bear 博客 API 发布、更新和导入文章。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Bear Blog Publisher

> [!Note] 插件名片
> - 插件名称：Bear Blog Publisher
> - 插件作者：narallee
> - 插件说明：通过 Bear 博客 API 发布、更新和导入文章。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '发布工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/narallee/obsidian-bearblog)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?bear-blog-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/narallee/obsidian-bearblog/master/README.md)



## 概述

Bear Blog Publisher 专为使用 Bear Blog 搭建博客的用户设计，核心功能是实现 Obsidian 笔记与博客平台的双向同步。它允许你直接在 Obsidian 中发布 Markdown 格式的文章和图片，支持对已发布内容进行更新，并能从博客端导入现有文章。通过调用 Bear Blog API，该插件将本地笔记管理流程无缝延伸至博客发布环节，无需在两个平台间手动复制粘贴，极大简化了内容创作与发布的闭环。

典型使用场景包括日常博客更新与内容迁移。例如，当你在 Obsidian 中完成一篇技术教程的撰写后，只需点击“Publish”按钮即可将其同步至博客，后续修改时直接点击“Update”即可覆盖线上版本，无需重新上传。另一个场景是博客迁移或备份，你可以使用“Import from Bear Blog”功能，将博客上已有的历史文章或主页内容批量导入到 Obsidian 的指定文件夹中，实现本地化统一管理，方便后续编辑或归档。

相比其他通用的 Obsidian 发布插件，Bear Blog Publisher 的最大特色在于其针对 Bear Blog 平台的深度适配。它支持在插件设置中配置默认语言及是否允许新文章出现在发现页，并能针对每篇文章单独设置标签，这些细节控制让博客运营更加灵活。此外，它明确区分了“发布”与“更新”操作，并在界面清晰展示文章状态，避免了重复发布造成的混乱，这种状态感知能力在同类工具中较为少见。

使用前需注意，该插件仅适用于已升级并开启 API 访问权限的 Bear Blog 账户，普通免费账户无法使用。你需要在 Bear Blog 后台生成 API 密钥并填入插件设置中才能建立连接。因此，如果你使用的是 WordPress、Hexo 或其他非 Bear Blog 平台，或者尚未开通 Bear Blog 的付费 API 服务，该插件无法满足你的需求。此外，它主要服务于个人博客的内容发布与管理，不适合用于团队协作或复杂的多站点内容分发场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


