---
uid: 1796981878880003
title: "Obsidian 插件：Postly"
tags: ["发布工具", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将选中的笔记和图片发布到 GitHub 仓库，用于你的 Postly 博客。 - 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Postly

> [!Note] 插件名片
> - 插件名称：Postly
> - 插件作者：JiRen
> - 插件说明：将选中的笔记和图片发布到 GitHub 仓库，用于你的 Postly 博客。 - 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/turlamai/obsidian-postly)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?postly-publisher)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/turlamai/obsidian-postly/master/README.md)



## 概述

Postly 将 Obsidian 中选定的笔记及图片直接发布到 GitHub 内容分支，供 Postly 博客系统构建公开站点。它自动处理 YAML 前言、按需插入 H1 标题，并将文章与图片作为一次提交同步至远程仓库，实现从本地笔记到线上内容的单向发布流程。

典型场景包括：撰写完一篇技术博客后，直接运行“发布当前笔记”命令，插件会校验图片格式与大小，确认后将 Markdown 文件和嵌入的 PNG、JPEG 等图片一并推送到 GitHub 的 `blog` 目录；若后续修改了笔记内容，再次运行相同命令即可更新线上文章，插件会复用原有的日期路径，确保 URL 稳定不变。

相比其他发布工具，Postly 支持对同一篇文章的重复更新与撤回操作，且能智能处理本地笔记重命名后的同步问题。它严格限制单张图片不超过 10 MiB、单次发布总大小不超过 30 MiB，并在检测到远程文章与本地记录版本不一致时拒绝提交，避免覆盖冲突。此外，撤回操作仅移除内容分支中的文章，保留本地笔记与 Git 历史，但需手动触发站点构建以清除 RSS 和站点地图条目。

使用前需确保已配置具有“Contents read/write”权限的细粒度 GitHub Token，并妥善保管存储该 Token 的插件设置文件。该插件仅适用于基于 Postly 架构的博客系统，不适用于 WordPress、Hexo 等其他静态站点生成器或 CMS。若你的笔记包含大量非标准 Markdown 链接或复杂嵌入，建议在发布前仔细检查，因为插件仅自动处理标准图片嵌入格式。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


