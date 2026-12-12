---
uid: 1796981859584000
title: "Obsidian 插件：Kindle USB Highlights"
tags: ["第三方工具集成", "文件管理", "数据处理", "obsidian插件"]
description: "从 Kindle（USB）的 My Clippings.txt 导入高亮和笔记，每本书生成一条笔记，格式与 Kindle 高亮一致。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Kindle USB Highlights

> [!Note] 插件名片
> - 插件名称：Kindle USB Highlights
> - 插件作者：brduru
> - 插件说明：从 Kindle（USB）的 My Clippings.txt 导入高亮和笔记，每本书生成一条笔记，格式与 Kindle 高亮一致。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['第三方工具集成', '文件管理', '数据处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/brduru/kindle-usb-highlights)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?kindle-usb-highlights)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/brduru/kindle-usb-highlights/master/README.md)



## 概述

Kindle USB Highlights 专为解决非 Amazon 渠道书籍的笔记同步难题，直接读取 Kindle 设备通过 USB 连接时生成的 My Clippings.txt 文件。它自动解析其中的高亮和批注，为每本书生成独立的 Markdown 笔记，并严格遵循 Kindle Highlights 插件的格式标准。这一设计确保了无论书籍来源如何，你的阅读记录都能以统一的结构归档到 Obsidian 中，实现本地数据的完整迁移。

典型场景适用于通过 Calibre 或 USB 直接传输至 Kindle 的电子书。例如，当你阅读一本本地导入的 PDF 转 EPUB 书籍时，其高亮无法通过云端同步，但使用此插件后，只需连接设备并执行导入，即可在 Obsidian 中生成包含作者、书名及具体页码的完整笔记。另一场景是批量整理旧书，插件支持增量更新，能智能合并新添加的高亮，同时保留你手动编辑过的内容，避免重复劳动。

相比依赖云端同步的常规方案，该插件的核心特色在于完全离线运行，不发起任何网络请求，保障数据隐私。它具备智能去重机制，能自动识别并处理 Kindle 中因编辑产生的重复条目，仅保留最新且最完整的版本。此外，其生成的笔记使用独立的 frontmatter 键值，与原有的 Kindle Highlights 插件完全隔离，既支持无缝合并到已有笔记中，又避免了格式冲突或数据覆盖的风险。

使用前需注意，该插件仅限桌面端使用，因为它需要直接访问系统文件系统来读取 Kindle 挂载盘。它不适合那些完全依赖 Amazon 云端同步、且未通过 USB 传输书籍的用户。另外，由于 My Clippings.txt 不记录删除操作，若你在设备上删除了高亮，插件无法自动从笔记中移除对应内容，需手动处理或重置导入历史。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


