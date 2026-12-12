---
uid: 1796981890256004
title: "Obsidian 插件：To Substack"
tags: ["发布工具", "第三方工具集成", "效率工具", "obsidian插件"]
description: "将 Obsidian 笔记发布到 Substack。- 此插件尚未经过 Obsidian 官方团队人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：To Substack

> [!Note] 插件名片
> - 插件名称：To Substack
> - 插件作者：Thierry Crouzet
> - 插件说明：将 Obsidian 笔记发布到 Substack。- 此插件尚未经过 Obsidian 官方团队人工审核。
> - 插件分类：['发布工具', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/tcrouzet/obsidian-to-substack)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?to-substack)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/tcrouzet/obsidian-to-substack/master/README.md)



## 概述

To Substack 允许用户将 Obsidian 笔记直接发布为 Substack 通讯文章或 Substack Note，无需手动复制粘贴。它支持通过 YAML 元数据定义标题、副标题、封面图及说明文字，并自动处理图片缩放与编码。右键点击 Markdown 文件即可选择创建草稿或直接发布，同时支持从选中文本快速发布摘录，极大简化了从本地知识库到公共平台的发布流程。

典型场景包括将长篇日记转化为带封面的通讯文章，或把碎片化想法发布为 Substack Note。例如，你可以为文章设置 `title` 和 `image`，插件会自动将本地图片路径转换为 Substack 可识别的格式，并在正文前展示封面；若发布 Note，支持最多 20 张图片，且无需复杂配置，甚至允许仅包含图片的纯视觉笔记。此外，若连接了 Mastodon，发布的 Note 还会自动同步至该社交平台。

相比手动导出，该插件的核心优势在于对 YAML 元数据的精细控制与多语言版本支持。它允许用户预设默认语言及额外版本，并等待 Substack 翻译完成后再提供发布选项。此外，它具备“移除尾部标签”功能，可清理导出末尾的无关标签段落。对于同时运营 Mastodon 的用户，它提供了独特的双向同步能力，自动处理长文本截断与链接生成，无需手动编辑社交媒体文案。

使用前需注意，该插件依赖 Substack 的非公开 API，存在未来变更风险；表格、PDF、音视频及嵌入笔记均不支持。移动端需手动配置会话 Cookie，且工作流未经充分验证。若发布状态不确定，请务必先检查 Substack 再重试，避免重复发布。不适合需要复杂多媒体嵌入或依赖 Obsidian 内部链接渲染的场景，且仅支持英文和法语界面。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


