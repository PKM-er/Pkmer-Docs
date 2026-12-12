---
uid: 1796981846163006
title: "Obsidian 插件：cachly"
tags: ["第三方工具集成", "obsidian插件"]
description: "讲一遍，所有 AI 都懂：把团队在 Claude Code、Cursor、Copilot 或 JetBrains 里学到的经验，以笔记形式存进你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：cachly

> [!Note] 插件名片
> - 插件名称：cachly
> - 插件作者：Heinrich Neb
> - 插件说明：讲一遍，所有 AI 都懂：把团队在 Claude Code、Cursor、Copilot 或 JetBrains 里学到的经验，以笔记形式存进你的仓库。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/cachly-dev/cachly-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?cachly)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/cachly-dev/cachly-obsidian/master/README.md)



## 概述

cachly 旨在解决团队在使用 Claude Code、Cursor 等 AI 工具时，项目经验分散且无法跨工具共享的问题。它将你在各个 AI 工具中积累的修复方案、决策依据和踩坑记录，统一同步为 Obsidian 库中的 Markdown 笔记。通过这种方式，你只需向 AI 解释一次项目逻辑，所有接入的 AI 工具都能读取相同的经验数据，实现了从“个人偏好记忆”到“团队项目知识资产”的转变。

典型场景如：你在部署阶段发现必须先迁移数据库，这一经验被记录为一条 Lesson。当同事使用 Cursor 处理相关代码时，AI 能直接调用该经验避免错误；或者你发现某个 API 接口存在性能陷阱，同步后整个团队的 AI 助手都能规避此问题。这些笔记不仅可被搜索和链接，还能通过图谱视图直观展示主题、作者与文件之间的关联网络，让隐性知识显性化。

相比仅存储个人偏好的 AI 内置记忆，cachly 的核心特色在于其跨工具、跨团队的共享能力，且数据存储在德国服务器，隐私性较好。插件支持双向同步，允许你将本地笔记推送到云端 Brain，并内置了密钥泄露检测机制，在上传前自动拦截包含 API Key 或私钥的内容，确保敏感信息不流出本地。

使用前需注册 cachly 账号并获取 API Key，数据默认单向从云端拉取，本地笔记不会被意外删除。若你不需要团队共享经验，或仅希望 AI 记住个人的代码风格偏好，此插件可能显得冗余。此外，双向同步功能默认关闭，开启后仅特定文件夹或标记的笔记会被上传，需注意管理好共享内容的边界。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


