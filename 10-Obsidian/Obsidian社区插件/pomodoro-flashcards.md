---
uid: 1796981878817001
title: "Obsidian 插件：Pomodoro Flashcards"
tags: ["学习与教育", "效率工具", "日历与时间", "obsidian插件"]
description: "用 SM-2 间隔重复算法创建并复习 Markdown 闪卡，还内置了番茄钟专注计时器。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Pomodoro Flashcards

> [!Note] 插件名片
> - 插件名称：Pomodoro Flashcards
> - 插件作者：blursedperf
> - 插件说明：用 SM-2 间隔重复算法创建并复习 Markdown 闪卡，还内置了番茄钟专注计时器。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['学习与教育', '效率工具', '日历与时间', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/blursedperf/obsidian-pomodoro-flashcards)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?pomodoro-flashcards)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/blursedperf/obsidian-pomodoro-flashcards/master/README.md)



## 概述

Pomodoro Flashcards 是一款专为 Obsidian 设计的插件，它将基于 Markdown 的 SM-2 间隔重复闪卡系统与集成的番茄钟专注计时器相结合，帮助用户在本地库中实现更高效的记忆与学习。

**核心功能与特性**

*   **Markdown 优先的闪卡语法**：
    *   支持多种卡片格式，包括单行卡片（`Question :: Answer`）、双向卡片（`Mitochondria ::: Powerhouse of the cell`）、多行卡片（使用 `?` 分隔）以及 Q/A 块卡片。
    *   **填空式删除（Cloze Deletions）**：支持 `{{c1::text}}` 语法，允许在段落中创建多个关联卡片，并支持提示文本。
    *   **自动案例卡片**：专为法学学习设计，可自动从包含特定字段（如 `ratio`, `held`, `court` 等）的笔记行或属性中生成卡片，例如“Donoghue v Stevenson 的判决理由是什么？”。
    *   **灵活的卡组组织**：可通过 Frontmatter、标题标签或内联标签将卡片归类到不同的卡组中。
    *   **历史记录跟随笔记**：重命名、移动笔记或编辑卡片问题时，复习历史保持不变。
    *   **快速创建**：通过命令面板、丝带按钮或选中文本快速捕获卡片。

*   **SM-2 间隔重复调度**：
    *   采用 SuperMemo-2 算法优化记忆。
    *   每次复习后可对卡片进行评级：Again (1)、Hard (2)、Good (3/空格)、Easy (4)。
    *   评级按钮上实时显示下次间隔预览（如 `<10m`, `1d`, `7d`）。
    *   支持在“到期卡片（间隔重复）”和“突击模式（所有卡片）”之间无缝切换。

*   **集成的番茄钟专注体验**：
    *   **嵌入式圆形计时器**：SVG 倒计时环直接显示在闪卡视图中。
    *   **休息模式**：在短休息和长休息期间暂停卡片复习，强制认知恢复（可选覆盖按钮）。
    *   **状态栏指示器**：实时显示倒计时和到期卡片数量（如 `🍅 25:00 · 🗂️ 12 due`）。左键打开学习视图，右键切换计时器状态。
    *   **合成音频提示音**：使用 Web Audio API 生成提示音，无需外部音频文件或网络访问。

*   **移动端人体工程学**：
    *   **可点击卡片舞台**：点击卡片或主要操作按钮即可显示答案，避免侧边栏手势干扰。
    *   **触觉反馈**：卡片翻转、SM-2 评级和计时器过渡时提供细微振动。
    *   **紧凑计时器**：移动端可折叠计时器栏，节省垂直空间。
    *   **安全区域适配**：输入框和触摸目标大小经过优化，防止 iOS 自动缩放，支持虚拟键盘。

**隐私与安全**

*   **100% 本地与离线**：插件**零网络调用**，不联系外部服务器或加载远程资源。
*   **离线审计**：每次测试运行都会检查源代码、构建包和样式，确保没有任何网络 API（如 `fetch`, `XMLHttpRequest`）、动态代码（如 `eval`）或远程 CSS。
*   **远程内容中和**：在卡片渲染前，远程图片、加载资源的原始 HTML 和其他笔记嵌入会被中和，确保学习卡片时不会发起网络请求。本地图片、音频、视频和 PDF 嵌入仍可正常显示。
*   **零遥测**：无使用指标、跟踪像素、崩溃分析或用户标识符。
*   **库内存储**：所有闪卡直接位于 Markdown 笔记中。复习间隔和统计数据本地存储在 `.obsidian/plugins/pomodoro-flashcards/data.json`。
*   **安全 DOM 渲染**：遵循 Obsidian 安全最佳实践，无 `eval()` 或未净化的 `innerHTML`。卡片内容通过 Obsidian 原生 `MarkdownRenderer` 安全渲染。

**安装**

1.  打开 Obsidian **设置** → **社区插件**。
2.  确保 **受限模式** 已关闭。
3.  点击 **浏览**，搜索 "Pomodoro Flashcards" 并安装。
4.  启用插件。> **注意**：该插件属于一个完全离线运行的插件套件的一部分，旨在确保在开放书籍法律考试等场景下，Obsidian 不会发起任何网络请求。为了完全离线，建议同时关闭 Obsidian 的自动更新、同步和发布功能，并在考试期间避免浏览社区插件。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


