---
uid: 1796981848100000
title: "Obsidian 插件：ContextPack"
tags: ["自动化与AI", "安全与隐私", "模板与链接处理", "效率工具", "obsidian插件"]
description: "将笔记和 wikilinks 编译成干净、带 token 预算的 Markdown 上下文包，专为 AI 编码代理和 LLM 打造——100% 免费、本地运行、离线可用，并配备隐私与密钥防护盾。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：ContextPack

> [!Note] 插件名片
> - 插件名称：ContextPack
> - 插件作者：Le Hoai Nghia Hiep
> - 插件说明：将笔记和 wikilinks 编译成干净、带 token 预算的 Markdown 上下文包，专为 AI 编码代理和 LLM 打造——100% 免费、本地运行、离线可用，并配备隐私与密钥防护盾。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '安全与隐私', '模板与链接处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hieplehoainghia/obsidian-contextpack)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?contextpack)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hieplehoainghia/obsidian-contextpack/master/README.md)



## 概述

ContextPack 旨在解决将 Obsidian 笔记高效转化为 AI 编程助手上下文的问题。它通过智能遍历当前笔记的双向链接及反向链接，结合本地 Unicode TF-IDF 算法对笔记进行相关性排序，并自动剔除 Base64 嵌入数据。核心功能在于生成严格符合设定 Token 预算（如 4k 至 32k）的干净 Markdown 上下文包，确保在有限的上下文窗口内注入最大量的有效信息，同时支持一键复制或导出。

典型使用场景包括为 Claude Code 或 Cursor 等 AI 工具准备精准的项目背景。例如，当你正在编写一个复杂模块时，只需点击一次，插件即可将当前笔记及其直接关联的参考文档整理成紧凑格式并复制到剪贴板，直接粘贴给 AI 即可获得包含完整逻辑链的代码建议。此外，你还可以配置保存的上下文配置文件，一键生成 `CLAUDE.md` 或 `CONTEXT.md` 文件存入库中，方便团队共享或后续复用。

相比同类插件，ContextPack 的最大特色是内置的“隐私与秘密盾牌”。它在编译过程中会自动排除标记为 `#private`、`#secret` 或 `#confidential` 的笔记及指定私有文件夹，并主动识别和遮蔽 Stripe、AWS、GitHub PAT 等高置信度密钥，防止敏感信息泄露。此外，它提供完全离线、零网络请求和零遥测的保障，所有功能免费且开源，还附带库 Token 膨胀审计功能，帮助用户发现浪费上下文空间的冗余内容。

使用前需注意，该插件主要面向需要向 LLM 提供结构化上下文的场景，若你仅用于普通笔记阅读或不需要 AI 辅助，其价值有限。它依赖笔记间的链接结构来构建上下文，因此如果库内笔记缺乏良好的 Wikilink 连接，生成的上下文包可能不够丰富。此外，虽然它支持多语言排序，但核心优势在于技术文档或代码相关笔记的结构化整理，对于纯文学创作或非结构化长文，其自动筛选效果可能不如手动整理直观。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


