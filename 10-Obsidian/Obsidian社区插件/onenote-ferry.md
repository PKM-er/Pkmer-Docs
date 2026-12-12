---
uid: 1796981875910000
title: "Obsidian 插件：OneNote Ferry"
tags: ["第三方工具集成", "文件管理", "效率工具", "obsidian插件"]
description: "从 OneDrive、OneDrive 下载或 OneNote for Windows 导出中，将 OneNote 笔记本导入为 Markdown 格式，完整保留高亮、链接、附件、打印输出和手写内容，并支持同步后续更改。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：OneNote Ferry

> [!Note] 插件名片
> - 插件名称：OneNote Ferry
> - 插件作者：alcatrazyu
> - 插件说明：从 OneDrive、OneDrive 下载或 OneNote for Windows 导出中，将 OneNote 笔记本导入为 Markdown 格式，完整保留高亮、链接、附件、打印输出和手写内容，并支持同步后续更改。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/alcatrazyu/onenote-ferry)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?onenote-ferry)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/alcatrazyu/onenote-ferry/master/README.md)



## 概述

OneNote Ferry 是一款专为 Obsidian 设计的导入工具，核心功能是将 OneNote 笔记本完整转换为 Markdown 笔记。它直接解析 OneNote 的文件格式，无需安装 OneNote for Windows即可在 Mac 或 Windows 上运行。插件能保留高亮颜色、内部链接、原始附件、打印输出及手写笔迹，确保笔记细节在迁移后不丢失，并生成转换报告以记录无法处理的内容。

典型使用场景包括：在 Mac 上管理大量 OneNote 笔记，因为 OneNote for Mac 仅支持导出 PDF，而该插件能直接读取源文件，避免依赖 Windows 环境；或者当你需要长期同步笔记时，可以在 OneNote 中继续编辑，通过插件检查更新，将 OneNote 中的变更同步至 Obsidian，同时自动备份被替换的旧版本，避免数据冲突。

相比官方导入器，OneNote Ferry 不通过微软在线接口逐页获取数据，而是直接下载笔记本原始文件，因此处理大型笔记本时速度更快，不受请求限制。它特别适合保留高亮、截图和文本框等复杂格式的用户，且支持从 OneDrive、本地下载文件夹或 Windows 导出包三种来源导入，灵活性高于仅支持单一来源的同类工具。

使用前需注意，该插件仅支持桌面版 Obsidian，手机和平板无法使用。它不适合仅包含少量纯文本、追求最简单设置的用户，此类情况建议使用官方导入器。此外，如果你希望保留 OneNote 的自由画布体验，或仅从 Evernote、Notion 等其他应用迁移，此插件并非最佳选择。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


