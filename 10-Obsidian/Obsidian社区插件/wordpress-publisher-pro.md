---
uid: 1796981896359001
title: "Obsidian 插件：WordPress Publisher"
tags: ["发布工具", "第三方工具集成", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：WordPress Publisher

> [!Note] 插件名片
> - 插件名称：WordPress Publisher
> - 插件作者：spark-ai-boy
> - 插件说明：
> - 插件分类：['发布工具', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/spark-ai-boy/obsidian-wordpress-publisher)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wordpress-publisher-pro)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/spark-ai-boy/obsidian-wordpress-publisher/master/README.md)



## 概述

WordPress Publisher 旨在解决 Obsidian 笔记与 WordPress 博客之间的内容同步难题，核心功能是将本地 Markdown 笔记直接发布或更新为 WordPress 文章。它支持完整的发布流程，包括创建新文章、自动更新已关联的远程文章，以及管理草稿、待审、私密和定时发布等多种状态。插件能智能处理内容转换，将 Obsidian 特有的代码块、表格、任务列表和引用块渲染为标准的 HTML 格式，并自动利用第一个 H1 标题作为文章标题，同时支持从笔记中读取分类和标签，大幅简化了从写作到发布的操作链路。

典型使用场景包括日常博客更新和多站点内容分发。例如，当你完成一篇技术教程后，无需切换浏览器复制粘贴，只需在 Obsidian 中点击发布，插件会自动上传文中的本地图片至 WordPress 媒体库并修正链接，确保文章在博客上完美显示。另一个场景是管理多个博客站点，你可以为不同站点配置独立的凭据和默认分类，通过状态栏或命令面板快速将同一篇笔记发布到不同的 WordPress 站点，实现内容的高效复用。

相比同类插件，WordPress Publisher 的特色在于其强大的多站点管理和冲突保护机制。它允许用户创建无限数量的站点配置文件，每个站点拥有独立的默认设置，适合拥有多个博客的创作者。此外，插件具备冲突检测功能，在远程文章被他人修改时，会提示用户确认后再覆盖，避免数据丢失。它还支持在应用内预览文章效果，包括标题、摘要和渲染后的正文，让用户在发布前能直观检查最终呈现效果，且无需在 WordPress 端安装任何配套插件，完全基于标准 REST API 工作。

使用前需注意，该插件主要面向自托管的 WordPress 站点，WordPress.com 等托管服务因权限限制目前不支持。WordPress 版本需为 5.6 或更高，且必须启用 HTTPS 并正确配置永久链接。如果网站启用了严格的安全插件或防火墙，可能需要手动放行 `/wp-json/` 路径。此外，该插件不适合需要复杂排版定制或依赖 WordPress 特定主题功能的用户，因为它主要处理标准内容结构，对于仅使用 WordPress 作为静态页面展示而非博客内容的场景，其价值有限。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


