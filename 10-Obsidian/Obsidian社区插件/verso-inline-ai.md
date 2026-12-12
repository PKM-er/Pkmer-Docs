---
uid: 1796981895016000
title: "Obsidian 插件：Verso Inline"
tags: ["自动化与AI", "思维导图", "文字处理", "图片与PDF", "obsidian插件"]
description: "行内 @ 写作，支持渲染差异对比、可点击的 verso-map 思维地图（与笔记行及 PDF 高亮同步），并免费支持一键调用 Claude Code、Codex 和 Ollama。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Verso Inline

> [!Note] 插件名片
> - 插件名称：Verso Inline
> - 插件作者：JerryChan
> - 插件说明：行内 @ 写作，支持渲染差异对比、可点击的 verso-map 思维地图（与笔记行及 PDF 高亮同步），并免费支持一键调用 Claude Code、Codex 和 Ollama。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['自动化与AI', '思维导图', '文字处理', '图片与PDF', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/jerrychaox/verso-inline-ai)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?verso-inline-ai)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/jerrychaox/verso-inline-ai/master/README.md)



## 概述

Verso Inline 旨在解决阅读笔记散落在云端聊天侧边栏、难以沉淀的问题，核心功能是在 Markdown 笔记内直接进行 AI 辅助写作与验证。它支持在笔记任意位置输入 `@` 指令触发 AI 处理，并以渲染后的差异视图（Diff）展示修改建议，让你能直观地接受或拒绝每一处改动。同时，它能在笔记中生成纯文本格式的 `verso-map` 思维地图，将抽象的思考结构转化为可点击、可追溯的本地数据，确保你的知识资产始终掌握在自己手中，不再依赖外部服务的稳定性。

典型使用场景包括深度文献阅读与项目规划。例如，当你研读一篇学术论文时，可以打开 PDF 并配合笔记，使用 `Alt+Drag` 直接裁剪图表或公式插入笔记，随后让 AI 基于这些内容绘制思维地图。点击地图中的节点，右侧分屏会自动滚动到 PDF 对应页码或笔记具体行号并高亮显示，实现从抽象概念到原始证据的秒级跳转。对于项目规划，你可以让 AI 在 Canvas 中自动聚类头脑风暴笔记，并用彩色边缘标记逻辑矛盾，使复杂思路一目了然。

相比同类插件，Verso Inline 的最大特色在于其“零侧边栏”的内联编辑体验与极致的隐私控制。它默认采用最小权限原则，本地 AI 引擎仅能读取库内文件，无法执行系统命令或私自写入文件，所有编辑均需用户手动批准。此外，它原生支持 Claude Code、Codex 及 Ollama 等本地或自有 API 服务，无需额外订阅即可使用核心功能。其生成的 `verso-artifact` 还能在笔记中嵌入交互式 HTML 图表和计算器，将静态笔记升级为动态工具。

使用前需注意，若使用 Verso Cloud 云端模式，部分指令数据会在服务器上保留 7 天用于调试，但不会用于模型训练；若完全在意隐私，建议配置本地 AI 或自有 API Key。该插件不适合需要全自动批量改写文档、或希望 AI 在后台静默运行而不需人工干预的用户。此外，其许可证为源码可用专有许可，禁止未经授权的再分发或商业转售，适合个人知识管理使用。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


