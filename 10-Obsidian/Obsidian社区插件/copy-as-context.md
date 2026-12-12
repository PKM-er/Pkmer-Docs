---
uid: 1796981848199006
title: "Obsidian 插件：Copy as Context"
tags: ["效率工具", "自动化与AI", "编辑工具", "obsidian插件"]
description: "复制选中的文本，连同其笔记路径、行号和标题路径，或者将整个文件夹以树状结构复制，方便直接粘贴到 AI 聊天或智能体中。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Copy as Context

> [!Note] 插件名片
> - 插件名称：Copy as Context
> - 插件作者：Jaydon
> - 插件说明：复制选中的文本，连同其笔记路径、行号和标题路径，或者将整个文件夹以树状结构复制，方便直接粘贴到 AI 聊天或智能体中。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['效率工具', '自动化与AI', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jaydonzhao/obsidian-copy-as-context)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?copy-as-context)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jaydonzhao/obsidian-copy-as-context/master/README.md)



## 概述

Copy as Context 旨在解决将笔记内容发送给 AI 时缺乏上下文的问题。它允许你在选中文字后，自动附带该文本所在的笔记路径、精确行号以及所属标题层级，直接复制到剪贴板。此外，你还能将文件夹结构复制为可视化的树状图。这种格式专为 Claude Code 或 Codex 等终端智能体设计，确保 AI 能准确定位并理解引用内容的来源。

典型场景包括：当你在调试代码或撰写文档时，选中某段报错信息或特定章节，通过右键菜单一键复制。粘贴到 AI 对话中后，AI 不仅能看到内容，还能根据附带的行号和路径直接打开文件对应位置进行修改。另一个场景是整理项目结构，右键点击文件夹即可生成清晰的目录树，方便向 AI 描述项目布局或进行批量操作。

相比其他仅复制纯文本的插件，Copy as Context 的核心优势在于“可定位性”。它保留的 Markdown 源码和精确行号（包含 frontmatter）使得 AI 能够像人类开发者一样操作文件。阅读视图下的智能识别功能尤为出色，它能还原选区涉及的原始 Markdown 块，即使同一句话在文中出现多次，也能通过行号精准区分，避免了渲染后格式丢失导致的歧义。

使用前请注意，该插件默认不设置快捷键，需手动在设置中配置。它主要服务于需要与 AI 协作的开发者或知识工作者，不适合仅需简单分享纯文本内容的用户。此外，若你的文件夹包含大量无关文件（如 node_modules），建议利用“排除”设置过滤，以免生成的树状图过于冗长，影响 AI 的处理效率。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


