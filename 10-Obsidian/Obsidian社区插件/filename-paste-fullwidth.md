---
uid: 1796981852297003
title: "Obsidian 插件：Filename Paste Fullwidth"
tags: ["文件管理", "编辑工具", "效率工具", "obsidian插件"]
description: "粘贴到文件名时，将 Windows 保留的标点符号转换为全角形式。- 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Filename Paste Fullwidth

> [!Note] 插件名片
> - 插件名称：Filename Paste Fullwidth
> - 插件作者：Dan V
> - 插件说明：粘贴到文件名时，将 Windows 保留的标点符号转换为全角形式。- 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['文件管理', '编辑工具', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/danv23610-cmd/filename-paste-fullwidth)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?filename-paste-fullwidth)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/danv23610-cmd/filename-paste-fullwidth/master/README.md)



## 概述

Filename Paste Fullwidth 旨在解决在 Windows 系统上使用 Obsidian 桌面版时，因文件名包含非法字符导致保存失败或报错的问题。其核心功能是在你向文件名位置粘贴文本时，自动将 Windows 禁止使用的半角标点符号，如冒号、星号、问号、引号、尖括号、竖线及斜杠等，替换为视觉上相似的全角字符。这一机制确保了粘贴后的文件名符合系统规范，同时最大程度保留了原始文本的视觉结构和阅读习惯，避免了手动逐个修改符号的繁琐过程。

典型的使用场景包括从网页或文献管理器中直接复制文章标题到 Obsidian 笔记标题栏。例如，当你粘贴包含冒号或问号的英文论文标题时，插件会即时将 `:` 转换为 `：`，将 `?` 转换为 `？`，从而允许你直接按回车键完成重命名。另一个场景是在文件列表中批量重命名文件，若选中部分文字进行粘贴，插件同样会在替换选中内容时自动完成符号转换，无需额外操作。

相比其他仅做简单字符替换或需要手动配置的插件，Filename Paste Fullwidth 的特色在于其转换逻辑的精准性与无侵入性。它严格限定作用范围，仅针对文件名输入框生效，完全不会干扰笔记正文内容的粘贴，也不会修改已存在的文件名。此外，该插件对多行文本有特殊处理，当需要转换的文本包含换行符时，会自动将其合并为空格，确保文件名始终保持在单行内，符合文件系统的命名限制。

在使用前需注意，该插件仅适用于 Obsidian 桌面版，且只处理粘贴操作，对通过键盘直接输入的文件名无效。它不适合需要保留原始半角符号进行程序化处理或跨平台同步且目标系统不支持全角文件名的用户。如果你习惯在文件名中使用严格的 ASCII 字符集，或者主要使用移动端 Obsidian，此插件可能无法满足需求，建议保持默认设置或寻找其他兼容方案。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


