---
uid: 1796981895092000
title: "Obsidian 插件：Vim Editing Extensions"
tags: ["编辑工具", "快捷键", "效率工具", "obsidian插件"]
description: "选中引用及周围文本对象，并在内置 Vim 模式下支持三明治式添加、删除和替换操作。 - 此插件尚未由 Obsidian 官方团队进行人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Vim Editing Extensions

> [!Note] 插件名片
> - 插件名称：Vim Editing Extensions
> - 插件作者：xczs666
> - 插件说明：选中引用及周围文本对象，并在内置 Vim 模式下支持三明治式添加、删除和替换操作。 - 此插件尚未由 Obsidian 官方团队进行人工审核。
> - 插件分类：['编辑工具', '快捷键', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/xczs666/obsidian-vim-editing-extensions)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?vim-editing-extensions)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/xczs666/obsidian-vim-editing-extensions/master/README.md)



## 概述

Vim Editing Extensions 旨在增强 Obsidian 内置 Vim 模式的文本处理能力，核心功能包括自动识别引号与括号等包围对象，以及支持三明治式的添加、删除和替换操作。它引入了 `iq`、`ib` 等文本对象，允许用户快速选中引号内或括号内的内容，并通过 `sa`、`sd`、`sr` 等指令对包围符进行增删改。此外，该插件还支持使用 Vim 寄存器进行文本替换，让用户能在不丢失复制内容的前提下，将寄存器中的文本精准替换到目标位置，极大地提升了编辑效率。

在实际写作中，当你需要修改代码或 Markdown 中的特定部分时，该插件能显著减少按键次数。例如，若要将 `hello` 包裹在括号中，只需输入 `saiw)`；若需将双引号替换为单引号，使用 `sr"'` 即可一键完成。对于 Markdown 表格，用户可以使用 `viT` 选中整个表格，并通过 `y` 将其作为多行文本复制，这在整理数据或迁移内容时非常实用，无需手动全选或调整格式。

与同类插件相比，Vim Editing Extensions 的最大特色在于其独立性与兼容性。它不依赖 Vimrc Support 插件，因此可以与你现有的 Vimrc 配置共存，不会发生冲突。插件提供了丰富的扩展对象，如针对 `snake_case` 的子词选择、Obsidian 双链 `[[...]]` 的专用对象，以及支持多字符边界的自定义提示。这种细粒度的控制能力，使得它在处理复杂结构化文本时，比原生 Vim 模式更加灵活和智能。

使用前需注意，该插件目前仅支持字符级和行级操作，暂不支持块级选择或多光标编辑。寄存器替换功能仅支持未命名、字母及数字寄存器，不支持系统剪贴板或表达式寄存器。此外，Markdown 表格功能仅支持普通管道表格，HTML 表格或嵌套在引用块中的表格不在支持范围内。如果你主要依赖 Vimrc 进行深度定制，或需要处理 HTML 表格，此插件可能无法满足全部需求。建议先在非重要文档中测试快捷键，以避免误操作。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


