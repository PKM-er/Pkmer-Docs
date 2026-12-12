---
uid: 1796981887870002
title: "Obsidian 插件：Terminal Dispatch"
tags: ["第三方工具集成", "编程与脚本", "自动化与AI", "效率工具", "obsidian插件"]
description: "把笔记发给终端命令或编程智能体，等它们跑完还能收到通知。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Terminal Dispatch

> [!Note] 插件名片
> - 插件名称：Terminal Dispatch
> - 插件作者：Josh Medeski
> - 插件说明：把笔记发给终端命令或编程智能体，等它们跑完还能收到通知。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '编程与脚本', '自动化与AI', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/joshmedeski/obsidian-terminal-dispatch)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?terminal-dispatch)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/joshmedeski/obsidian-terminal-dispatch/master/README.md)



## 概述

Terminal Dispatch 将 Obsidian 笔记直接发送至终端命令或编程智能体，并实时接收执行反馈。其核心机制是“配方”（Recipes），允许用户将任意 Shell 命令转化为命令面板条目。通过内置变量，系统可自动填充库路径、当前文件名、Frontmatter 属性或手动输入文本，实现从笔记到代码执行的无缝流转。

典型场景包括：将当前笔记发送给 Claude Code 进行代码重构，或根据 Frontmatter 中的 Issue 编号自动执行特定的 Git 操作。例如，你可以配置一个配方，当笔记包含特定属性时，自动在终端中打开该文件并启动智能体会话，无需手动复制粘贴路径或参数。

相比同类插件，其特色在于对编程智能体的深度集成与状态监控。状态栏会显示正在运行的 Claude Code 会话数量，并在任务完成或需要人工介入时弹出通知。此外，插件提供“Agent Skill”，可指导智能体自动生成符合规范的配方，极大降低了配置门槛。所有操作均在本地执行，无网络请求，确保数据隐私。

需注意，该插件仅支持桌面端，且“聚焦终端”功能仅限 macOS。若需使用状态监控，必须手动配置 Claude Code 的 Hooks 并安装 jq 工具。它不适合移动端用户，也不适用于不需要与终端或智能体交互的纯笔记管理需求。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


