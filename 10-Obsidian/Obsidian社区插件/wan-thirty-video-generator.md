---
uid: 1796981895329000
title: "Obsidian 插件：Wan30 Video"
tags: ["多媒体", "自动化与AI", "第三方工具集成", "obsidian插件"]
description: "在当前笔记中估算并创建 Wan30 视频。生成过程会消耗你购买的 wan30.video 积分，且在你确认前保持关闭状态。- 此插件未经 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Wan30 Video

> [!Note] 插件名片
> - 插件名称：Wan30 Video
> - 插件作者：notusinggithub
> - 插件说明：在当前笔记中估算并创建 Wan30 视频。生成过程会消耗你购买的 wan30.video 积分，且在你确认前保持关闭状态。- 此插件未经 Obsidian 官方人工审核。
> - 插件分类：['多媒体', '自动化与AI', '第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/notusinggithub/wan30-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?wan-thirty-video-generator)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/notusinggithub/wan30-obsidian/master/README.md)



## 概述

Wan30 Video 是一款基于 wan30.video 服务的视频生成插件，核心功能是在当前笔记中估算并创建 Wan30 视频。它通过 Streamable HTTP MCP 接口与后端通信，支持文本转视频、图像转视频及参考视频生成。插件严格区分“估算”与“生成”两个阶段：估算仅计算费用，不产生视频；只有当你手动开启“消耗已购积分”开关后，才会真正调用生成接口。这种设计确保了操作的可控性，避免误触导致积分扣除。

典型使用场景包括在笔记中快速预览视频效果或批量生成素材。例如，你可以先输入提示词进行“估算”，查看预计消耗的积分和时长；确认无误后，再开启开关执行“生成”。插件会自动轮询任务状态，直到视频保存至 R2 存储、完成或失败。此外，你还可以通过命令查看账户状态、列出可用模型、查看最近 20 个任务或读取特定任务详情，方便在笔记中管理生成历史。

相比其他视频生成工具，Wan30 Video 的最大特色是其严格的本地确认机制。生成请求仅包含输入内容和请求 ID，确认开关的状态仅保存在本地，不会上传至服务器。此外，插件不提供图片上传功能，图像和参考模型仅接受你已有的 HTTPS URL。它也不读取本地 .env 文件或凭据存储，且不支持重定向，确保了数据交互的简洁与安全。

使用前需注意，生成视频必须使用已购买的 wan30.video 积分，注册赠送或签到积分无法用于生成。该插件并非官方 Alibaba或 DashScope 工具，且后端 CLI 需要 Node.js 22 或更高版本，仅支持 macOS、Linux 及 WSL 环境，原生 Windows 不受支持。如果你不需要在 Obsidian 内直接管理视频生成任务，或没有 wan30.video 账户，此插件可能不适合你。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


