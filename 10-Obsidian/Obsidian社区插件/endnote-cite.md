---
uid: 1796981851522000
title: "Obsidian 插件：EndNote Cite"
tags: ["学术与科研", "第三方工具集成", "文字处理", "obsidian插件"]
description: "边写边引，无缝对接你的 EndNote 文献库：支持自动补全插入引用，实时预览格式化效果，还能一键导出为 Word 或 LaTeX。- 该插件尚未经过 Obsidian 官方团队的人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：EndNote Cite

> [!Note] 插件名片
> - 插件名称：EndNote Cite
> - 插件作者：xijli
> - 插件说明：边写边引，无缝对接你的 EndNote 文献库：支持自动补全插入引用，实时预览格式化效果，还能一键导出为 Word 或 LaTeX。- 该插件尚未经过 Obsidian 官方团队的人工审核。
> - 插件分类：['学术与科研', '第三方工具集成', '文字处理', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xijli/endnote-cite)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?endnote-cite)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xijli/endnote-cite/master/README.md)



## 概述

EndNote Cite 将 Obsidian 笔记与 EndNote 文献库直接打通，解决写作时手动管理参考文献的繁琐问题。它通过直接读取 EndNote 的 `.enl` 数据库文件，无需手动导出即可在笔记中插入引用。核心功能包括输入 `[@` 触发自动补全、实时渲染引用格式，以及支持将笔记导出为 Word 或 LaTeX 文档，让文献管理融入日常写作流程。

典型场景如撰写学术论文或文献综述时，你只需在笔记中敲下 `[@` 并搜索文献，即可快速插入引用标记。当光标移开时，标记会自动显示为 `(de Vos et al., 2022)` 等格式化文本。此外，你可以在笔记末尾插入一个 `endnote-bib` 代码块，该块会自动生成并实时更新参考文献列表，确保正文引用与文末列表始终同步。

相比传统流程，该插件的一大特色是支持“EndNote 原生 Word 输出”。导出后，Word 文档中包含真正的 EndNote 字段，你可以像在 EndNote 中一样更新引用、修改页码或管理文献，而不仅仅是静态文本。此外，插件完全离线运行，不发送任何网络请求，且能自动检测 EndNote 库的保存并刷新数据，确保引用信息的准确性。

使用前需注意，该插件仅支持桌面版 Obsidian，且必须本地安装 pandoc 才能进行导出。若使用“原生 Word 输出”功能，还需安装 Microsoft Word 和 EndNote 的 Cite While You Write 插件。它不适合需要移动端同步写作的用户，也不适合那些不打算使用 EndNote 软件、仅想使用独立引用管理工具的用户，因为它强依赖 EndNote 的本地数据库环境。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


