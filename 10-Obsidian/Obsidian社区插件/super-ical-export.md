---
uid: 1796981886679000
title: "Obsidian 插件：Super iCAL Export"
tags: ["日历与时间", "数据处理", "效率工具", "obsidian插件"]
description: "从 frontmatter 中的日期属性导出一个或多个 iCalendar 订阅源。 - 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Super iCAL Export

> [!Note] 插件名片
> - 插件名称：Super iCAL Export
> - 插件作者：@SuperSkypper
> - 插件说明：从 frontmatter 中的日期属性导出一个或多个 iCalendar 订阅源。 - 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['日历与时间', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/superskypper/super-iCAL-export)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?super-ical-export)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/superskypper/super-iCAL-export/master/README.md)



## 概述

Super iCAL Export 将 Obsidian 笔记中的日期属性转化为标准 iCalendar 文件，解决个人日程无法直接同步至外部日历应用的问题。它允许用户根据笔记 Frontmatter 中的特定日期字段，生成一个或多个 `.ics` 文件。每个日历标签页可独立配置数据源、输出路径及自动更新频率，支持手动触发或定时扫描笔记库，将符合条件的笔记自动转换为日历事件，实现从笔记管理到日程订阅的无缝衔接。

典型场景适用于追踪媒体发布、演出安排或项目截止日期。例如，你可以为博客文章创建“发布日期”日历，或为个人项目建立“截止日期”日历。生成文件后，只需将其托管在 GitHub Gist、Cloudflare Pages 等静态服务上，即可在 Google Calendar、Apple Calendar 或 Outlook 中通过 URL 订阅。这样，当你在 Obsidian 中修改笔记日期时，外部日历应用会自动同步更新，无需手动输入重复信息。

相比普通导出插件，其核心优势在于事件身份的稳定管理。插件通过 Frontmatter 中的 `iCAL-Event-ID` 确保重复导出时更新同一事件而非创建重复项，并自动处理 ID 冲突。此外，它支持在日历条目中嵌入 `obsidian://open` 链接，点击事件即可直接跳转回源笔记，极大提升了双向工作流的效率。该插件兼容桌面端与移动端，状态栏实时显示更新进度，适合需要多端同步日程的用户。

使用前需注意，该插件仅处理 Frontmatter 中的日期属性，空值或无效日期会被跳过。它不直接提供日历服务，需用户自行将生成的 `.ics` 文件托管至支持 URL 访问的静态平台。因此，它不适合希望完全离线使用、或不愿配置外部文件托管服务的用户。若你的日程管理完全依赖本地文件且不涉及外部同步，此插件可能显得多余。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


