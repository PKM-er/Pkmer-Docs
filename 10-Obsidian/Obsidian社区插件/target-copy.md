---
uid: 1796981887402003
title: "Obsidian 插件：Target Copy"
tags: ["文字处理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将笔记和选中的内容复制为富文本或保留源格式的 Markdown，方便粘贴到 Google Docs、Word、Notion、Slack、邮件和微信中。所有处理均在本地完成。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Target Copy

> [!Note] 插件名片
> - 插件名称：Target Copy
> - 插件作者：Tanjialin Labs
> - 插件说明：将笔记和选中的内容复制为富文本或保留源格式的 Markdown，方便粘贴到 Google Docs、Word、Notion、Slack、邮件和微信中。所有处理均在本地完成。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文字处理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tanjialin-labs/target-copy)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?target-copy)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tanjialin-labs/target-copy/master/README.md)



## 概述

Target Copy 旨在解决 Obsidian 笔记在跨应用复制时格式丢失或错乱的问题。它允许用户将选区或整篇笔记转换为特定目标应用所需的富文本或 Markdown 格式。所有转换过程均在本地完成，确保数据隐私安全，同时保留原始内容、链接、图片和代码块，无需依赖外部服务器。

想象一下，当你需要将复杂的表格和代码块从 Obsidian 粘贴到 Google Docs 或 Microsoft Word 时，Target Copy 能自动适配这些应用的排版规则，如保留标题大纲和表格边框。同样，在撰写微信公众号文章时，它会将内容转换为完全内联的 HTML，确保移动端阅读体验良好，且原始链接和图片引用得以保留，避免了手动调整格式的繁琐工作。

与通用复制插件不同，Target Copy 采用“目标感知”策略，针对 Slack、Notion、邮件客户端等不同平台提供定制化的剪贴板数据。例如，它在 Slack 中使用对齐的等宽文本表示表格，而在邮件中则使用兼容 Gmail和 Outlook 的内联样式。此外，它支持将本地 Vault 图片嵌入为 Data URL，并允许用户精细控制每个目标应用的标题、链接和图片处理方式，这种灵活性在同类插件中较为少见。

需要注意的是，该插件主要服务于富文本粘贴场景，若你需要纯粹复制原始 Markdown 源码，其“原始源”选项虽可用，但并非核心优势。另外，Wikilinks 会转换为 Obsidian 专属链接，接收方需有权限访问原库才能跳转，这在向外部人员分享时可能受限。因此，如果你的工作流主要涉及纯文本交换或不需要保留复杂格式，此插件可能显得功能过剩。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


