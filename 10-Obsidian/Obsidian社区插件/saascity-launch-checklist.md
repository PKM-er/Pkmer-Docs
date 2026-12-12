---
uid: 1796981882435000
title: "Obsidian 插件：SaaSCity Launch Checklist"
tags: ["发布工具", "数据处理", "效率工具", "obsidian插件"]
description: "生成 SaaS 上线就绪检查清单，并审计任意 URL 的公开上线元数据、Open Graph 标签以及 robots.txt。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：SaaSCity Launch Checklist

> [!Note] 插件名片
> - 插件名称：SaaSCity Launch Checklist
> - 插件作者：SaaSCity
> - 插件说明：生成 SaaS 上线就绪检查清单，并审计任意 URL 的公开上线元数据、Open Graph 标签以及 robots.txt。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['发布工具', '数据处理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/nyyhao/obsidian-saascity-launch-checklist)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?saascity-launch-checklist)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/nyyhao/obsidian-saascity-launch-checklist/master/README.md)



## 概述

SaaSCity Launch Checklist 专为独立开发者与产品团队设计，旨在解决 SaaS 产品上线前准备混乱、元数据遗漏等痛点。其核心功能是生成结构化的上线就绪检查清单，涵盖预发布技术检查、Open Graph 链接预览、目录分发准备及发布日追踪四个阶段。此外，它还能直接审计任意公开 URL 的发布元数据，包括 HTTPS 状态、标题长度、描述标签、社交卡片配置、Canonical 链接、Robots 指令以及 JSON-LD 结构化数据等，并生成一份包含 0 至 100 分就绪度评分的 Markdown 审计报告。

典型使用场景包括：在准备发布新产品时，通过命令快速生成一份包含 YAML 前置元数据的检查清单笔记，确保不遗漏任何技术细节；或者在发布前，输入产品主页 URL 进行审计，插件会自动抓取页面信息并检查 `/robots.txt` 可达性，若发现缺少 `og:image` 或存在 `noindex` 指令，会立即在报告中指出，帮助你在分享链接前修复预览问题。

相比同类插件，该工具的特色在于将“清单生成”与“实时元数据审计”结合，且完全基于 Obsidian 原生 API 和标准 DOM 解析，无需 Node.js 或 Electron 依赖，确保在桌面和移动端均能流畅运行。隐私方面，生成清单的过程完全离线，审计功能仅在你手动触发时向指定 URL 发送请求，不向任何第三方发送数据，适合对隐私敏感的用户。

需要注意的是，审计功能仅能检查公开可访问的 URL，无法处理需要登录或私有网络内的页面。如果你只需要简单的待办事项管理，而不需要针对 SaaS 发布场景的特定元数据检查（如 Twitter Card 或 JSON-LD），此插件可能显得过于专用。此外，虽然它提供了详细的评分，但评分逻辑基于静态规则，建议结合人工判断来确认最终发布状态。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


