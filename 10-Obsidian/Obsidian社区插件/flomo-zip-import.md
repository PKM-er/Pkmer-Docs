---
uid: 1796981852526005
title: "Obsidian 插件：Flomo ZIP Import"
tags: ["第三方工具集成", "文件管理", "数据处理", "obsidian插件"]
description: "在本地导入 Flomo 的 ZIP 导出包，预览其中的 Markdown 内容和附件，然后保存到仓库或打包成 ZIP 文件。- 该插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Flomo ZIP Import

> [!Note] 插件名片
> - 插件名称：Flomo ZIP Import
> - 插件作者：Blink
> - 插件说明：在本地导入 Flomo 的 ZIP 导出包，预览其中的 Markdown 内容和附件，然后保存到仓库或打包成 ZIP 文件。- 该插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/iblinkq/Flomo2Obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?flomo-zip-import)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/iblinkq/Flomo2Obsidian/master/README.md)



## 概述

Flomo ZIP Import 专为解决 Flomo 闪念笔记向 Obsidian 长期知识库迁移的痛点而设计。它核心功能是将 Flomo 导出的 ZIP 压缩包转换为标准的 Obsidian Markdown 文件，支持全桌面端系统。插件提供“按天合并”与“按篇独立”两种灵活的组织方式，既能直接写入当前仓库，也可将转换结果另存为新的 ZIP 文件，完美兼容 Flomo 免费账号导出的数据格式。

假设你积累了大量碎片化的日常记录，希望将其整理进 Obsidian 进行系统化管理。你可以直接导入整个 ZIP 文件，通过日期筛选只导入特定时间段的内容，并选择按天合并生成日记式文件，或按篇独立保存以便后续建立双向链接。若笔记中包含语音记录，插件会自动将其转换为带播放器的 Callout 格式，并保留 Flomo 原生的语音转文字内容，让回顾和检索变得直观高效。

相比其他同类导入工具，该插件最显著的特色是 100% 本地离线解析。它在本地直接解压与解析 HTML，不加载外部资源、不发起任何网络请求，确保数据隐私绝对安全。此外，插件具备智能的安全写入机制，绝不覆盖仓库中已有的同名文件，并支持断点续传，避免重复生成。导入后还能复制专用提示词，借助 AI 智能体自动将 Flomo 链接转化为 Obsidian 内部链接或优化笔记标题。

使用前请注意，该插件仅适用于 Obsidian 桌面端，移动端用户无法使用。它主要面向需要批量迁移历史数据的用户，不适合用于实时同步 Flomo 新产生的笔记。由于 Flomo 导出包不包含笔记 ID，插件无法自动建立精确的双向链接，需依赖后续 AI 辅助或手动处理。若你的笔记量极大且对链接精度要求极高，建议谨慎评估工作量。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


