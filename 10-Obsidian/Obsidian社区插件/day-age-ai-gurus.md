---
uid: 1796981849267000
title: "Obsidian 插件：Day and Age AI Gurus"
tags: ["自动化与AI", "文件管理", "第三方工具集成", "obsidian插件"]
description: "将选中的 Obsidian 文件夹与 Day and Age AI Gurus 同步。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Day and Age AI Gurus

> [!Note] 插件名片
> - 插件名称：Day and Age AI Gurus
> - 插件作者：David Somori
> - 插件说明：将选中的 Obsidian 文件夹与 Day and Age AI Gurus 同步。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文件管理', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/davidean7/day-age-ai-gurus)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?day-age-ai-gurus)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/davidean7/day-age-ai-gurus/master/README.md)



## 概述

Day and Age AI Gurus 旨在解决本地笔记与云端 AI 助手之间缺乏高效连接的问题。该插件允许用户将 Obsidian 中指定的文件夹同步至 Day & Age AI Gurus 账户，使 AI 能够基于你的个人知识库进行问答。它支持桌面端及 iOS、Android 平台，通过 HTTPS 安全传输数据，并能在应用启动、恢复前台或网络恢复时自动触发同步，确保云端数据与本地笔记保持相对一致。

典型场景如：当你积累大量技术文档或读书笔记后，希望 AI 能直接引用这些内容回答问题。例如，你可以询问“根据我同步的项目笔记，总结上周的待办事项”，AI 会检索相关笔记片段并生成回答，而非仅依赖通用知识。另一个例子是跨设备查阅，在手机端通过插件同步后的笔记，让 AI 快速提取特定主题的关键信息，无需手动复制粘贴。

与通用 AI 聊天工具不同，该插件强调隐私与精准检索。它仅上传选定的文件夹，且服务器端对笔记进行静态加密。当 AI 回答时，仅发送与问题相关的摘录至 Anthropic 模型，无关笔记不会被传输。此外，插件具备冲突处理机制，若本地与云端版本冲突，会自动保存本地修改为带时间戳的副本，避免数据丢失。这种“按需检索”而非“全量上传”的设计，使其在保护隐私的同时提升了回答的相关性。

使用前需拥有 Day & Age AI Gurus 账户，且工作区访问权限仅限邀请制。注意，该插件仅同步 Markdown 笔记，不支持 PDF 等附件；超过 10 万字符的笔记会被跳过。若你不需要 AI 基于个人笔记进行深度问答，或希望完全离线使用，此插件并不适合。此外，断开连接会删除云端副本，但保留本地笔记，请谨慎操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


