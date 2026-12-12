---
uid: 1796981887292004
title: "Obsidian 插件：Tag Search (rookie)"
tags: ["搜索与排序", "编辑工具", "文件管理", "效率工具", "obsidian插件"]
description: "更新、搜索和管理笔记中的行内标签及 frontmatter 标签，支持全仓库搜索和按文件名搜索。 - 此插件尚未经过 Obsidian 官方人工审核。"
author: AI
type: auto
draft: false
editable: false
modified: 20240101000000
---

# Obsidian 插件：Tag Search (rookie)

> [!Note] 插件名片
> - 插件名称：Tag Search (rookie)
> - 插件作者：Revulo
> - 插件说明：更新、搜索和管理笔记中的行内标签及 frontmatter 标签，支持全仓库搜索和按文件名搜索。 - 此插件尚未经过 Obsidian 官方人工审核。
> - 插件分类：['搜索与排序', '编辑工具', '文件管理', '效率工具', 'obsidian插件']
> - 项目地址：[点我访问](https://github.com/modulomedito/obsidian-tag-search)
> - 国内下载地址：[下载安装](https://pkmer.cn/products/plugin/pluginMarket/?tag-search-rookie)
> - 自述文件：[Readme](https://ghproxy.net/https://raw.githubusercontent.com/modulomedito/obsidian-tag-search/master/README.md)



## 概述

Tag Search (rookie) 旨在解决 Obsidian 中标签管理分散、检索效率低的问题。它提供了对行内标签和 YAML frontmatter 标签的统一管理能力，支持在单篇笔记或整个库中执行精确的“与”逻辑搜索。核心功能包括快速更新当前行标签、跨库查找包含指定标签的行，以及基于文件名标签的检索，帮助用户高效地整理和定位内容。

典型使用场景包括快速筛选待办事项和按项目归档笔记。例如，当你需要查找所有同时标记为 `project` 和 `pending` 的笔记时，只需输入这两个标签，插件即可在库内精准定位相关行。另一个场景是整理文件名，若你的文件名习惯用连字符分隔标签，插件可以自动合并、去重并排序文件名中的标签，实现一键规范化重命名，减少手动编辑的繁琐。

相比同类插件，该工具的特色在于对标签来源的全面覆盖和严格的匹配逻辑。它同时支持行内 `#tag` 和 frontmatter 中的数组、字符串或逗号分隔格式，且标签比较不区分大小写，仅匹配完整标签而非子串。此外，它引入了类似 Neovim 的体验，通过侧边栏展示搜索结果，并支持在结果间平滑跳转，这在移动设备上也能通过 Obsidian API 流畅运行，无需依赖外部命令行工具。

使用前需注意，Obsidian 不允许插件预设快捷键，你需要在设置中手动绑定常用命令，建议为导航命令分配 `Alt+↓` / `Alt+↑`。该插件不适合需要模糊搜索或正则表达式匹配的用户，因为它执行的是精确的完整标签匹配。另外，单篇笔记搜索要求标签位于行首，而全库搜索则允许标签出现在行内任意位置，使用时需留意这一差异。


> [!help] 
> 这篇插件文章还没有人贡献，欢迎占坑！
> 如果您有好的想法欢迎提交PR或者文末留言。
> 

---


