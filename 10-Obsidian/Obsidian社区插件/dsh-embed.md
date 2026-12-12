---
uid: 1796981849936003
title: "Obsidian 插件：DeepSeek Harness (Embed)"
tags: ["自动化与AI", "第三方工具集成", "效率工具", "obsidian插件"]
description: "把 DeepSeek Harness 的 Web 界面嵌进 Obsidian 侧边栏标签页，直接拿仓库当智能体的工作区。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：DeepSeek Harness (Embed)

> [!Note] 插件名片
> - 插件名称：DeepSeek Harness (Embed)
> - 插件作者：noir-hedgehog
> - 插件说明：把 DeepSeek Harness 的 Web 界面嵌进 Obsidian 侧边栏标签页，直接拿仓库当智能体的工作区。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/noir-hedgehog/DeepseekHarnessEmbed)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?dsh-embed)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/noir-hedgehog/DeepseekHarnessEmbed/master/README.md)



## 概述

DeepSeek Harness (Embed) 将 DeepSeek Harness 的 Web 界面嵌入 Obsidian 侧边栏，使当前 Vault 直接成为 AI 代理的工作区。插件复用你本地已运行的 `dsh web` 服务，无需启动额外进程，并在面板顶部提供工作区与会话切换功能，让 AI 直接在笔记库中执行任务。

典型场景包括：在笔记中选中一段代码或文字，通过右键菜单或命令面板将其发送至当前会话，AI 随即在 Vault 内进行处理或生成回复；或者在侧边栏面板中直接浏览 Vault 文件结构，让 AI 基于现有笔记内容提供建议，实现“在库中工作，库即工作区”的闭环。

相比其他集成方案，该插件的核心特色在于零额外进程开销与自动令牌刷新机制。它通过读取服务日志自动获取启动令牌，当 `dsh web` 重启导致令牌轮换时，插件能自动检测并刷新连接，避免手动配置失效。此外，它支持将选中文本附加注释后直接发送，提升了交互效率。

使用前需确保使用桌面版 Obsidian 并已在本机运行 DeepSeek Harness 服务。首次启用时，插件会请求在 `~/.dsh/profiles/web/` 安装一个小型服务端组件以支持 iframe 认证，若不确认则不会写入任何文件。此插件仅适用于已部署 DeepSeek Harness 的用户，不适合希望开箱即用、无需配置本地 AI 后端服务的场景。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


