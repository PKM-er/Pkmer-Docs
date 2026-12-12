---
uid: 1796981851695002
title: "Obsidian 插件：Evidence Wiki MCP"
tags: ["搜索与排序", "第三方工具集成", "学习与教育", "obsidian插件"]
description: "搜索课程笔记，核实证据，并提供本地 MCP 访问。 - 该插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Evidence Wiki MCP

> [!Note] 插件名片
> - 插件名称：Evidence Wiki MCP
> - 插件作者：Yizhi
> - 插件说明：搜索课程笔记，核实证据，并提供本地 MCP 访问。 - 该插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['搜索与排序', '第三方工具集成', '学习与教育', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/yizhi-q/obsidian-course-wiki)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?course-wiki)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/yizhi-q/obsidian-course-wiki/master/README.md)



## 概述

Evidence Wiki MCP 将 Obsidian 笔记库转化为可验证的知识库，核心功能是让 AI 助手在检索笔记时提供精确的行级引用。它解决了传统 AI 问答中答案模糊、无法溯源的痛点，通过返回具体的物理行范围和内容哈希值，确保每一条 AI 给出的结论都能直接点击跳转至原始笔记的对应位置，实现“所见即所得”的证据验证。

典型场景适用于需要严谨引用的学术研究或课程复习。例如，当你在复习机器学习课程时，询问 AI 关于 AdamW 优化器的细节，插件不仅会给出解释，还会标注出该信息源自哪篇笔记的第几行；若笔记中包含复杂的 Markdown 表格，它能完整解析并保留数学符号中的管道符，避免表格被截断，让你能一键选中完整表格进行核对。

相比同类插件，其最大特色在于内置了本地 MCP 服务器，无需安装 Node.js 或 Python 环境，安装插件即可通过一条命令连接 Claude Code、Cursor 等 AI 工具。此外，它具备“陈旧引用”自动标记功能，当源笔记被修改后，会自动标记受影响的 AI 摘要为过时状态，并采用乐观锁机制保护用户手写内容，防止 AI 更新页面时覆盖你的个人批注。

需要注意的是，该插件主要面向需要与 AI 助手深度交互的用户，若你仅使用 Obsidian 进行纯本地阅读且不涉及 AI 检索，则无需安装。同时，虽然它支持多平台，但部分高级功能如 BYOK 编译在移动端可能受限，且要求 Obsidian 版本在 1.8.0 以上。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


