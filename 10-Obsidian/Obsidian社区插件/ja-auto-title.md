---
uid: 1796981858276000
title: "Obsidian 插件：Japanese Auto Title"
tags: ["自动化与AI", "文件管理", "文字处理", "obsidian插件"]
description: "用 AI 为未命名笔记生成日语标题并自动重命名。支持 Google Gemini（有免费额度）或 Anthropic Claude，桌面端和移动端均可使用。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Japanese Auto Title

> [!Note] 插件名片
> - 插件名称：Japanese Auto Title
> - 插件作者：KT
> - 插件说明：用 AI 为未命名笔记生成日语标题并自动重命名。支持 Google Gemini（有免费额度）或 Anthropic Claude，桌面端和移动端均可使用。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '文件管理', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/skmo0507/ja-auto-title)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?ja-auto-title)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/skmo0507/ja-auto-title/master/README.md)



## 概述

Japanese Auto Title 专为解决 Obsidian 中“无题文件”命名困难而设计。它利用 AI 分析笔记内容，在你停止输入几秒后，自动将“Untitled”或“無題のファイル”重命名为自然流畅的日文标题。即使笔记内容是英文，生成的标题也会是地道的日语，仅保留专有名词原文，让你无需再为文件命名纠结。

想象一下，你在手机上快速记录会议要点，停止打字后，文件名自动变为“工務店向けLINE運用相談会の準備”；或者在电脑上整理英文技术文档，文件名瞬间变成清晰的日文摘要。此外，它还支持批量处理积压的无题笔记，甚至能识别并命名粘贴的截图、PDF 等附件，彻底告别“Pasted image 2026...”这类无意义文件名。

相比同类插件，其核心优势在于跨平台同步时的防冲突机制：插件仅响应当前设备上的编辑操作，确保 Mac 与 iPhone 同步时不会重复改名。API 密钥通过 Obsidian 钥匙串本地存储，绝不云端同步，保障隐私安全。用户还可自定义标题长度、添加特定指令（如“前缀项目名”），并灵活排除敏感文件夹，实现高度个性化的命名规则。

使用前需注意，该插件依赖 Google Gemini 或 Anthropic Claude 的 API，需自行申请密钥。Gemini 有免费额度，但 Claude 需付费；且每个设备（手机、电脑）都需单独输入一次密钥，未配置的设备不会自动命名。若你偏好英文标题、不想使用外部 AI 服务，或笔记内容极度敏感且无法接受数据发送至第三方服务器，则此插件可能不适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


