---
uid: 1796981853438000
title: "Obsidian 插件：GitHub Copilot Vault Agent"
tags: ["自动化与AI", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在侧边栏里和 GitHub Copilot 聊天。你可以就笔记内容提问，让智能体在你的仓库里干活，还能用上 Copilot Fusion。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：GitHub Copilot Vault Agent

> [!Note] 插件名片
> - 插件名称：GitHub Copilot Vault Agent
> - 插件作者：Jeff Steinbok
> - 插件说明：在侧边栏里和 GitHub Copilot 聊天。你可以就笔记内容提问，让智能体在你的仓库里干活，还能用上 Copilot Fusion。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jeffsteinbok/obsidian-github-copilot)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?github-copilot-vault)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jeffsteinbok/obsidian-github-copilot/master/README.md)



## 概述

GitHub Copilot Vault Agent 将 GitHub Copilot 的对话能力引入 Obsidian 侧边栏，让你能直接针对库内笔记提问。核心功能是 Agent 模式，它不仅能回答关于你笔记的问题，还能在获得你批准后，直接在库中搜索、创建、编辑或追加 Markdown 笔记。这意味着 AI 不再只是外部顾问，而是能动手操作你知识库的助手，大幅降低了从“想法”到“落地修改”的摩擦。

想象一下，你正在整理一个复杂的项目文档，需要快速汇总散落在多篇笔记中的关键数据。你可以直接询问 Copilot：“帮我找出所有提到‘Q3 预算’的笔记，并生成一个汇总段落追加到当前文档末尾。”它会自动检索相关内容，生成草稿，并在你确认无误后写入。另一个场景是写作时的字数检查，你可以让插件直接统计当前草稿的 Unicode 字符数或 UTF-16 单元数，无需切换终端或运行脚本，即可快速验证是否符合发布平台的限制。

相比其他仅支持问答的插件，该插件的最大特色在于“库原生工具”与“内联审批”机制。它通过 Obsidian 官方 API 操作笔记，确保不会误触隐藏文件或配置项，且所有修改默认需要你在聊天线程中点击批准，安全感更强。此外，它支持 Copilot Fusion 模型选择，并具备独立的文本统计功能，无需依赖 Shell 命令即可完成精确的字符计数，这在处理多语言或特殊符号时尤为实用。

需要注意的是，该插件目前处于 Beta 阶段，且仅在 macOS 上经过测试，Windows 和 Linux 用户可能面临兼容性问题。它不支持 Obsidian 移动版，且必须预先安装并登录 GitHub Copilot CLI 及 Node.js 环境。如果你只需要简单的笔记摘要或翻译，且不想处理复杂的本地环境配置，或者你主要使用移动端进行笔记管理，那么这款插件可能并不适合你的需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


