---
uid: 1796981846059000
title: "Obsidian 插件：BrewPage Publisher"
tags: ["发布工具", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将当前笔记或选中的内容发布到 BrewPage 作为网页，并复制可分享的链接。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：BrewPage Publisher

> [!Note] 插件名片
> - 插件名称：BrewPage Publisher
> - 插件作者：Maksim Kochetkov 
> - 插件说明：将当前笔记或选中的内容发布到 BrewPage 作为网页，并复制可分享的链接。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/kochetkov-ma/brewpage-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?brewpage-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/kochetkov-ma/brewpage-obsidian/master/README.md)



## 概述

BrewPage Publisher 旨在解决 Obsidian 笔记难以直接对外分享的问题，核心功能是将当前打开的笔记或选中的文本片段，一键发布为带有样式的外部网页。发布完成后，插件会自动生成一个可分享的链接并复制到剪贴板，让你无需搭建服务器或配置复杂的静态站点生成器，即可快速将 Markdown 内容转化为可供他人阅读的在线页面。

典型的使用场景包括快速分享技术文档或项目说明。例如，当你写了一篇关于某个 API 的使用指南时，只需运行“Publish note”命令，即可将整篇笔记转为网页发给同事；或者在讨论某段特定代码逻辑时，选中相关文字执行“Publish selection”，生成一个独立的临时页面链接供对方查看，避免了直接发送原始 Markdown 文件带来的格式混乱或阅读障碍。

相比其他静态站点发布插件，该插件的一大特色是自动清理机制。在发送前，它会自动移除 YAML 前置元数据、注释块和内嵌引用，并将双链转换为纯文本，确保外部读者看到的内容干净且无本地依赖。此外，它支持命名空间管理，默认设为私有以保护隐私，同时允许用户选择将页面公开至 BrewPage 画廊，兼顾了私密分享与公共展示的需求。

使用前需注意，该插件依赖 BrewPage 云服务，图片附件不会被上传，仅处理文本内容。Owner Token 存储在本地插件配置文件中，需像密码一样妥善保管。此外，发布的页面有默认保留期限，长期存档需手动延期。如果你需要分享包含大量本地图片、复杂交互元素或完全离线访问的内容，此插件可能不是最佳选择，建议寻找支持完整资源上传或本地部署的方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


