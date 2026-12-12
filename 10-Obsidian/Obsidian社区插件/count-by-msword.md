---
uid: 1796981848311006
title: "Obsidian 插件：Count By MSWord"
tags: ["文字处理", "第三方工具集成", "效率工具", "obsidian插件"]
description: "用 Microsoft Word 统计字数，并将 Obsidian 笔记导出为 DOCX 格式。- 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Count By MSWord

> [!Note] 插件名片
> - 插件名称：Count By MSWord
> - 插件作者：AphRO
> - 插件说明：用 Microsoft Word 统计字数，并将 Obsidian 笔记导出为 DOCX 格式。- 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['文字处理', '第三方工具集成', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/aphro-o/count-by-msword-obsidian)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?count-by-msword)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/aphro-o/count-by-msword-obsidian/master/README.md)



## 概述

Count By MSWord 专为在 Obsidian 中写作、需按 Word 标准核算字数的中文用户设计。它调用本地 Microsoft Word 桌面版，在状态栏实时显示当前笔记的字数，涵盖未保存的编辑内容。鼠标悬停即可查看字符数、段落、行数、页数及亚洲语言字符等详细统计。此外，插件支持将 Markdown 笔记直接导出为 .docx 文件，统计与导出共用同一套转换规则，确保你看到的字数与最终文档内容完全一致。

典型场景如投稿前核对稿件字数：打开笔记，右下角即时显示 Word 认可的字数，避免手动复制粘贴到 Word 的繁琐。若需提交正式文档，直接通过右键菜单或命令面板导出 .docx，自动应用宋体、1.5 倍行距、首行缩进等默认排版，原 Markdown 笔记保留不变。

相比其他字数统计插件，其核心特色在于严格遵循 Word 的统计逻辑，而非 Obsidian 原生计数。它支持精细控制导出格式，如中英文字体、标点全角/半角、空行处理，并智能处理脚注（移至文末计入字数）、嵌入笔记（仅保留名称）及代码块（保留源码）。全程本地处理，无网络请求，仅通过 PowerShell 自动化 Word 进程，确保隐私安全。

需注意，该插件仅限 Windows 10/11 系统，且必须预装可正常启动的 Microsoft Word 桌面版。目前仅支持中文，其他语言未测试。若你只需简单字符计数、使用 macOS/Linux，或希望导出 PDF 而非 Word，此插件不适用。修改内容或格式设置后需手动刷新统计，避免依赖实时自动计算。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


