---
uid: 1796981878849001
title: "Obsidian 插件：Post Master"
tags: ["发布工具", "第三方工具集成", "文件管理", "obsidian插件"]
description: "将笔记及其附件发布到 GitHub 上的数字花园。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Post Master

> [!Note] 插件名片
> - 插件名称：Post Master
> - 插件作者：weichen.ink
> - 插件说明：将笔记及其附件发布到 GitHub 上的数字花园。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '文件管理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/weichen-ink/post-master)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?post-master)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/weichen-ink/post-master/master/README.md)



## 概述

Post Master 是一款免费的开源发布插件，旨在替代按月收费的 Obsidian Publish。它允许用户在 Obsidian 内部完成笔记的排版、预览与一键发布，将标记为公开的内容及其附件同步至 GitHub 仓库，并自动触发 Vercel、Cloudflare Pages 或 GitHub Pages 的站点构建。用户无需切换终端或手动执行 Git 命令，即可在编辑器中直接掌控个人网站与自定义域名的发布流程。

典型使用场景包括博客作者与数字花园维护者。例如，当你写完一篇包含双栏布局或相册的文章时，无需复制图片或运行构建脚本，只需在插件工作台点击“发布笔记”，系统会自动收集引用附件并推送至远程仓库。此外，对于拥有大量笔记的知识库，你可以利用批量同步功能，仅将标记为 `share: true` 的特定文章发布到线上，实现个人知识库与公开内容的高效隔离。

相比同类工具，Post Master 的核心特色在于其“白名单精准发布”机制与可视化排版能力。它仅同步 Frontmatter 中明确标记为公开的笔记，有效防止私人笔记误发。同时，插件内置了双栏、折叠面板、视频嵌入等 8 类组件，支持在编辑器内实时预览与线上站点一致的样式。此外，它免代码集成了 Artalk 评论系统、多种访客统计工具及图片水印功能，并允许在插件内直接管理导航、社交链接等网站配置，极大降低了技术门槛。

使用前需注意，该插件依赖 GitHub 仓库与配套的站点模板，需自行配置 Fine-grained访问令牌并部署前端站点，因此不适合希望完全托管、零配置开箱即用的用户。若你的需求仅局限于纯文本发布，或对自定义域名、复杂排版组件无兴趣，官方 Obsidian Publish 或其他更简单的静态站点生成器可能更为合适。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


