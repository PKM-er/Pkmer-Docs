---
uid: 1796981870992001
title: "Obsidian 插件：Note Blog Publisher"
tags: ["发布工具", "第三方工具集成", "文件管理", "自动化与AI", "obsidian插件"]
description: "把选中的笔记发布成静态博客：在文件浏览器里一键切换哪些笔记对外公开，点一下就能推送到 GitHub，保存时自动同步，还能实时追踪构建状态。—— 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Note Blog Publisher

> [!Note] 插件名片
> - 插件名称：Note Blog Publisher
> - 插件作者：bits47
> - 插件说明：把选中的笔记发布成静态博客：在文件浏览器里一键切换哪些笔记对外公开，点一下就能推送到 GitHub，保存时自动同步，还能实时追踪构建状态。—— 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '文件管理', '自动化与AI', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/bits4747/obsidian-blog-publisher)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?note-blog-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/bits4747/obsidian-blog-publisher/master/README.md)



## 概述

Note Blog Publisher 允许将 Obsidian 笔记直接发布为静态博客，核心在于无需建立第二个库，私密与公开笔记共存于同一库中。通过在笔记属性中设置 `public: true`，插件仅读取并推送标记为公开的笔记，私密内容完全隔离于构建过程之外。它支持一键推送到 GitHub，利用 GitHub Actions 自动构建并部署站点，同时提供构建状态追踪，让你清楚掌握发布进度。

典型场景适合希望快速分享技术文档或生活记录的作者。例如，你可以直接在文件资源管理器中，通过每篇笔记旁的开关切换公开状态，无需离开编辑界面。若需批量操作，每个文件夹头部均提供“全部发布”或“全部设为私密”按钮，配合自动同步功能，在 Obsidian 运行期间保存修改后约 2.5 秒即可自动推送，极大提升了内容更新的效率。

相比传统博客方案，该插件保留了 Obsidian 的阅读体验，支持双向链接、嵌入、数学公式及悬停预览等功能，且界面语言跟随 Obsidian 设置。外观定制方面，提供七种内置预设，用户仅需粘贴 CSS 片段即可调整颜色与布局，无需修改代码。此外，它采用纯静态架构，无数据库或服务器依赖，构建产物可部署于任意静态托管服务，灵活性高且维护成本低。

使用前需确保本地已安装 Git 和 Node.js，并配置具有 `repo` 和 `workflow` 权限的 GitHub个人访问令牌，令牌过期会导致所有功能失效且报错不明显。该插件不适合需要复杂数据库交互、用户登录系统或实时评论功能的场景。若你依赖非 GitHub 的托管服务且无法配置静态构建，或需要多用户协作编辑权限管理，此插件可能无法满足需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


