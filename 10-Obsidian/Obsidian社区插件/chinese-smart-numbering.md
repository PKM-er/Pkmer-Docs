---
uid: 1796981885989001
title: "Obsidian 插件：Smart Chinese Numbering"
tags: ["文字处理", "编辑工具", "效率工具", "obsidian插件"]
description: ""
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Smart Chinese Numbering

> [!Note] 插件名片
> - 插件名称：Smart Chinese Numbering
> - 插件作者：hui
> - 插件说明：
> - 插件分类：['文字处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/huistin2021/obsidian-chinese-smart-numbering)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?chinese-smart-numbering)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/huistin2021/obsidian-chinese-smart-numbering/master/README.md)



## 概述

Smart Chinese Numbering 专为解决 Obsidian 中 Markdown 自动将中文序号（如 `一、`）改写为阿拉伯数字列表（`1.`）的痛点而设计。它提供公文、微信、邮件及自定义四套预设方案，支持通过状态栏一键切换。核心功能包括回车自动续号、Tab 键切换层级以及自动缩进，确保你在输入 `一、`、`1.1、` 等中文习惯序号时，格式始终保持原样，无需手动修正或担心被编辑器“纠正”。

典型使用场景包括撰写正式公文或日常沟通。例如，在起草通知或报告时，选择“公文”方案，即可流畅输入 `一、`至 `①` 的多级结构，且不会像传统 Markdown 那样强制缩进；在编写邮件或周报时，切换至“邮件”方案，系统会自动处理 `1、` 到 `1.1、` 的层级缩进，让结构清晰且符合中文阅读习惯，极大提升了长文本排版的效率。

相比通用列表插件，该工具的最大特色在于对中文语境下“顿号”（、）的严格保留，避免 `1.5 亿元` 等正文内容被误判为编号。此外，它内置了实时预览的自定义模板功能，允许用户通过 `{cn}`、`{n}` 等占位符灵活配置 `第X条` 等特殊格式。插件完全离线运行，无网络请求和遥测数据，且在中文输入法组词期间不会干扰回车操作，体验自然流畅。

使用前需注意，该插件生成的是纯文本序号，而非 Markdown 有序列表，导出 Word 或 PDF 后不会具备列表样式。若你安装了 Smart List Input 插件，两者会产生冲突，需停用后者。此外，微信方案仅支持两级层级，且移动端状态栏不可见时需通过命令面板切换方案。如果你主要依赖 Markdown 原生列表语法进行大纲管理，或需要复杂的列表样式控制，此插件可能不是最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


