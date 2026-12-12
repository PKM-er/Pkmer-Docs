---
uid: 1796981853176000
title: "Obsidian 插件：Gemistant"
tags: ["自动化与AI", "第三方工具集成", "编辑工具", "obsidian插件"]
description: "在侧边栏中与 Gemini 助手聊天，它非常省 token，而且你可以在编辑笔记前先查看差异。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Gemistant

> [!Note] 插件名片
> - 插件名称：Gemistant
> - 插件作者：hungrychu
> - 插件说明：在侧边栏中与 Gemini 助手聊天，它非常省 token，而且你可以在编辑笔记前先查看差异。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '第三方工具集成', '编辑工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/hungry-chu/Gemistant)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?gemini-vault-assistant)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/hungry-chu/Gemistant/master/README.md)



## 概述

Gemistant 是一款基于 Google Gemini API 的 Obsidian 侧边栏 AI 助手，旨在通过高效的令牌管理解决大模型处理笔记库时的资源浪费问题。它采用编排器与执行器分离的双模型架构，让规划任务由高级模型负责，而读取笔记、起草修改等具体操作则由更快速、低成本的模型执行。这种设计不仅降低了 API 调用成本，还通过仅读取标题、标签和指定行范围的方式，实现了针对笔记库的渐进式高效访问。

在实际使用中，你可以直接在侧边栏通过 `@` 符号引用特定笔记或文件夹进行提问，例如让 AI 总结某个项目文件夹的核心观点。当你需要修改笔记时，插件不会直接覆盖文件，而是生成一个可视化的差异对比卡片。你只需在侧边栏或主标签页中查看修改前后的具体变化，点击“应用”或“拒绝”按钮即可确认操作，整个过程直观且可控。

相比同类插件，Gemistant 的最大特色在于其“安全预编辑”机制和令牌优化策略。它利用 LCS 算法展示详细的差异预览，并具备冲突检测能力，防止因版本不同步导致的数据丢失。此外，插件支持将对话历史保存为 Markdown 文件，方便在桌面端和移动端之间同步查看，且界面支持中英文切换，适合多语言用户。

需要注意的是，该插件需要用户自行配置 Gemini API 密钥，且所有对话内容、笔记片段及密钥均直接发送至 Google 服务器，不涉及第三方中转。如果你希望完全离线运行，或担心笔记内容发送至云端，则不适合使用此插件。此外，虽然它支持 Android 和桌面端，但核心功能依赖于外部 API 的可用性。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


