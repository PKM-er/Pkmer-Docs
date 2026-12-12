---
uid: 1796981876410002
title: "Obsidian 插件：OWLA Butler"
tags: ["自动化与AI", "文字处理", "编辑工具", "效率工具", "obsidian插件"]
description: "用你打开的笔记、选中的文字、图片以及仓库上下文，和 Codex 聊天。在应用修改前，你可以先审查这些编辑。- 此插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OWLA Butler

> [!Note] 插件名片
> - 插件名称：OWLA Butler
> - 插件作者：Filip
> - 插件说明：用你打开的笔记、选中的文字、图片以及仓库上下文，和 Codex 聊天。在应用修改前，你可以先审查这些编辑。- 此插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '文字处理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/pilafdob/owla-butler)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?owla-butler)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/pilafdob/owla-butler/master/README.md)



## 概述

OWLA Butler 是一款原生集成在 Obsidian 侧边栏的 AI 助手，它直接复用你已登录的 Codex、OpenCode、Claude Code 或 Hermes Agent 命令行工具，无需额外配置 API 密钥或订阅独立账号。其核心功能允许你基于当前打开的笔记、选中文本、图片附件以及库内上下文进行对话，所有由 AI 提议的修改都会以临时状态呈现，必须经过你的明确批准才会真正写入文档。

想象你正在撰写一篇长文，选中一段逻辑混乱的文字，直接让助手优化表达；或者在整理资料时，将几张截图和 PDF 页面拖入聊天框，询问其中包含的关键数据。助手不仅能理解这些多模态内容，还能结合你笔记库中其他相关笔记的背景信息，给出更贴合语境的回答，甚至直接帮你调整笔记属性或重构标题层级。

与许多需要全库索引或上传数据的插件不同，OWLA Butler 采用“按需读取”机制，仅访问当前打开的笔记及明确指定的文件，不建立后台索引，也不上传整个库，从而更好地保护隐私。此外，它具备强大的变更审查能力，不仅支持文本编辑，还能批量处理文件移动、重命名及链接修复，并提供差异对比和恢复快照，确保每一次操作都安全可控。

需要注意的是，该插件目前仅支持 macOS 和 Windows 平台的桌面版 Obsidian，Linux 和移动端暂不可用。它本身免费开源，但依赖你现有的 AI 服务商账号，具体费用取决于你使用的 Codex、Claude 等服务的订阅等级或额度。如果你希望 AI 自动在后台扫描全库建立知识图谱，或者需要完全离线运行且无网络依赖，这款插件可能不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


