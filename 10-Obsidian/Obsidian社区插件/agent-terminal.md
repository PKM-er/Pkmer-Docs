---
uid: 1796981843868000
title: "Obsidian 插件：Agent Terminal"
tags: ["自动化与AI", "编程与脚本", "第三方工具集成", "效率工具", "obsidian插件"]
description: "在仓库内的终端中运行 Claude Code、Codex 和 opencode 等 AI 编程代理，支持一键启动和共享指令。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Agent Terminal

> [!Note] 插件名片
> - 插件名称：Agent Terminal
> - 插件作者：vaalrl
> - 插件说明：在仓库内的终端中运行 Claude Code、Codex 和 opencode 等 AI 编程代理，支持一键启动和共享指令。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['自动化与AI', '编程与脚本', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/vaalrl/obsidian-agent-terminal)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?agent-terminal)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/vaalrl/obsidian-agent-terminal/master/README.md)



## 概述

Agent Terminal 允许在 Obsidian 库内直接运行 Claude Code、Codex 等 AI 编程代理，无需切换至外部终端。它通过一键启动按钮或快捷键，让你能快速开启新会话、继续上次对话或跳过权限确认。核心亮点在于“统一指令集”，只需编写一次规则，插件便会自动将其同步至各代理所需的配置文件，确保不同工具遵循相同的库规范，实现指令与技能的无缝共享。

想象你在撰写技术文档时，需要让 AI 根据笔记内容生成代码片段或重构现有脚本。此时，你无需离开 Obsidian 界面，直接点击侧边栏图标即可调出终端，选择对应的 AI 代理开始工作。或者，当你希望 AI 协助整理笔记结构时，代理甚至能通过官方 CLI 接口操作 Obsidian，例如自动打开今日日记、切换视图模式或执行特定命令，使笔记管理与代码开发在同一工作流中流畅衔接。

相比其他仅嵌入聊天窗口的插件，Agent Terminal 提供的是真实终端环境，支持通过 Ollama 连接本地或云端模型，并保留代理编辑文件、执行命令等完整工具能力。此外，它允许代理直接驱动 Obsidian 界面，这种深度集成使得 AI 不仅能处理文本，还能理解并操作库内的结构化数据，提供了更强大的自动化潜力。

使用前需注意，该插件仅支持桌面版 Obsidian，且需预先安装相应的命令行工具。若你仅需要简单的文本问答，或不愿在笔记库中运行具有文件修改权限的代理，此插件可能过于复杂。此外，跳过权限提示的命令虽方便，但需警惕 AI 误操作风险，建议新手谨慎使用“跳过确认”功能，并定期审查共享库中的快捷命令配置。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


